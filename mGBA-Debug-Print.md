mGBA contains logging utilities available from within a GBA ROM.    
The official mGBA C implementation is available in the [mGBA GitHub](https://github.com/mgba-emu/mgba/tree/master/opt/libgba).

gba++ provides a C++ style string buffer implementation of mGBA's printing functions, this allows for C++ style string stream functions to be used.

# API Definition

```cpp
namespace mgba {

  enum log_type {
    log_fatal,
    log_error,
    log_warn,
    log_info,
    log_debug
  };

  class streambuf : public std::stringbuf {
  public:
    streambuf( log_type level );
  };

}
```
Reference for [std::stringbuf](https://en.cppreference.com/w/cpp/io/basic_stringbuf).

# Examples

## Basic "Hello, world!"

```cpp
#include <gba/gba.hpp>
using namespace gba;

static auto info_buf = mgba::streambuf( mgba::log_info );

int main( int argc, char * argv[] ) {
  auto info_stream = std::ostream( &info_buf );

  info_stream << "Hello, world!" << std::flush;
    
  return 0;
}
```

## With exceptions

```cpp
#include <gba/gba.hpp>
using namespace gba;

int main( int argc, char * argv[] ) {
  mgba::streambuf * info_buf;
  try {
    info_buf = new mgba::streambuf( mgba::log_info );
  } catch ( ... ) {
    // Failed to open mGBA debug print
    return 0;
  }

  auto info_stream = std::ostream( info_buf );

  info_stream << "Hello, world!" << std::flush;
  
  return 0;
}
```

## Logging fatal exceptions

Unlike the other logging types, log_fatal will stop mGBA from executing and will display a message.    
This makes it ideal for reporting fatal runtime exceptions that should not continue execution.

```cpp
#include <gba/gba.hpp>
using namespace gba;

static auto fatal_buf = mgba::streambuf( mgba::log_fatal );

int main( int argc, char * argv[] ) {
  auto fatal_stream = std::ostream( &fatal_buf );

  try {
    throw 42;
  } catch ( int e ) {
    info_stream << "An exception occurred: " << e << std::flush;
    // mGBA will stop the ROM and display the message "An exception occurred: 42"
  }
  
  return 0;
}
```
