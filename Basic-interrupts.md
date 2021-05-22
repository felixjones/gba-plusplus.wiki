libgba, Tonclib and agbabi interrupts are all compatible with gba-plusplus.

The examples below use [agbabi](https://github.com/felixjones/agbabi) interrupts as they require fewer lines of code.

# Example VSync

```c++
#include <gba/gba.hpp>
#include <gba/ext/agbabi.hpp>

using namespace gba;

int main() {
    // Including ext/agbabi.hpp implicitly initializes the IRQ handler with a minimal default

    // Setup a VBlank IRQ
    reg::dispstat::write( display_status { .vblank_irq = true } );
    reg::ie::write( interrupt_mask { .vblank = true } );
    reg::ime::emplace( true );

    while ( true ) {
        bios::vblank_intr_wait();
    }
    __builtin_unreachable();
}
```

# Example 1 second timer

```c++
#include <gba/gba.hpp>
#include <gba/ext/agbabi.hpp>

using namespace gba;

int main() {
    // Including ext/agbabi.hpp implicitly initializes the IRQ handler with a minimal default

    // Generate a 1 second timer
    std::array<timer_counter_control, 1> timers {};
    util::generate_timers( timers, std::chrono::seconds { 1 } );
    timers[0].control.timer_irq = true;

    // Setup timer 0 IRQ
    reg::ie::write( interrupt_mask { .timer_0 = true } );
    reg::ime::emplace( true );

    // Start the timer
    reg::tm0d_cnt::write( timers[0] );

    while ( true ) {
        bios::intr_wait( true, interrupt_mask { .timer_0 = true } );
    }
    __builtin_unreachable();
}
```