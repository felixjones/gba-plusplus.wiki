[agbabi](https://github.com/felixjones/agbabi) contains context switching functions.

Coroutines are functions that can be suspended mid-call and then later resumed from their point of suspension. [Wikipedia article](https://en.wikipedia.org/wiki/Coroutine).

Fibers are a type of coroutine, however gba-plusplus with agbabi also provides push/pull coroutines, based on the design of [Boost asymmetric coroutines](https://www.boost.org/doc/libs/1_76_0/libs/coroutine2/doc/html/coroutine2/coroutine/asymmetric.html).

# Definition

`#include <gba/ext/agbabi.hpp>`

The `gba::agbabi::coroutine<>` is a handy accessor for both the pull and push coroutines of a given Type.

A "void" coroutine is essentially a fiber.

```c++
namespace gba::agbabi {
    template <typename Type>
    struct coroutine {
        using pull_type = pull_coroutine<Type>;
        using push_type = push_coroutine<Type>;
    };
    
    template <>
    struct coroutine<void> {
        using pull_type = fiber;
        using push_type = fiber;
    };
}
```

## Push

The calling thread pushes data to the coroutine that is awaiting for data to consume.

```c++
namespace gba::agbabi {
    template <typename Type>
    class push_coroutine {
    private:
        using value_type = Type;

        class pull_type {
        public:
            const value_type& operator ()() noexcept;

            [[nodiscard]]
            operator bool() const noexcept;

            [[nodiscard]]
            const value_type& get() const noexcept;

            [[nodiscard]]
            iterator begin() noexcept;

            [[nodiscard]]
            sentinel end() const noexcept;
        };

        using function_type = std::function<void( pull_type& )>;
    public:
        push_coroutine( const stack_t& stack, function_type&& function ) noexcept;

        push_coroutine( push_coroutine&& other ) noexcept;

        ~push_coroutine() noexcept;

        push_coroutine& operator ()( const value_type& value ) noexcept;

        push_coroutine& operator ()( value_type&& value ) noexcept;

        [[nodiscard]]
        explicit operator bool() const noexcept;
    };
}
```

## Pull

The calling thread pulls data from the coroutine that is supplying data and awaiting for it to be consumed.

These can be used as "generators".

```c++
namespace gba::agbabi {
    template <typename Type>
    class pull_coroutine {
    private:
        using value_type = Type;

        class push_type {
        public:
            push_type& operator ()( const value_type& value ) noexcept;

            push_type& operator ()( value_type&& value ) noexcept;
        };

        using function_type = std::function<void( push_type& )>;
    public:
        pull_coroutine( const stack_t& stack, function_type&& function ) noexcept;

        pull_coroutine( pull_coroutine&& other ) noexcept;

        ~pull_coroutine() noexcept;

        pull_coroutine& operator ()() noexcept;

        [[nodiscard]]
        operator bool() const noexcept

        [[nodiscard]]
        const value_type& get() const noexcept;

        [[nodiscard]]
        iterator begin() noexcept;

        [[nodiscard]]
        sentinel end() const noexcept;
    };
}
```

# Example Push

Prints the first 10 Fibonacci numbers in mGBA.

```c++
#include <gba/gba.hpp>
#include <gba/ext/agbabi.hpp>
#include <gba/ext/mgba.hpp>

using namespace gba;
using namespace agbabi;

int main() {
    std::array<char, 280> coStack {};

    auto print = coroutine<int>::push_type( stack_t { .ss_sp = coStack.data(), .ss_size = coStack.size() }, []( auto& yield ) {
        mgba::open();
        for ( int i = 0; i < 10; ++i ) {
            mgba::printf( gba::mgba::log_level::info, "[%d] %d", i + 1, yield() );
        }
        mgba::close();
    } );

    int first = 1, second = 1;
    print( first );
    print( second );
    while ( print ) {
        int third = first + second;
        first = second;
        second = third;
        print( third );
    }

    while ( true ) {}
    __builtin_unreachable();
}
```