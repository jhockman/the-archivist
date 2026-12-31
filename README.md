# The Archivist

<p align="left">
  <img src="https://github.com/user-attachments/assets/9be852bd-a7af-4edb-b8d2-a0f4d680d7b6" width="700">
</p>

<sub><i>Flood Tablet</i>, <i>Epic of Gilgamesh</i>, Tablet XI (K.3375). © The Trustees of the British Museum</sub>

A [Detuned Transmissions (DTND)](https://detunedtransmissions.com/) firmware for the [Noise Engineering Versio](https://noiseengineering.us/pages/world-of-versio/).

> *Recollection* is a re-presentation, the elapsed object reproduced and posited as having been, at will and repeatably. *Retention* exists as an axis of strata with the just-elapsed object held in the active present within the context of previously perceived experience. Each successive stratum retains those before it, the elapsed receding through a continuum towards an indistinct horizon. 

As an agent of retention and recollection, **The Archivist** is a compact performance processor for capturing and manipulating sound in 10hp. It offers two modes of sonic manipulation from distinct eras: **GRAINS** affords modern microsound exploration, while **TAPE** emulates early experimental tape procedures.

Each mode has a specialised sampling engine constructed from tuned misuse of various technologies from its era, resulting in unique aesthetic colouration across memory recall. **GRAINS** is inspired by 1980s/1990s digital codecs for decimation, bit reduction, and efficient storage (DPCM with residual *μ*-law companding and slope overload), with parameterisation over a granular engine and storage qualities. **TAPE** recreates analogue properties of reel-to-reel and cassette media, with the afforded manipulations—emulating various recording (EQ, noise), playback (saturation, wow/flutter, head tracking errors), splicing (looping) and effects processing (tape echo, pitch modulation). Both modes encourage a departure from the present by navigating retention strata to excavate old memories, which find expression through degradation that antiquated mediums impart. 

---
## NEWS

**29.12.2026** Firmware v1.2.1: fixed bug with **TAPE** **R-IN** (now stereo); **FSU CV INPUT** capture at **SW1=C**; tighter clock sync.

**24.12.2026** The Archivist plugin coming soon!

<p align="left">
  <img src="images/the-archivist-grains.png" width="345" height="383" alt="The Archivist plugin: GRAINS">
  <img src="images/the-archivist-tape.png" width="345" height="385" alt="The Archivist plugin: TAPE">
</p>

---
## MANUAL

*Video manual to follow; hardware panel imminent...*

* [Install](#install)
* [Overview](#overview)
* [Operation](#operation)
* [Modes](#modes): [GRAINS](#mode-1-grains-sw2xy) /// [TAPE](#mode-2-tape-sw2z)
* [Retention and Strata](#retention-and-strata)
* [Settings](#settings)
* [Examples](#examples)
* [Licence](#licence)

---

## INSTALL

1. Download [`the-archivist.bin`](https://raw.githubusercontent.com/jhockman/the-archivist/main/the-archivist.bin) from this page.
2. Put Versio into DFU mode (see the NE Versio firmware wizard for instructions).
3. Load the `.bin` using either the NE Versio firmware wizard on the [NE Versio page](https://noiseengineering.us/pages/world-of-versio/) or the [Electrosmith Daisy Bootloader page](https://flash.daisy.audio/).

## OVERVIEW

<img width="700" alt="fig1-readme" src="https://github.com/user-attachments/assets/a31fef4d-27c6-46f9-8136-29181d22e836" />

*Figure 1:* **GRAINS** and **TAPE** operation modes and retention strata. Highlighted stages depict dependence on chosen strata. 

## OPERATION

### SWITCHES
SW1 = Top (A/B/C); SW2 = Bottom (X/Y/Z).

| SWITCH | SETTING | MODE/CTRL | DESCRIPTION |
|---|---|---|---|
| **SW2** | X/Y | **GRAINS** | Granular engine.|
| **SW2** | Z | **TAPE** | Tape engine.|
| **SW1** | A/C | Main controls | Main controls for either mode; at **C**, **FSU CV INPUT** triggers capture.|
| **SW1** | B | Alt controls | Alternative controls for either mode.|

Parameter values are stored upon toggling **SW1** control pages and recalled on passthrough. *NB: starting the module with* **SW1=B** *will snapshot knob positions which are held on change to* **SW1=A/C**; *starting with* **SW1=C**, **FSU CV INPUT** *stays a clock until* **SW1** *is moved.*

### INPUTS AND OUTPUTS
| IN/OUT | DESCRIPTION |
|---|---|
| **L-IN** | Left input (mono input with **R-IN** unpatched).|
| **R-IN** | Right input. **TAPE** records **L-IN** and **R-IN** summed to mono.|
| **L/R-OUT** | Stereo output; spread controlled through **SETTINGS K2**.|

While captured, monitor follows the input so disengaging capture and re-enabling captures input (not module output).

### FSU BUTTON

| GESTURE | MODE | DESCRIPTION |
|---|---|---|
| **Tap** | **SW1=A/B/C** | Capture. |
| **Hold 10sec** | **SW1=A/B/C** | Enter **SETTINGS** page.|

**FSU Button** operation is equivalent in both modes; **FSU+Kx** has extra commands at **SW1=A/B/C**, described under the relevant modes. With a clock at the **FSU CV INPUT** (**SW1=A/B**), **TAPE** captures on the next beat. At **SW1=C**, triggers at the **FSU CV INPUT** toggle capture; the last tempo is held and **TAPE** captures without waiting for the beat. Captures are cleared upon mode switch or entering **SETTINGS**.

*NB*: While the device is continually recording, a capture takes the stratum’s full length back from the moment you hit the FSU button. If a capture is made before the played material can fill the durations of the longer strata, then it will result in silence (or earlier material) in these strata. After power on, captures are shortened to what has been recorded since.

### KNOBS
Knob parameterisation differs per mode and pages. Please see knob layout descriptions in the relevant sections. 

## MODES

### MODE 1: GRAINS (SW2=X/Y)

**GRAINS** is a microsound processor with wide ranging control offering a modeless continuum between reconstruction, pitch/time-scaling, cloud generation, and experimental techniques (Shepard tones, stochastic sequencing). Retention strata are modelled on the E-mu EII (1984) codec.

<p align="left">
<img src="https://github.com/user-attachments/assets/4c8648b5-247e-4b5d-97b9-dd3d2ba2a4b4" width="700">
</p>

*Figure 2:* The E-mu Emulator II (1985).

#### Main Controls (SW1=A/C)

| KNOB | SETTING | DESCRIPTION | RANGE |
|---|---|---|---|
| **K1** | MIX | Dry/wet. | CCW=dry input, CW=full effect.|
| **K2** | PITCH | Grain pitch. | Full CCW=−24 semitones (0v), unison (0.4, 2v), +12 semitones (0.6, 3v). Refer to [K2 Zones](#k2-zones) below for regions above 3v.|
| **K3** | RETENTION | Capture decimation and metrical duration (see [Retention and Strata](#retention-and-strata) below). | Discrete or continuous, per **SETTINGS K1**.|
| **K4** | DENSITY | Grain overlap. | Centre=maximum overlap; full CCW=minimum isochronous; full CW=minimum random.|
| **K5** | LENGTH | Grain length. | full CCW=20ms,full CW=2s |
| **K6** | SPEED | Speed and direction of playback. | Continuous; centre=0x, full CCW=−2x, full CW=+2x (detents at ±0.5x, ±1x and ±2x).|
| **K7** | SPRAY | Bipolar scatter of grains. | Centre=off (**LED4** green); CW=granular reverb ; CCW=scatter.|
| **FSU+K6** | POSITION | Grain read position behind now. | CW=now, CCW=furthest back.|

#### Alt Controls (SW1=B)

| KNOB | SETTING | DESCRIPTION | RANGE |
|---|---|---|---|
| **K1** | MIX | Dry/wet. | CCW=dry input, CW=full effect.|
| **K2** | DETUNE | Per-grain pitch deviation. | Centre=off. CCW=continuous spread up to ±12 semitones; CW=discrete interval sets.|
| **K3** | RETENTION | Capture decimation and metrical duration (see [Retention and Strata](#retention-and-strata) below). | Discrete or continuous, per **SETTINGS K1**.|
| **K4** | SWING / HUMANISE | Grain timing. | CCW of centre=swing; CW of centre=random lateness.|
| **K5** | WINDOW | Grain envelope shape. | Centre=Hann; CCW morphs to exp; CW morphs to reverse exp.|
| **K6** | REVERSE | Proportion of grains played backwards. | CCW=all forward, CW=all reverse.|
| **K7** | REVERB | Dattorro allpass diffusion with tank reverb. | CCW=dry; CCW to CW=tank decay 1–10 s; centre to CW=diffusion to full.|

#### **K4**: DENSITY 
* Sets the number and distribution of overlapping grains.
* Maximum density is generated at the centre position. At **K2**=unison, **K6**=1x, and **K7**=centre, maximum density is 4, and is increased automatically for cloud coverage, presence of pitch intervals, and **K7**=away from centre.
* Off centre, CCW or CW decreases the number of grains continuously or at synced metrical values (depending on **SETTINGS K5**). LED3 blinks at centre (maximum density).
* Anticlockwise settings generate grains at even amplitude and synchronous spacing.
* Clockwise settings generate grains at random amplitudes and asynchronous spacing.
* At either extreme setting, one grain is generated per four grain lengths.
* With trigger or clock signal in **FSU CV INPUT** (**SW1=A/B**), **K4** at min or max triggers grains (min = isochronous, max = random).

#### **K7**: SPRAY 
* Sets deviation of grain read positions from the read head.
* The point at which additional density becomes available varies with grain length, pitch and speed.

* Bipolar: Centre=off (**LED4**=green).
* Both CCW and CW scatter grains.
* **CW (granular reverb):** even grain distribution with inverse weighting to reduce amplitude and spectral content of older grains. Older grains are also distributed wider within stereo field (if **SETTINGS K2**>0). Diffusion and feedback increase with **K7** to produce a longer tail. Pairs well with **Alt K7**.
* **CCW (general spray):** Gaussian to uniform scatter.


#### GRAINS LEDs

Numbered **1** to **4**, left to right.

| LED | DESCRIPTION |
|---|---|
| **LED1** | Retention. 8 colours representing strata (as below); continuous blends between colours.|
| **LED2** | Pitch. 🟢 Unison=Green; ⚪ Octaves=White; 🟠 +5th=Orange; 🔵 −5th=Dark blue; Otherwise dims toward unison.|
| **LED3** | Speed and direction, plus density flashing (see above).|
| **LED4** | Capture. 🔵 Engaged=Blue, rising to cyan across each pass of the loop (white at the loop seam); 🟢 Scatter (off)=Green (i.e., **K7**=0.5 (Main Controls, no capture).|

**LED3**:

* 🔴 **0x**: Red.
* 🟢 **±1x**: Green.
* ⚪ **±0.5x and ±2x**: White.
* 🔵 🟠 **Otherwise**: Blue forwards, orange reverse.
* **K4** at centre: flashing (see Density above).

---

### MODE 2: TAPE (SW2=Z)

**TAPE** translates many of the concepts of **GRAINS** into an analogue domain. At the centre of **TAPE** is a model of the Eltro Rate Changer (c. 1960s), one of the first systems capable of independent pitch and rhythm modification. In place of a digital codec, **TAPE** emulates the qualities of various medium conditions in its retention strata, and looped captures exhibit disintegration over time.    

<p align="left">
<img src="https://github.com/user-attachments/assets/89b91d4d-5a92-48a9-b947-af8f8b8c842b" width="700">
</p>

*Figure 3:* Eltro Mark II Rate Changer (circa 1960) tape machine. See [Eltro description by Wendy Carlos for more information](https://www.wendycarlos.com/other/Eltro-1967/).

#### Main Controls (SW1=A/C)

| KNOB | SETTING | DESCRIPTION | RANGE |
|---|---|---|---|
| **K1** | MIX | Dry/wet. | CCW=dry input, CW=full effect.|
| **K2** | PITCH | Pitch. | Full CCW=−24 semitones (0v), unison (0.4, 2v), +12 semitones (0.6, 3v), +24 semitones (0.8, 4v). Refer to [K2 Zones](#k2-zones) below for regions above 4v.|
| **K3** | RETENTION | Decimation, metrical duration and cassette type. See [Retention and Strata](#retention-and-strata). | Discrete or continuous, per **SETTINGS K1**.|
| **K4** | ECHO | Tape echo linked to K5 drum size. | CCW=off, CW=full effect.|
| **K5** | DRUM SIZE | Eltro drum size (relative to BPM if synced). | CCW=1/64 note, CW=1 bar.|
| **K6** | SPEED | Speed and direction of playback. | Continuous; centre=0x, full CCW=−2x, full CW=+2x (detents at ±0.5x, ±1x and ±2x).|
| **K7** | K-FIELD DEPTH | Modulation depth. | CCW=off, CW=full effect.|
| **FSU+K6** | POSITION | Tape read position behind the transport. | CW=now, CCW=the oldest audio the stratum holds.|
| **FSU+K2** | NOISE | Tape hiss and modulation noise. | CCW=off, CW=full.|

#### Alt Controls (SW1=B)

| KNOB | SETTING | DESCRIPTION | RANGE |
|---|---|---|---|
| **K1** | MIX | Dry/wet. | CCW=dry input, CW=full effect.|
| **K2** | DRIVE | Input level into tape saturation, −12dB to +12dB, centre=unity. | CCW=lower (clean), CW=louder (saturated).|
| **K3** | RETENTION | Decimation, metrical duration and cassette type. See [Retention and Strata](#retention-and-strata). | Discrete or continuous, per **SETTINGS K1**.|
| **K4** | WEAR | Wow/flutter and magnetic distortion; disintegration enabled with **SETTINGS K6** = 0. | CCW=no wear; CW=broken medium.|
| **K5** | SPLICE ANGLE | Tape splice angle. | CCW=20ms; CW=500ms (1 beat at 120 BPM).|
| **K6** | SPEED | Speed and direction of playback. | Continuous; centre=0x, full CCW=−2x, full CW=+2x (detents at ±0.5x, ±1x and ±2x).|
| **K7** | K-FIELD RATE | Modulation rate. | CCW=slow, CW=fast.|


#### TAPE LEDs

Numbered **1** to **4**, left to right.

| LED | DESCRIPTION |
|---|---|
| **LED1** | Retention. 8 colours representing strata (as below); continuous blends between colours.|
| **LED2** | Pitch. 🟢 Unison=Green; ⚪ Octaves=White; 🟠 +5th=Orange; 🔵 −5th=Dark blue; Otherwise dims toward unison.|
| **LED3** | Speed and direction.| 
| **LED4** | Capture. 🔵 Blue when engaged, rising to cyan across each pass of the loop (white at the loop seam); 🟠 flashing orange while waiting for the next beat.|

---

## K2 ZONES

**K2** is 1v/oct. Above the pitch control (0-3v) it enters further zones, at the same voltages in both modes. Entering a zone restarts.

| K2 | GRAINS | TAPE |
|---|---|---|
| **0–3v** | PITCH | −24 to +12 semitones.|
| **3–4v** | SHEPARD | Shepard tones [-12,+24] semitones. See [SHEPARD](#shepard) below.|
| **4–5v** | SEQUENCE | See [SEQUENCE](#sequence) below.|

*NB*: Shepard only exists in **GRAINS**. **TAPE** provides pitch from 0-4v.

---

### SHEPARD

* 3 octave layers sound together, gliding endlessly without leaving the register.
* **K6** sets glide speed and direction; at 0x it holds.
* **Main K2** between 3–4v sets focus: CCW = low, CW = adds additional brighter layers.
* **Alt K2** pitch intervals are bypassed.
* **LED2** ramps 🔵 blue to 🔴 red across each octave.

---

### SEQUENCE

* 12 seeded patterns (n=[0,11]), addressed at (4+n/12)v.
* Seed fixes notes and durations. Loop lengths not all set to bar lengths.
* Seeds: **1–3** return to same note, **4–6** end on fifths, **7–9** three-note cells, and **10–12** fractured.
* Patterns vary on repetition and revert; leaving and re-entering restores original.
* Ornaments (e.g., slides, bends, reversed steps).
* Clock signal at **FSU CV INPUT** syncs sequence; unclocked one step unit = 250 ms.
* **LED2** indicates sequence zone as ⚪ grey; notes indicated with dark led.

---

## RETENTION AND STRATA

| CONTROL | SETTING | DESCRIPTION | RANGE |
|---|---|---|---|
| **K3** | RETENTION | Selects stratum with increasing decimation and context. | Continuous or discrete, per **SETTINGS K1**. Discrete = 8 strata from full CW (48 kHz, 1 bar) to full CCW (3 kHz, 12 bars).|
| **FSU CV INPUT** | SYNC | Clock source for capture and grain triggers (**SW1=A/B**). | Unsynced defaults to 120 BPM; held at **SW1=C**.|

| | RATE | CONTEXT | LED1 |
|---|---|---|---|
| **Full CW** | 48 kHz | 1 bar | <img src="https://placehold.co/12x12/FF0000/FF0000.png"> red |
| | 24 kHz | 2 bars | <img src="https://placehold.co/12x12/00D9FF/00D9FF.png"> cyan |
| | 16 kHz | 3 bars | <img src="https://placehold.co/12x12/FF5900/FF5900.png"> orange |
| | 12 kHz | 4 bars | <img src="https://placehold.co/12x12/2633FF/2633FF.png"> blue |
| | 8 kHz | 6 bars | <img src="https://placehold.co/12x12/FFCC00/FFCC00.png"> yellow |
| | 6 kHz | 8 bars | <img src="https://placehold.co/12x12/FF00B3/FF00B3.png"> magenta |
| | 4 kHz | 10 bars | <img src="https://placehold.co/12x12/1AFF1A/1AFF1A.png"> green |
| **Full CCW** | 3 kHz | 12 bars | <img src="https://placehold.co/12x12/8000FF/8000FF.png"> violet |

Coarser strata reach further back in time, so at a given speed the same phrase gives additional context.

---

## SETTINGS

Parameters affecting module behaviour. Enter with **FSU-hold (10 sec)**, or **FSU** held at boot.

*NB*: Avoid CV input modulation while entering, using or exiting.

### SETTINGS LEDs

#### FIRMWARE VERSION ####

On entry to **SETTINGS**, LEDs indicates the firmware version.

| VERSION | LED DISPLAY | MANUAL |
|---|---|---|
| v1.2.1 (current) | 🔴🔴🔴🔴 | [v1.2.1 Manual][manual-v1.2.1] |

[manual-v1.2.1]: https://jhockman.github.io/the-archivist/firmware/

Adjusting any knob overtakes the firmware indicator, and LEDs indicate the following:

| LED | DESCRIPTION |
|---|---|
| **LED1** | Brightness ramps during the FSU commit hold (3 sec).|
| **LED2** | Default value of the chosen parameter.|
| **LED3** | Stored user value of the chosen parameter.|
| **LED4** | Live knob position. Flashes when the knob value matches the stored user value.|

| KNOB | SETTING | DESCRIPTION | DEFAULT | RANGE |
|---|---|---|---|---|
| **K1** | GLOBAL: RETENTION MODE | Global **K3** Retention control in both modes. | Continuous | 0 = Continuous (smooth transition between strata); 1 = Discrete.|
| **K2** | GLOBAL: STEREO SPREAD | Global: Grains sound across the stereo field; Tape pitch modulation (**Main/Alt K7**) expands to stereo. | 0.5 (mid-spread) | 0. = mono; 1. = hard L/R.|
| **K3** | GLOBAL: SPEED/POSITION | Global **K6** Speed and Position control in both modes. | Speed | 0 = Speed (**K6** = Speed; **FSU+K6** = Position); 1 = Position (**K6** = Position; **FSU+K6** = Speed).|
| **K4** | GLOBAL: PITCH | Pitch control. | Octaves/fifths | 0. = octaves/fifths; 0.5 = semitones; 1. = continuous.|
| **K5** | GRAINS: SYNC | Trigger grains at FSU CV input (e.g., clock, trigger). | Off | 0 = free-running; 1 = trigger at metrical divisions in **K4** sparse region.|
| **K6** | TAPE: DISINTEGRATION | Medium wear over time. | On | 0 = On; 1 = Off.|
| **K7** | TAPE: RHYTHM | Rhythm derived from drum size at highest stratum is inherited by others. | Fixed | 0 = Fixed; 1 = Scaled (rhythm is stretched to duration of lower strata).|

**K1**, **K3**, **K4**, **K5**, **K6**, and **K7** are discrete options. **K2** is continuous. 

Exit **SETTINGS** with **FSU-hold (3 sec)**. Settings persist across reboot and reflash. On exit, **SW1** position determines save.

| SW1 POSITION | SETTING | DESCRIPTION|
|---|---|---|
| **SW1=A** | NEW USER | Save edits; new user settings are saved and used on restart.|
| **SW1=B** | OLD USER | Cancel; discard changes and reuse saved user settings on restart.|
| **SW1=C** | DEFAULT | Reset to defaults; discard changes and use module defaults on restart.|

---

## EXAMPLES

### GRAINS

#### RECONSTRUCTION

* Set **Main K2** = unison (**LED2**=green, 0.4), **Alt K2** = centre, **K6** = 1x (0.8), **K7** = centre (**LED4**=green), **Alt K6** = 0. (no reverse). **LED2** is green at unison.

#### PITCH SHIFTING

* Follow above instructions for reconstruction, and modify **K2** to desired pitch. Slight adjustments to other parameters may yield improved results.

#### TIME SCALING

* Similarly, follow above instructions for reconstruction, and modify **K6** to desired speed. Adjustments to other parameters (notably **K5** and **K7**) will result in improved coverage at **K6** nearer to 0x.
* *NB: Due to the laws of reality, if you play at **K6**<1x (live) the output reflects material at an increasingly greater delay from the input. Playing back >1x reuses audio in the buffer. Don't be angry about this, we can't control time yet.*

### TAPE

#### DISINTEGRATION

* With default setting for disintegration (**SETTINGS K6**=0) and **Alt K4** > 0, captured audio is continually degraded through emulated medium destruction (e.g., wow/flutter, magnetic distortion). Higher **Alt K4** settings result in worse starting degradation and faster disintegration rates (from 5–20 minutes). 

---

<!--## DISCLAIMER

Inspiration was drawn from the instruments (specs, user and service manuals) listed above; however, a sufficient use of artistic license has been applied throughout an iterative development process, resulting in the amalgam of is this firmware.

This is an ongoing project, please look out for updates. Provided "as is", without warranty of any kind.

*Use at your own risk, but have fun.* -->

## LICENCE

© 2026 Detuned Transmissions. All rights reserved.

The firmware binary is free to download and use on Noise Engineering Versio hardware. Resale, commercial distribution, and inclusion in any product or paid bundle are not permitted without written permission.

Full terms in [LICENSE](LICENSE).

Built with libDaisy (MIT) by Electrosmith Corp.
