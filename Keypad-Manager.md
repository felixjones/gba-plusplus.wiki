The keypad manager is one of the few helper classes that has its own internal state. As a result, care must be taken if it is to be used amongst other input managers.

# Definition

The `KeypadSource` must provide an `address` and `type` static member and `type` must be `gba::keypad`. A `gba::imemmap` with `gba::keypad` fits this criteria (such as `gba::reg::keyinput`)

```c++
namespace gba {
    template <class KeypadSource>
    class keypad_manager {
    public:
        constexpr keypad_manager() noexcept;

        auto& poll() noexcept;

        [[nodiscard]]
        constexpr gba::int32 axis_x() const noexcept;

        [[nodiscard]]
        constexpr gba::int32 axis_y() const noexcept;

        [[nodiscard]]
        constexpr bool is_down( gba::key_mask mask ) const noexcept;

        [[nodiscard]]
        constexpr bool is_up( gba::key_mask mask ) const noexcept;

        [[nodiscard]]
        constexpr bool is_switched( gba::key_mask mask ) const noexcept;

        [[nodiscard]]
        constexpr bool switched_down( gba::key_mask mask ) const noexcept;

        [[nodiscard]]
        constexpr bool switched_up( gba::key_mask mask ) const noexcept;

        [[nodiscard]]
        constexpr bool any_switched_down( gba::key_mask mask ) const noexcept;

        [[nodiscard]]
        constexpr bool any_switched_up( gba::key_mask mask ) const noexcept;

        constexpr gba::key_mask key_mask() const noexcept;
    };
}
```

`using gba::io::keypad_manager = gba::keypad_manager<gba::reg::keyinput>` is also provided for convenience.

# Example "Reset Keys"

Implements the common A+B+Start+Select reset combination.

```c++
#include <gba/gba.hpp>
#include <gba/ext/agbabi.hpp>

using namespace gba;

constexpr auto reset_keys = key::button_a | key::button_b | key::start | key::select;

constexpr auto reset_all_mask = bios::reset_flags {
    .ewram = true,
    .iwram = true,
    .palette = true,
    .vram = true,
    .oam = true,
    .reg_sio = true,
    .reg_sound = true,
    .reg = true
};

int main() {
    reg::dispstat::write( display_status { .vblank_irq = true } );
    reg::ie::write( interrupt_mask { .vblank = true } );
    reg::ime::emplace( true );

    io::keypad_manager keypad;
    while ( keypad.poll().is_up( reset_keys ) ) {
        bios::vblank_intr_wait();
    }

    reg::dispcnt::write( display_control { .force_blank = true } );
    reg::ime::emplace( false );
    while ( keypad.poll().is_down( reset_keys ) ) {
        // Trap whilst held
    }
    bios::register_ram_reset( reset_all_mask );
}
```