# Interpolation Render Time Notes

:memo: _**NOTE:** This test is not yet ready for release, so there is no proper documentation yet._

## Instrument Plugins - Windows

All render times are as reported by REAPER's export summary.

#### FluidSynthPlugin 0.8.1 w/ FluidSynth version: 2.6.1

* interp 0 (none): **32x realtime** (3s)
* interp 1 (linear): **31x realtime** (3s)
* interp 4 (cubic): **29x realtime** (3s)
* interp 5 (11th-order sinc): **2.6x realtime** (43s)
* interp 6 (17th-order sinc): **1.8x realtime** (64s)
* interp 7 (25th-order sinc): **1.2x realtime** (93s)

#### FluidSynthPlugin 0.8.1 w/ FluidSynth version: 2.6.2

* interp 0 (none): **32x realtime** (3s)
* interp 1 (linear): **30x realtime** (3s)
* interp 4 (cubic): **29x realtime** (3s)
* interp 5 (11th-order sinc): **2.6x realtime** (43s)
* interp 6 (17th-order sinc): **1.8x realtime** (64s)
* interp 7 (25th-order sinc): **1.2x realtime** (93s)

#### FluidSynthPlugin 0.8.1 w/ FluidSynth version: 2.6.3

* interp 0 (none): **34x realtime** (3s)
* interp 1 (linear): **33x realtime** (3s)
* interp 4 (cubic): **30x realtime** (3s)
* interp 5 (11th-order sinc): **2.6x realtime** (43s)
* interp 6 (17th-order sinc): **1.8x realtime** (64s)
* interp 7 (25th-order sinc): **1.2x realtime** (93s)

#### FluidSynthPlugin 0.8.1 w/ FluidSynth version: 2.6.4

* interp 0 (none): **34x realtime** (3s)
* interp 1 (linear): **33x realtime** (3s)
* interp 4 (cubic): **30x realtime** (3s)
* interp 5 (11th-order sinc): **6.1x realtime** (18s)
* interp 6 (17th-order sinc): **5.1x realtime** (22s)
* interp 7 (25th-order sinc): **4.0x realtime** (28s)

#### Falcosoft BassMidiVsti 1.7 w/ BASSMIDI version: 2.4.15.12

* linear: **33x realtime** (3s)
* 16-point sinc: **33x realtime** (3s)

This is a puzzling result that requires more investigation.

### Test Results

FluidSynth 2.6.4 introduces significant speed improvements when using sinc interpolation:

| FluidSynth Version | Interp                  | Render Time (sec.)     |
|:------------------:|:-----------------------:|:---------------------- |
| 2.6.3              | 5 (11th-order sinc)     | 43 (2.6x realtime)     |
| **2.6.4**          | **5** (11th-order sinc) | **18** (6.1x realtime) |
| 2.6.3              | 6 (17th-order sinc)     | 64 (1.8x realtime)     |
| **2.6.4**          | **6** (17th-order sinc) | **22** (5.1x realtime) |
| 2.6.3              | 7 (25th-order sinc)     | 93 (1.2x realtime)     |
| **2.6.4**          | **7** (25th-order sinc) | **28** (4.0x realtime) |
