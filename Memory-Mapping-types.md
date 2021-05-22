The "memmap" types exist to solve the common mistakes and problems encountered with the typical `( volatile int * )0x4000000` C approach.

These are almost entirely used for the register implementations under the `gba::reg::` namespace.

# Definition

```c++
namespace gba {
    template <typename Type, unsigned Address>
    class memmap {
    public:
        using type = Type;
        static constexpr auto address = Address;
    };

    template <typename Type, unsigned Address>
    class imemmap : public memmap<Type, Address> {
    public:
        [[nodiscard]]
        static inline type read() noexcept;
    };

    template <typename Type, unsigned Address>
    class omemmap : public memmap<Type, Address> {
    public:
        static inline void write( type&& value ) noexcept;

        static inline void write( const type& value ) noexcept;

        template <typename... Args>
        static inline void emplace( Args&&... args ) noexcept;
    };

    template <typename Type, unsigned Address>
    class iomemmap : public imemmap<Type, Address>, public omemmap<Type, Address> {};
}
```

Notice that `gba::omemmap` has 3 methods.

## write( type&& value )

If possible, the contents of `value` is moved into the address. One possible behaviour is: the move constructor is called on some stack memory, which is then bit-casted and copied to the address.

## write( const type& value )

If possible, the contents of `value` is copied into the address. One possible behaviour is: the copy constructor is called on some stack memory, which is then bit-casted and copied to the address.

## emplace( Args&&... args )

If possible, `args` are used to construct the `type` into the address. One possible behaviour is: the constructor is called on some stack memory, which is then bit-casted and copied to the address.

# Problems with the `volatile` C approach

When the `volatile` keyword is applied to a struct, each of the individual members are required to be individually read/written. So a struct with 4 chars becomes 4 8-bit reads/writes, which can generate a lot of assembly. This gets even worse with struct bit-fields.

The `volatile` keyword is also a qualifier for C++ methods and many of the standard C++ libraries omit volatile implementations.

C++ also has the notion of constructors and destructors, which means that even if volatile wasn't a problem, the behavior for constructing in-place on memory mapped IO is not a defined concept - and when is the destructor called?

## The obvious solutions: `union` and `*reinterpret_cast<int *>( &object )`

Type punning via these methods is actually undefined behaviour, also the size of the type being punned is usually not taken into account (and extra code is required to do this).

## The Solution: bit cast

`std::bit_cast` exists exactly to solve this very problem. It is effectively a `memcpy` of the raw bits into the storage type requested, only with enough compiler hints that the `memcpy` is highly likely to be omitted and the original bits are used as-is.

The `gba::memmap` family will use an appropriate bit-cast (or reinterpret_cast, if all else fails) to copy the bits into an appropriately sized type that has `volatile` methods for copying and moving the raw bits.

Everything is `constexpr` compile-time where possible and the resulting assembler is inspected to be optimized for both GCC and Clang at `-Og` optimization.