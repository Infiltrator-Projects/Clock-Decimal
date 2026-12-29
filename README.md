# French Revolutionary Decimal Clock

This clock represents a local civil day on a decimal scale, rather than the conventional 24-hour clock. It is a time display, not a change to the underlying timestamp.

Local midnight is 0:00:00, conventional noon is 5:00:00, and 18:00 is 7:50:00. When seconds are hidden, 7:50 is the same reading at decimal-minute resolution.

## Version 1.0.15

The review reproduced no clock-specific defect in the previous build. The rewrite retains the documented display rules and checks refresh boundaries, failed calls and short output buffers.

This freestanding C++20 module implements the existing version 1 clock interface. It has no dynamic imports, startup constructors or runtime library dependencies. The pinned Common checkout supplies the public interface, test loader and packaging helpers. Neither build requires ICU.

## Build and test

Use a Linux checkout with Git, GNU Make, GCC and G++ with C++20 support, binutils, Bash and dpkg.

```sh
git submodule update --init --recursive
make -j4 check
make -j4 audit-authorities
make -j4 sanitise
```

Use `make deb` for portable amd64 and `make native-deb` for a trained native package. The release workflow tests rewrite branches. Publication runs only on main.

[Illustrated guide](docs/GUIDE.pdf) · [Clock model](docs/MODEL.md) · [Benchmarks](docs/COMPARISON.md) · [Verification](docs/VALIDATION.md) · [Packaging](docs/PACKAGING.md) · [Source history](SOURCE.md)
