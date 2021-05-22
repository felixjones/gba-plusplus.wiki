[agbabi](https://github.com/felixjones/agbabi) provides some custom interrupt handlers.

By including the `gba/ext/agbabi.hpp` header, the default interrupt handler is set to `__agbabi_irq_empty` via `gba::agbabi::interrupt_handler_init`.

# Definition

`#include <gba/ext/agbabi.hpp>`

```c++
namespace gba::agbabi {
    struct interrupt_handler : omemmap<void ( * )( void ), 0x3007FFC> {
        static void set( std::nullptr_t ) noexcept;

        static void set( void ( * uproc )( interrupt_mask ) ) noexcept;

        static void set( const ucontext_t * ( * uproc )( ucontext_t *, interrupt_mask ) ) noexcept;
    };
}

[[gnu::constructor]]
void gba::agbabi::interrupt_handler_init() noexcept;
```

# Example

```c++
#include <gba/gba.hpp>
#include <gba/ext/agbabi.hpp>

using namespace gba;
using namespace agbabi;

static void irq_handler( interrupt_mask mask ) {
    if ( mask.vblank ) {
        // Do something at vblank
    }
}

int main() {
    interrupt_handler::set( irq_handler );

    // Setup a VBlank IRQ
    reg::dispstat::write( display_status { .vblank_irq = true } );
    reg::ie::write( interrupt_mask { .vblank = true } );
    reg::ime::emplace( true );

    io::keypad_manager keypad;
    while ( true ) {
        bios::vblank_intr_wait();

        if ( keypad.poll().switched_down( key::button_a ) ) {
            interrupt_handler::set( nullptr ); // Set IRQ handler to __agbabi_irq_empty
        }
    }
    __builtin_unreachable();
}
```

# ucontext_t handler

This IRQ handler is specifically designed to interract with the context switching library of agbabi to implement pre-emptive threading. Unfortunately, BIOS functions are not usable with this IRQ handler.

## Example 1 second thread switcher

This example is only to provide an idea of what is possible, the code below is not complete.

```c++
#include <gba/gba.hpp>
#include <gba/ext/agbabi.hpp>

using namespace gba;
using namespace agbabi;

const ucontext_t * my_context_manager( ucontext_t * from );
void my_context_manager_start_thread( void( * proc )() );

static const ucontext_t * irq_handler( ucontext_t * in, interrupt_mask mask ) {
    if ( mask.timer_0 ) {
        return my_context_manager( in ); // Stores in context, returns next context
    }
    return in; // Return in context for normal IRQ behaviour
}

int main() {
    interrupt_handler::set( irq_handler );

    // Create and queue thread
    my_context_manager_start_thread( []() {
        // Some thread work
    } );

    // Generate a 1 second timer
    std::array<timer_counter_control, 1> timers {};
    util::generate_timers( timers, std::chrono::seconds { 1 } );
    timers[0].control.timer_irq = true;

    // Setup timer 0 IRQ
    reg::ie::write( interrupt_mask { .timer_0 = true } );
    reg::ime::emplace( true );

    // Start the timer
    reg::tm0d_cnt::write( timers[0] );

    io::keypad_manager keypad;
    while ( true ) {
        // BIOS functions unusable with pre-emptive context switching
        while ( reg::vcount::read() < 160 ) {}
    }
    __builtin_unreachable();
}
```