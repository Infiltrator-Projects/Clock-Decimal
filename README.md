# French Revolutionary Decimal Clock

French revolutionary decimal time divided a day into ten hours, each of one hundred minutes of one hundred seconds. This reform of the dial was separable from the Republican calendar. The present resource applies the arithmetic to the caller’s local day.

The InfiltratorOS clock resource `decimal` implements the rules in the [French Revolutionary Decimal Clock manual](docs/GUIDE.pdf). The PDF includes the historical convention, calculations, numerical limits, worked examples, vocabulary, public interface, reconstruction procedure and tests.

- [History, cultural use and regional variants](docs/HISTORY.md) · also in the [manual](docs/GUIDE.pdf#page=12) from page 12
- [Source history](SOURCE.md)

## Build and verify

Use a native GNU/Linux C++20 toolchain with Make, Bash and binutils. The public declarations are included. No Common source checkout or third-party development library is required for a normal build or test.

```sh
make -j2
make check
make audit-authorities
make sanitise
```

The portable resource is `build/French Revolutionary Decimal Clock.so`. Use `make deb` in a clean Git checkout for the portable Debian package or `make native-deb` for profile-guided compilation. The existing release workflow retains its source and Common revision identities.

## Model boundary

This is a wall reading for the supplied offset. The calling system resolves the zone at the instant and handles forward gaps and repeated hours. Two instants can have the same face during a rollback. A time string alone cannot identify the original instant.

## Installed files

The portable and native packages install `/System/Libraries/Clocks/French Revolutionary Decimal.so` and `/System/Resources/Manuals/Clocks/French Revolutionary Decimal.pdf`. The package identifier remains `clock-decimal`.
