# Reading the French Revolutionary Decimal Clock

Each day has ten decimal hours, each hour has 100 decimal minutes, and each minute has 100 decimal seconds. The reading rolls from 9:99:99 to 0:00:00 at local midnight.

Local midnight is 0:00:00, conventional noon is 5:00:00, and 18:00 is 7:50:00. When seconds are hidden, 7:50 is the same reading at decimal-minute resolution.

## Calculation

The clock obtains local microseconds of day using integer arithmetic. It scales the integer day phase by 100000 ticks per 86400000000 microseconds, flooring the displayed tick. Without seconds it uses 1000 ticks per day. The next visible tick is scheduled at the following boundary, rounded upward to a millisecond.

## Limits

This implementation uses the supplied civil offset, not historical Paris mean time. It does not require geographic coordinates. It is not a reconstruction of historical local timekeeping or a separate astronomical day.

## Background

The notation follows French Revolutionary decimal-time arithmetic. It is distinct from the French Republican date calendar and can be selected independently of that calendar.

The model is implemented in [clock.hpp](../src/clock.hpp) and checked separately in [reference.hpp](../tests/reference.hpp).
