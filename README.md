# SoundFont Spec Implementation Test v3.2
A specification-compliance test for SoundFont synthesizers.

*Updated 12/23/26 by S. Christian Collins*

:memo: **HELP WANTED!** If someone could send me audio of this test recorded on a Sound Blaster Live! running the Creative Labs drivers with reverb and chorus enabled, I would be much obliged. You can upload your recording to [this bug report](https://github.com/mrbumpy409/SoundFont-Spec-Test/issues/2).

## Overview

The following tests will check to see if your SoundFont player is compatible with the SoundFont [2.01](https://github.com/davy7125/soundfont-standard-v3/blob/master/sfspec21.pdf) and/or [2.04](https://github.com/davy7125/soundfont-standard-v3/blob/master/sfspec24.pdf) specification. This test does not cover every feature defined in the spec, but passing this test means a SoundFont player should be able to render most SoundFonts with 100% accuracy.

Recordings of the test using several prominant SoundFont synthesizers are included in the `recordings` folder. Currently, the most standards-compliant SoundFont synth is FluidSynth, so I recommend using the `FluidSynth 2.6.3, default fx, sinc25 interp.flac` recording as a reference when comparing any other test results. The `Sound Blaster Audigy2 ZS, custom fx.flac` recording is also a good reference as the best hardware implementation of the SoundFont 2.01 standard.

To run the test, load the accompanying SoundFont bank into your SoundFont synth as bank 0, and then play the MIDI file. A scorecard of test results can be found [here](https://docs.google.com/spreadsheets/d/1QzqA9IetT7MVDhG-oSFAWrciyg6O-oaQ_hGsl8fKeSo/edit?usp=sharing). You can submit your synth's test results for analysis and inclusion on the scorecard [here](https://github.com/mrbumpy409/SoundFont-Spec-Test/discussions/6).

## Tests

### Test 1: Volume envelope

This test uses all six envelope stages, each lasting exactly 1 second\*. The stages are *delay*, *attack*, *hold*, *decay*, *sustain*, and *release*. The attack should be a convex curve, while the remaining envelope stages should all be linear. Note that when viewing these stages on a waveform view based on amplitude (e.g., default Audacity view), the attack will appear linear, and the other phases will appear concave. The test starts with a click. You should hear the note's volume change according to the following envelope shape (as viewed on a dB scale):

![image](images/sf2-envelope.svg)

_\* – The decay speed is based on the time it would take to decay from **0 dB** to **-96 dB**, but since the sustain level is **-12 dB**, the time spent actually decaying the sound is much shorter than 1 second._

### Test 2: Modulation envelope

This test uses all six envelope stages, each lasting exactly 1 second\*. The stages are *delay*, *attack*, *hold*, *decay*, *sustain*, and *release*. The attack should be a convex curve, while the remaining envelope stages should all be linear. You should hear the note's pitch change according to the following envelope shape:

![image](images/sf2-envelope.svg)

_\* – The decay speed is based on the time it would take to decay from **100%** to **0%** pitch modulation, but since the sustain level is **50%**, the time spent actually decaying the sound is only half a second._

### Test 3: Key number to decay

You should hear five tones at the same pitch, each one increasing in duration of the decay phase.

### Test 4: Key number to hold

You should hear five tones at the same pitch, each one increasing in duration of the hold phase.

### Test 5: Modulation LFO

You should hear the volume oscillating at a moderate speed (4 Hz). The LFO depth value is set to **6 dB**, which means the sample volume should oscillate between +6 dB and -6 dB. In a waveform view, the volume oscillation should appear as a triangle wave.

* **Test A:** Velocity = **127**. On Sound Blaster hardware with no attenuation to the sound at instrument or preset level, the sound cannot be further amplified. Therefore, the LFO will only cause a reduction in volume, but never a boost. In a waveform view, the volume peaks will appear to be “chopped off”. See the notes for [test 12](#test-12-negative-attenuation-amount) below. This volume limitation does not exist in FluidSynth or BASSMIDI.

* **Test B:** Velocity = **90**. Since there is attenuation to the sound due to the lower note velocity, the LFO should be able to both amplify and attenuate the sound regardless of SoundFont synth used.

### Test 6: Vibrato LFO

You should hear the pitch oscillating at a moderate speed (4 Hz).

### Test 7: Mod wheel to LFO

Which LFO is activated by the mod wheel (CC1)? According to the SoundFont 2.01 and 2.04 specs, the mod wheel should add 50 cents to the vibrato LFO (LFO2), resulting in a moderate-speed vibrato (4 Hz) in this test.

SoundFont 2.0 and earlier devices such as the Sound Blaster Live! or AWE32 had the mod wheel activating the modulation LFO (LFO1) instead, which will result in a very fast vibrato (8.176 Hz) in this test.

### Test 8: Scale Tune / Root Key

You should hear three tones, all at the same pitch.

### Test 9: Initial filter cutoff

You should hear a white noise wave filtered using a low-pass filter at each of the following values:

| Cutoff frequency (Hz) |
| ----------------------|
| 20                    |
| 50                    |
| 100                   |
| 200                   |
| 500                   |
| 1,000                 |
| 1,500                 |
| 2,000                 |
| 3,000                 |
| 4,000                 |
| 5,000                 |
| 6,000                 |
| 7,000                 |
| 8,000                 |
| 9,000                 |
| 10,000                |
| 12,000                |
| 15,000                |
| 17,500                |
| 20,000                |

Note that Sound Blaster hardware has an unusual filter that is fully open at 8,000 Hz. FluidSynth implements a proper 2-pole lowpass filter. [See my video here](https://www.youtube.com/watch?v=Qid15khj68k) on this topic.

### Test 10: Filter resonance

You should hear a white noise wave filtered using a low-pass filter at 4,000 Hz while increasing the filter resonance (Q) using the following values:

| Filter Q (dB) |
| ------------- |
| 0             |
| 5             |
| 10            |
| 15            |
| 20            |
| 25            |
| 30            |
| 35            |
| 40            |
| 50            |
| 70            |
| 96            |

The Sound Blaster hardware filter resonance appears to be capped to a maximum of 20 dB.

### Test 11: Attenuation amount

Each 1 dB of attenuation set at the instrument or preset level should only attenuate the sound by 0.4 dB. This is a quirk of the Sound Blaster hardware that should be emulated for compatibility with existing SoundFonts. Recent versions of Polyphone translate this value in the editor so you can see the actual attenuation amount.

For this test, you will hear a series of tones getting progressively quieter, based on the table below:

| dB in SoundFont | actual dB attenuated |
|:---------------:|:--------------------:|
| 0               | 0                    |
| 5               | 2                    |
| 10              | 4                    |
| 15              | 6                    |
| 20              | 8                    |
| 25              | 10                   |
| 30              | 12                   |

When measured, the volume decrease between each tone should be exactly 2 dB.

### Test 12: Negative attenuation amount

Same as [Test 11](#test-11-attenuation-amount), but with preset attenuation set to **-12 dB**. All tones should play at the same volume.

On Sound Blaster hardware, a playing sample (or “voice”) can either be at full volume (0 dB) or attenuated below that level. No modulator, LFO or attenuation parameter value can raise the sample playback volume above this 0 dB limit. It is possible to set negative attenuation values at the preset level. However, if a voice has not been attenuated by a modulator (e.g., velocity, CC7, CC11), envelope, or by the attenuation value at the instrument level, then it cannot be boosted. In other words, a negative attenuation value in the preset can only boost the voice volume up to 0 dB, but never beyond.

### Test 13: Velocity to attenuation curve

Measured at the following velocities: **127**, **111**, **95**, **79**, **63**, **47**, **31**, **15**.

* **Test A:** default (should be 96 dB concave. The difference between velocity **127** and **111** should be **2.34 dB**)
* **Test B:** 144 dB concave
* **Test C:** 48 dB concave
* **Test D:** 96 dB linear
* **Test E:** modulator deleted from the instrument (all tones should be the same volume)

### Test 14: Velocity to filter cutoff (FC) curve

All tones should be the same volume, assuming [test 13](#test-13-velocity-to-attenuation-curve) is passed. Measured at the following velocities: **127**, **111**, **95**, **79**, **63**, **47**, **31**, **15**, with filter cutoff set to 4,000 Hz, and filter resonance at 10 dB.

#### Test 14-A: default modulator

The result of this test will vary depending on which spec version is implemented by the SoundFont synth:

* **2.01 spec:** You should hear no filtering as the velocity decreases from **127** to **64**, and then a sudden jump to **-1200** cents filtering when the velocity reaches **63**. From there, the filtering gradually increases as you approach velocity **0** to a total of **-2400** cents. This sudden jump in filtering is caused by the default modulator's use of a negative unipolar switch as the secondary modulator source.

  This version of the default _velocity-to-filter-cutoff_ modulator was a mistake. From the description in section 8.4.2 of the SoundFont 2.01 spec, it is clear the developers were trying to recreate the behavior of the Sound Blaster AWE32/Live! filter whereby gradual filtering would occur from velocities **127** through **64**, and then *no further filtering* would occur below velocity **64**. However, this desired behavior is not possible with the described model, and is actually not possible at all using a negative unipolar primary modulator source. After the hardware implementation had been created (E-MU APS, Sound Blaster Audigy series), the developers realized their mistake and redesigned the default modulator for the SoundFont 2.04 spec, removing the secondary source (switch) entirely.

* **2.04 spec:** There shuld be moderate filtering (-2400 cent curve) as the velocity decreases from **127** to **0** with no sudden jump in the middle.

* **Earlier spec versions:** You should hear no filtering. In earlier spec versions, filtering only occurs when the volume envelope attack is at **8 ms** or higher (**7 ms** on the Sound Blaster AWE32), and thus won't be triggered in this test.

Because of this inconsistent behavior and the different way each version of this modulator must be canceled/overridden by the SoundFont designer, many SoundFont synths including FluidSynth and BASSMIDI choose not to implement this default modulator at all. Regardless, I encourage all SoundFont designers to cancel both 2.01 and 2.04 versions of this modulator in their instruments to ensure consistent filter behavior when played in different synthesizers. Canceling these modulators is done at the instrument level (not preset), and in [Polyphone](https://www.polyphone.io/) looks like this (2.01 modulator on top, 2.04 modulator on bottom):

![image](images/default-fc-modulator-cancel.png)

If you wish to use velocity-based filtering, then change the amount on the 2.04 modulator as desired (default = **-2400 cents**).

#### Test 14-B: -7200 cent curve

The result should be a smooth progression over a wide frequency range for the low pass filter, with noticeably more filtering at low velocities than the default _velocity-to-filter-cutoff_ modulator.

#### Test 14-C: Old SoundFont 2.0 behavior (SB AWE32/64 and Live!)

On the Sound Blaster Live!, a volume envelope attack of **8 ms** or greater enables a _velocity-to-filter-cutoff_ modulator. The same is true on AWE32/64 with volume envelope attack of **7 ms** or greater.

I have designed this test to provide the same result on all SoundFont versions via different mechanisms. You should hear gradual filtering from velocities **127** (0 cents) through **64** (-2800 cents), and then no further filtering below velocity **64**.

On SoundFont 2.0 devices, the above described filtering will occur automatically due to the volume envelope attack being set to **8 ms**. On SoundFont 2.01 and 2.04 devices, the AWE32/Live! filtering is emulated using modulators. If a SoundFont 2.01/2.04 compliant synth fails this test, it might not be properly handling modulators with multiple sources.

#### Test 14-D: 2.01 spec default modulator canceled

Tests to see if the synth responds to the 2.01 spec method of canceling the default _velocity-to-filter-cutoff_ modulator. If so, all tones should have the same filtering. Ignore this test if the default modulator is not implemented (see **Test 14-A**).

#### Test 14-E: 2.04 spec default modulator canceled

Tests to see if the synth responds to the 2.04 spec method of canceling the default _velocity-to-filter-cutoff_ modulator. If so, all tones should have the same filtering. Ignore this test if the default modulator is not implemented (see **Test 14-A**).

### Test 15: CC1 to filter cutoff

You should hear a smooth opening and closing of the filter, which is being controlled by the mod wheel (CC1). If this isn't implemented, you will probably hear vibrato instead.

### Test 16: Sample Offset

You should hear either “supported” or “not supported”. Strangely, the Sound Blaster Live! does not support sample offset, even though the AWE32/64 does.

### Test 17: Reverb

* **Test A:** Instrument-level reverb = **0%**, **33.3%**, **66.6%** and **100%**.
* **Test B:** MIDI CC 91 reverb = **0** (0%), **42** (33.3%), **85** (66.6%) and **127** (100%).
* **Test C:** Both instrument-level and MIDI CC91 reverb = **0%**, **33.3%**, **66.6%** and **100%**.

### Test 18: Chorus

* **Test A:** Instrument-level chorus = **0%**, **33.3%**, **66.6%** and **100%**.
* **Test B:** MIDI CC 93 chorus = **0** (0%), **42** (33.3%), **85** (66.6%) and **127** (100%).
* **Test C:** Both instrument-level and MIDI CC 93 chorus = **0%**, **33.3%**, **66.6%** and **100%**.

### Test 19: Sample interpolation quality

This test must be performed by ear. If the sound is grainy, a low quality interpolation method (e.g., “linear”) is probably being used.

### Test 20: Pitch bend modulators

* **Test A:** Default (+/- 2 semitones). You should hear middle C bend down a whole step and back, then up a whole step and back.
* **Test B:** Modulator removed. You should hear no pitch change.
* **Test C:** Inverted. You should hear middle C bend up a whole step and back, then down a whole step and back.

### Test 21: Exclusive class

Very short noise = exclusive class is supported
Long noise = exclusive class is not supported

### Test 22: Panning

Tests for correct panning behavior when using both mono and stereo samples. Each test will play nine tones progressing from left to right in the stereo field. A mono sample panned fully left (**-50%** internal to the SoundFont) should play only through the left speaker. A stereo sample panned fully left should have the left sample played only through the left speaker and the right channel played centered. This behavior should of course be mirrored when panning to the right (**50%** internally). The stereo sample for this test contains two sine waves an octave apart, the lower tone fully in the left channel and the higher tone fully in the right channel.

Please refer to this chart for the values of the nine tones played in the tests below:

| Test A/C (internal) | Test E (internal) | Test B/D/F (CC10) |
|:--------------------|:------------------|:------------------|
| -50%                | -100%             | 0                 |
| -37.5%              | -75%              | 16                |
| -25%                | -50%              | 32                |
| -12.5%              | -25%              | 48                |
| 0%                  | 0%                | 64                |
| 12.5%               | 25%               | 80                |
| 25%                 | 50%               | 96                |
| 37.5%               | 75%               | 112               |
| 50%                 | 100%              | 127               |

#### Test 22-A

Mono sine wave using internal pan values **-50%** – **50%**.

* **-50%** and **50%** should result in fully left and right panned samples, respectively.

#### Test 22-B

Mono sine wave using MIDI CC 10 (pan) values **0** – **127**, which should correspond to the results in **Test 22-A** above.

* Note that CC 10 value **127** corresponds to **49.22%** (right) pan, not true **50%**, though some synthesizers may compensate for this. Every other value should create a perfect sonic match with **Test 22-A** above.

#### Test 22-C

Stereo sine waves using internal pan values **-50%** – **50%**.

* At **-50%** (left), you should hear the higher-pitched sine wave (the sample's right channel) playing centered—*not* fully panned left. Panned **50%** (right), it is the lower-pitched sine wave (the sample's left channel) that should now be centered.

#### Test 22-D

Stereo sine waves using MIDI CC 10 (pan) values **0** – **127**, which should correspond to the results in **Test 22-C** above.

* Note that CC 10 value **127** corresponds to **49.22%** (right) pan, not true **50%**, though some synthesizers may compensate for this. Every other value should create a perfect sonic match with **Test 22-C** above.

#### Test 22-E

Stereo sine waves using internal pan values **-100%** – **100%**.

* At **-100%**, both channels of the stereo sample should be fully panned to the left. At **100%**, everything is fully to the right.

#### Test 22-F

By overriding the default CC10-to-pan modulator, it is possible to use MIDI CC 10 to replicate the results from **Test 22-E** above.

* This test should sound identical to **Test 22-E** above (with the aforementioned exception of CC value 127). However, if the SoundFont synth does not support overriding the default CC10-to-pan modulator, then it will sound identical to **Test 22-D** instead.

### Test 23: Other common modulators

Testing every single modulator combination is beyond the scope of this test, as this would require an absurd number of tests. Instead, this section tests only the modulator configurations I have commonly used in my own SoundFonts (besides the _velocity-to-attenuation_ and _velocity-to-filter-cutoff_ modulators that have already been tested). If you know the SoundFont engine being tested has not implemented modulators, then you can stop the test here.

For each test below, I have listed [GeneralUser GS](https://www.schristiancollins.com/generaluser) presets that use that particular modulator configuration.

#### Test 23-A: “Note-On key number” to “Attenuation (dB)”

Measured at the following MIDI keys: **0**, **64**, **127**. You should hear three sine wave tones, each **6 dB** quieter than the previous.

GeneralUser GS presets using this modulator:

* 000:078 Whistle

#### Test 23-B: “Note-On key number” to “Pan [-50;50]”

Measured at the following MIDI keys: **0**, **64**, **127**. You should hear a sine wave panned **fully left**, **center**, and then **fully right**.

GeneralUser GS presets using this modulator:

* 000:006 Harpsichord
* 008:006 Coupled Harpsichord
* 011:006 Harpsichord noVel
* 012:006 Coupled Harpsi noVel
* 000:019 Pipe Organ
* 011:019 Pipe Organ noVel

#### Test 23-C: “Note-On key number” to “Filter, cutoff (Hz)”

Measured at the following MIDI keys: **0**, **64**, **127**, with filter cutoff set to **1444 Hz**, filter resonance at **10 dB**, and bipolar linear modulation amount at **4622**. You should hear noise with the filter cutoff at **100 Hz**, **1444 Hz**, and **19,995 Hz**.

GeneralUser GS presets using this modulator:

* 000:007 Clavinet
* 000:011 Vibraphone
* 011:011 Vibraphone No Trem.
* 000:025 Steel Guitar
* 008:025 12-String Guitar
* 016:025 Mandolin
* 000:033 Finger Bass
* 000:034 Pick Bass
* 000:036 Slap Bass 1
* 000:038 Synth Bass 1
* 001:038 Synth Bass 101
* 008:038 Acid Bass
* 000:060 French Horns
* 001:060 Solo French Horn
* 000:061 Brass Section
* 000:063 Synth Brass 2
* 000:078 Whistle
* 000:081 Saw Lead
* 000:087 Bass & Lead
* 012:127 Shooting Star

#### Test 23-D: “Note-On velocity” to “Mod env → filter (c)”

Measured at the following velocities: **1**, **64**, **127**, with filter cutoff set to **100 Hz** filter resonance at **10 dB**, and positive linear modulation amount at **9244**. You should hear noise with the filter cutoff at **104 Hz**, **1444 Hz**, and **19,990 Hz**.

GeneralUser GS presets using this modulator:

* 000:004 Tine Electric Piano
* 008:004 Chorused Tine EP
* 011:004 Tine & FM EPs
* 012:004 Bell Tine EP
* 000:007 Clavinet
* 000:025 Steel Guitar
* 008:025 12-String Guitar
* 000:030 Distortion Guitar
* 008:030 Feedback Guitar
* 000:032 Acoustic Bass
* 000:033 Finger Bass
* 000:034 Pick Bass
* 000:036 Slap Bass 1
* 000:038 Synth Bass 1
* 001:038 Synth Bass 101
* 008:038 Acid Bass
* 012:038 Mean Saw Bass
* 012:048 Full Orchestra
* 013:048 Woodwind Choir
* 000:056 Trumpet
* 000:057 Trombone
* 000:059 Muted Trumpet
* 000:060 French Horns
* 001:060 Solo French Horn
* 000:063 Synth Brass 2
* 000:065 Alto Sax
* 000:071 Clarinet
* 000:081 Doctor Solo
* 000:087 Bass & Lead
* 002:102 Echo Pan
* 128:000 Standard Kit 1: Kick Drum 1 (36)
* 128:001 Standard Kit 3: Kick Drum 1 (36)
* 128:127 CM-64/32L: Kick Drum 1 (36)

#### Test 23-E: “Note-On velocity” to “Mod env → pitch (c)”

Measured at the following velocities: **1**, **64**, **127**. You should hear pitches at roughly **C3**, **C4** (middle C), and **C5**.

GeneralUser GS presets using this modulator:

* 000:071 Clarinet
* 012:048 Full Orchestra
* 013:048 Woodwind Choir
* 003:123 Bird 2

#### Test 23-F: “Note-On velocity” to “Sample start offset”

You should hear either “supported” or “not supported”.

GeneralUser GS presets using this modulator:

* 000:006 Harpsichord
* 000:039 Synth Bass 2
* 000:044 Tremolo Strings
* 000:048 Fast Strings
* 000:049 Slow Strings
* 011:049 Velo Strings
* 000:060 French Horns
* 000:109 Bagpipes

#### Test 23-G: “Note-On velocity” to “Vol env attack (s)”

Measured at the following velocities: **1**, **64**, **127**. You should hear the note attack get progressively longer.

GeneralUser GS presets using this modulator:

* 000:030 Distortion Guitar
* 008:030 Feedback Guitar
* 012:048 Full Orchestra
* 013:048 Woodwind Choir
* 000:041 Viola
* 000:044 Tremolo Strings
* 000:046 Orchestral Harp
* 000:048 Fast Strings
* 000:049 Slow Strings
* 011:049 Velo Strings
* 000:056 Trumpet
* 000:057 Trombone
* 000:059 Muted Trumpet
* 000:061 Brass Section
* 000:071 Clarinet
* 000:079 Ocarina
* 128:000 Standard Kit 1: Snare Drum 2 (40)
* 128:001 Standard Kit 3: Snare Drum 2 (40)
* 128:127 CM-64/32L: Snare Drum 2 (40)

#### Test 23-H: “Note-On velocity” to “Vol env decay (s)”

Measured at the following velocities: **1**, **64**, **127**. You should hear the notes get progressively longer.

GeneralUser GS presets using this modulator:

* 000:060 French Horns
* 128:000 Standard Kit 1: Kick Drum 1 (36), Snare Drum 2 (40)
* 128:001 Standard Kit 3: Kick Drum 1 (36), Snare Drum 2 (40)
* 128:008 Room Kit: Room Snare 2 (40)
* 128:016 Power Kit: Power Snare 1 (38), Power Snare 2 (40)
* 128:025 808/909 Kit: 909 Snare Drum (40)
* 128:026 Dance Kit: 909 Snare Drum (40)
* 128:127 CM-64/32L: Kick Drum 1 (36), Snare Drum 2 (40)

#### Test 23-I: “Note-On velocity” to “Vol env release (s)”

Measured at the following velocities: **1**, **64**, **127**. You should hear the notes get progressively longer.

GeneralUser GS presets using this modulator:

* 000:044 Tremolo Strings
* 000:048 Fast Strings
* 000:049 Slow Strings
* 011:049 Velo Strings
* 128:000 Standard Kit 1: Snare Drum 2 (40)
* 128:001 Standard Kit 3: Snare Drum 2 (40)
* 128:008 Room Kit: Room Snare 2 (40)
* 128:016 Power Kit: Power Snare 1 (38), Power Snare 2 (40)
* 128:025 808/909 Kit: 909 Snare Drum (40)
* 128:026 Dance Kit: 909 Snare Drum (40)
* 128:127 CM-64/32L: Snare Drum 2 (40)

#### Test 23-J: “Note-On velocity” to “Mod env attack (s)”

Measured at the following velocities: **1**, **64**, **127**. You should hear white noise with an upward filter sweep that gets progressively longer.

GeneralUser GS presets using this modulator:

* 012:048 Full Orchestra
* 013:048 Woodwind Choir
* 000:056 Trumpet
* 000:057 Trombone
* 000:059 Muted Trumpet
* 000:060 French Horns
* 001:060 Solo French Horn
* 000:071 Clarinet
* 000:079 Ocarina

TODO: use negative curve for this one.

#### Test 23-K: “Note-On velocity” to “Mod env decay (s)”

Measured at the following velocities: **1**, **64**, **127**. You should hear white noise with a downward filter sweep that gets progressively longer.

GeneralUser GS presets using this modulator:

* 000:060 French Horns

#### Test 23-L: “Note-On velocity” to “Mod env release (s)”

Measured at the following velocities: **1**, **64**, **127**. You should hear white noise with a downward filter sweep that gets progressively longer (while fading out).

#### Test 23-M: “Note-On velocity” to “Tuning (cents)”

Measured at the following velocities: **1**, **64**, **127**. You should hear pitches at roughly **C3**, **C4** (middle C), and **C5**.

GeneralUser GS presets using this modulator:

* 000:079 Ocarina (minimal effect)

#### Test 23-N: “Note-On velocity” to “Filter, resonance (dB)”

Measured at the following velocities: **1**, **64**, **127**. You should hear three noise samples with **no emphasis**, **10 dB emphasis**, and **20 dB emphasis**.

GeneralUser GS presets using this modulator:

* 000:033 Finger Bass
* 000:034 Pick Bass
* 000:056 Trumpet
* 000:057 Trombone
* 000:060 French Horns

## Additional Notes

Most of the sine wave tests peak at the same volume, and I have normalized this peak at **-6 dB** in all of the recordings I have provided with this project. Recordings provided by other users may or may not also be normalized in this way. A strange quirk, however, appears in the Sound Blaster recordings, where there are slight volume differences between many of these tests (e.g., the volume envelope test peaks at **-5.251 dB**, whereas the modulation envelope test peaks at **-6 dB**). I have scoured both the SoundFont and MIDI file for anything that could be the cause and have come up empty. My best guess as to why this happens is that there is some undefined behavior in the Sound Blaster volume envelope whereby certain parameters can cause an unexpected effect on the sample volume. More tests would need to be developed to find out for sure.
