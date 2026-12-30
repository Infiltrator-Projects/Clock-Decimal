# French Revolutionary Decimal Clock · model

[Complete reference](reference/README.md) · [Rebuild and test](reference/REBUILD.md) · [Coverage register](reference/COVERAGE.md)

French revolutionary decimal time divided a day into ten hours, each of one hundred minutes of one hundred seconds. This reform of the dial was separable from the Republican calendar. The present resource applies the arithmetic to the caller’s local day.

Use 100000 equal steps per day in fine mode. One step lasts 864000 microseconds, a minute 86.4 ordinary seconds, an hour 8640 seconds. Decompose the index into hours by division by 10000, minutes by division by 100 modulo 100 and seconds modulo 100. In coarse mode retain only the first 1000 steps. The phase fraction is (10000h+100m+s)/100000.
