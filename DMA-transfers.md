# Registers
* `gba::reg::dma#sad`
  * Source address
* `gba::reg::dma#dad`
  * Destination address
* `gba::reg::dma#cnt_l`
  * Low half of control register. This is the number of transfers to be performed.
* `gba::reg::dma#cnt_h`
  * High half of control register. The is the `gba::dma_control` structure.
* `gba::reg::dma#cnt`
  * Low and high halves of the control register combined into `gba::dma_transfer_control` structure.

# Examples

Below are DMA partial equivalents to `std::memcpy` for copying words and half-words.

```c++
#include <gba/gba.hpp>

using namespace gba;

void * dma3_word_copy( void * destination, const void * source, std::size_t num ) {
    reg::dma3cnt_h::emplace(); // Clear any current transfers

    reg::dma3sad::emplace( reinterpret_cast<uint32>( source ) );
    reg::dma3dad::emplace( reinterpret_cast<uint32>( destination ) );

    reg::dma3cnt::write( {
        .transfers = uint16( num / sizeof( uint32 ) ),
        .control = { .type = dma_control::type::word, .enable = true }
    } );

    return destination;
}

void * dma3_half_copy( void * destination, const void * source, std::size_t num ) {
    reg::dma3cnt_h::emplace(); // Clear any current transfers

    reg::dma3sad::emplace( reinterpret_cast<uint32>( source ) );
    reg::dma3dad::emplace( reinterpret_cast<uint32>( destination ) );

    reg::dma3cnt::write( {
        .transfers = uint16( num / sizeof( uint16 ) ),
        .control = { .type = dma_control::type::half, .enable = true }
    } );

    return destination;
}
```