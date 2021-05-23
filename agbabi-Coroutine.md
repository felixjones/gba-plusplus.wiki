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

The 280 bytes for the `coStack` may need to be adjusted depending on the compiler and the optimization level.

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
        for ( int ii = 0; ii < 10; ++ii ) {
            mgba::printf( gba::mgba::log_level::info, "[%d] %d", ii + 1, yield() );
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

# Example Pull

Prints the first 10 Fibonacci numbers in mGBA.

The 280 bytes for the `coStack` may need to be adjusted depending on the compiler and the optimization level.

```c++
#include <gba/gba.hpp>
#include <gba/ext/agbabi.hpp>
#include <gba/ext/mgba.hpp>

using namespace gba;
using namespace agbabi;

int main() {
    std::array<char, 280> coStack {};

    auto source = coroutine<int>::pull_type( stack_t { .ss_sp = coStack.data(), .ss_size = coStack.size() }, []( auto& yield ) {
        int first = 1, second = 1;
        yield( first );
        yield( second );
        for ( int ii = 0; ii < 8; ++ii ) {
            int third = first + second;
            first = second;
            second = third;
            yield( third );
        }
    } );

    mgba::open();
    for ( auto value : source ) {
        mgba::printf( gba::mgba::log_level::info, "%d", value );
    }
    mgba::close();

    while ( true ) {}
    __builtin_unreachable();
}
```

# Stackful versus Stackless coroutines

C++20 introduces stackless coroutines at a language level. Mechanically, these are not too dissimilar to using a switch statement to jump into locations of a function based on a stored state-machine.

gba-plusplus coroutines are stackful, these are much more flexible at the cost of memory consumption and time spent context switching. There's additional benefits too, in particular the amount of code required to get started.

# Moveable coroutines

gba-plusplus's agbabi coroutines are moveable, which makes them rather powerful. A coroutine can begin, yield, be moved into a vector with other coroutines, and the stack moved into temporary ewram storage until the coroutine is needed once more. The only major care to be taken here is that the shared iwram stack space for all coroutines must not move.

This allows for some very powerful behaviour. A complex AI that is unlikely to be called can be suspended for a long period of time in ewram, or perhaps the entire coroutine stack and state can be saved to sram, allowing the coroutine to resume at a much later time (even after the console has been powered off).

# Use as a game scripting mechanism

[Emil Ernerfeldt wrote a short blog piece](https://www.ilikebigbits.com/2016_03_20_coroutines.html) that quite effectively demonstrates the benefit of coroutines in games.

Modern Unity engine best practices are centered around the use of coroutines.