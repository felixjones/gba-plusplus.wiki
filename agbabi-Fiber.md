[agbabi](https://github.com/felixjones/agbabi) contains context switching functions.

Fiber is a simple context switching helper. There aren't many uses for this, but it is a basic form of coroutines.

# Definition

`#include <gba/ext/agbabi.hpp`

```C++
namespace gba::agbabi {
    class fiber {
        using function_type = std::function<void( yield_type& )>;
    public:
        class yield_type {
        public:
            void operator ()() noexcept;
        };

        fiber( const stack_t& stack, function_type&& function ) noexcept;

        fiber( fiber&& other ) noexcept;

        ~fiber() noexcept;

        fiber& operator ()() noexcept;

        [[nodiscard]]
        operator bool() const noexcept;
    };
}
```

# Example

```c++
#include <gba/gba.hpp>
#include <gba/ext/agbabi.hpp>

using namespace gba;
using namespace agbagbi;

int main() {
    std::array<char, 256> fiberStack {};

    auto myFiber = fiber( stack_t { .ss_sp = fiberStack.data(), .ss_size = fiberStack.size() }, []( auto& yield ) {
        // Do some stuff
        yield();
        // Do some more stuff
    } );

    const auto yielded = myFiber(); // Start fiber
    if ( yielded ) {
        myFiber(); // Continue fiber
    }
}
```