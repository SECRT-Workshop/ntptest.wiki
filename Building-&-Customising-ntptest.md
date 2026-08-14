
ntptest is a single self-contained C++ file, building it is pretty
simple. There are no dependencies beyond a C++17 capable
compiler and the standard C library.

## Requirements

- `g++` (GCC 7 or later, C++17 support is required)
- Standard POSIX headers

On Debian/Ubuntu: `sudo apt install g++ build-essential`
On Arch: `sudo pacman -S gcc`

## Basic building

```bash
g++ -O2 -std=c++17 -o ntptest ntptest.cpp -lm
```

This is a dynamically linked build, it's best for use only on the local system. If you want a
portable binary that runs on any compatible Linux system without worrying about library
versions, you may build it as static.

```bash
g++ -O2 -std=c++17 -static-libstdc++ -static-libgcc -o ntptest ntptest.cpp -lm
```

Or fully static (requires `libstdc++.a` to be installed):

```bash
g++ -O2 -std=c++17 -static -o ntptest ntptest.cpp -lm
```

> The official release binaries are built fully static. The `getaddrinfo`
> warning you may see during a fully static build is a glibc advisory —
> it's harmless for normal use. The binary will still resolve hostnames
> correctly on any system using the same or newer glibc than the one
> it was linked against.

## Cross-Compiling

The release packages target three architectures. The cross-compilers
needed on Debian/Ubuntu:
```bash
sudo apt install g++-aarch64-linux-gnu   # arm64
sudo apt install g++-arm-linux-gnueabihf # armhf (32-bit ARM)
```

Then build the same way, just swapping the compiler:

```bash
# arm64
aarch64-linux-gnu-g++ -O2 -std=c++17 -static -o ntptest-arm64 ntptest.cpp -lm

# armhf
arm-linux-gnueabihf-g++ -O2 -std=c++17 -static -o ntptest-armhf ntptest.cpp -lm
```

Strip the binaries afterward to cut the size roughly in half:

```bash
aarch64-linux-gnu-strip ntptest-arm64
arm-linux-gnueabihf-strip ntptest-armhf
```

> Use the matching cross-strip tool — running the host `strip` on a
> foreign-arch binary won't work.

## Changing Defaults

The defaults for things like port, timeout, and display format are set
inline in the `Config` struct near the top of `ntptest.cpp`. If you find
yourself always passing the same flags, just change the defaults there
instead:

```cpp
struct Config {
    int  port     = 123;   // change if you're always hitting a non-standard port
    int  timeout  = 5;     // seconds — bump this on flaky networks
    int  count    = 1;     // default query count
    int  interval = 1;     // seconds between queries when count > 1
    std::string fmt;       // empty = "%Y-%m-%d %H:%M:%S", set one here to always use it
    bool utc      = false; // set to true to default to UTC output
    ...
};
```

## Identity / Branding Constants

At the top of the file, just below the license header:

```cpp
#define NTPTEST_VERSION   "1.0.0"
#define NTPTEST_DEVELOPER "SECRT Workshop"
#define NTPTEST_URL       "https://secrtworkshop.org"
#define NTPTEST_SUPPORT   "support@secrtworkshop.org"
#define NTPTEST_YEAR      "2026"
```

These feed into `--help`, `--version`, and the footer printed after
every query. Update `NTPTEST_VERSION` when cutting a new release.

## Adjusting the NTP Epoch Offset

```cpp
#define NTP_UNIX_DELTA 2208988800ULL
```

This is the number of seconds between January 1, 1900 (NTP epoch) and
January 1, 1970 (Unix epoch) — exactly 70 years. Don't touch this
unless you actually know why you would.

## Building the Arch Package Locally

If you have the source zip (`ntptest-1.0.0-archsrc.zip`):

```bash
unzip ntptest-1.0.0-archsrc.zip
cd ntptest-src-1.0.0
makepkg -si
```

`-s` pulls in any missing makedepends, `-i` installs the result via
pacman automatically. If you've modified `ntptest.cpp` before running
this, update the `sha256sums` line in the PKGBUILD to match:

```bash
sha256sum ntptest.cpp
```

Then replace the hash in `PKGBUILD` and run `makepkg -si` as normal.

## Questions / Issues

Reach out at [support@secrtworkshop.org](mailto:support@secrtworkshop.org)
or open an issue on the repository.