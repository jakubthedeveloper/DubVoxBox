# Analog path

The analog section as it is in the box now: what is built, with which parts, how it is wired, and what was calculated or measured. [SPEC.md](../../SPEC.md) section 5 describes the target; this document follows the hardware as it changes. Facts about the board and the codec come from the datasheets listed in [docs/platform](../platform/README.md), cited as `<document> p<page>`.

Every number is marked as **calculated** or **measured**. A calculated number has not been checked on the hardware yet.

## Status

| Block | State | Section |
|---|---|---|
| Old pad input circuit (RudeBox), with its Schottky clamps | Removed | - |
| Input: microphone through a reversed DI box | In use; the DI now feeds the gain stage | [Test input](#test-input-direct-through-a-reversed-di) |
| Gain stage with a GAIN knob, dry path, DRY switch, summing, VOLUME, output buffer (SPEC section 5) | Assembled; dry path, GAIN and VOLUME checked by ear and by hand (2026-12-16); numbers not measured yet | [Analog board](#analog-board-one-tl074) |
| CLIP LED | Wired to GPIO22 and driven by the firmware (D10); checked by eye and ear 2026-12-20 | [CLIP LED](#clip-led-decided-2026-12-17) |
| Wet path through the codec | Measured 2026-12-18: about 35 dB below the dry path at 1 kHz. 2026-12-21: three capacitors left of MIC2 removed, 20 kΩ at SUM; **fixed**: the third of them was the load; wet is −8.0 dB against dry, flat within 0.5 dB from 63 Hz to 16 kHz. 2026-12-25: dry turned down with 43 kΩ at SUM, wet about −2.2 dB against dry (calculated); the balance is good by ear | [Dry level](#change-dry-turned-down-at-sum-2026-12-25) |
| Hum at the output | 2026-12-20: carried by the codec output itself, from the ESP32's pulsing supply current; a firmware trial with a steady CPU load removed it by ear; in the firmware since 2026-12-20 (689 Hz 40 dB lower, 100 Hz 11 dB lower) | [Hum](#hum-2026-12-20) |
| Pedal input on ADS7830 CH7 | Wired; 2026-12-22 the pedal reads 75 (heel) to 196 (toe), the empty jack 255 | [Pedal input](#pedal-input-decided-2026-12-22) |

## Test input: direct through a reversed DI

**History:** this was the interim input for testing the wet path before the gain stage from SPEC section 5 existed. The gain stage is built now ([Analog board](#analog-board-one-tl074)) and sits between the DI and the codec; the dry path is in the box. The levels, loading and protection notes below still apply to the codec input.

As it was: A mixer aux send, set to about microphone level, feeds an external passive DI box used in reverse, and the DI's jack output goes straight to the Audio Kit LINE IN, with no parts in between. The box returns only the wet signal; dry and wet sit on separate mixer channels, so there is no dry path in the box yet.

The reversed DI is the same one the SM58 will use (SPEC sections 3 and 4), so nothing has to be removed later: the gain stage goes in between when it is built.

### Circuit

```text
mixer aux send ──► passive DI, reversed ──► box input jack       ESP32 Audio Kit V2.2
                   (XLR side in,                                 LINE IN, right channel
                    jack side out)          TIP ───────────────► INR ──||── C13 ──► LINEINR (codec RIN2)
                                            SLEEVE ────────────► AGND
```

No parts in the box. No diodes: clamps to ground distort a line-level signal (SPEC section 5).

### Where to connect

On the Audio Kit V2.2 the LINE IN jack J1 reaches the module pins LINEINL and LINEINR through series capacitors C12 and C13 (esp32-audio-kit-v2.2-schematic p2; the values are not shown there).

- **Through C13: connect to J1 or to INR on the jack side of C13, never straight to the module's LINEINR pin.** The DI winding is a DC path to ground; without the capacitor it pulls the codec's input bias to ground.
- **Right channel**: the RudeBox firmware selects RINPUT2, the right LINE IN channel, and powers the left input down (RudeBox `src/es8388.cpp`, tested on the hardware). The DubVoxBox firmware follows it unless a stage decides otherwise.
- **The onboard microphone MIC2 is wired to the same codec pins as LINE IN** (LINEINR with MIC2N on RIN2, LINEINL with MIC2P on LIN2; RudeBox README, tested on the hardware). It has to be removed (SPEC section 3), or it picks up sound and handling noise alongside the send.

### Levels (calculated)

The codec reaches full scale at AVDD/3.3 Vrms, 1 Vrms at AVDD = 3.3 V (+2.2 dBu), and its input impedance is 20 kΩ typical (es8388-datasheet p31). Values below are for the codec PGA at 0 dB.

The model and turns ratio of the DI are not recorded yet. The table assumes a typical passive DI, 1:10 to 1:12 in reverse, so about **+20 dB** without load. The 20 kΩ load of the codec lowers that by an amount that depends on the DI (see [Loading](#loading)), so the real levels are lower.

| Send level | After the DI (+20 dB) | Codec level |
|---|---|---|
| −50 dBu (microphone level) | −30 dBu | −32.2 dBFS |
| −40 dBu | −20 dBu | −22.2 dBFS |
| −30 dBu | −10 dBu | −12.2 dBFS |
| −20.5 dBu | −0.5 dBu | −2.7 dBFS, above the CLIP LED threshold of −3 dBFS |
| −17.8 dBu | +2.2 dBu | 0 dBFS, full scale |
| −15 dBu | +5.0 dBu | absolute maximum at the pin, see [Protection](#protection) |

For the target use: an SM58 gives about 1.85 mV/Pa (−54.5 dBV/Pa, Shure's figure, not in docs/platform). Close singing or melodica at 120 dB SPL (20 Pa) gives about −26 dBu, −6 dBu after the DI, about −9 dBFS. Very loud singing at the grille, 130 dB SPL, would pass full scale. In the box the gain stage with its GAIN knob sets this level.

### Loading

The codec input is about 20 kΩ; the gain stage in SPEC section 5 is meant to have 470 kΩ or more. A reversed 1:12 DI loaded with 20 kΩ shows its source a load of about 20 kΩ / 144 ≈ 140 Ω (calculated). The level will be lower and the tone may differ from the final box, so this setup is good for testing the effects, not for judging the sound of the input.

### Protection

The codec input may not go below DGND − 0.3 V or above DVDD + 0.3 V (es8388-datasheet p30, absolute maximum ratings).

- Assuming the input sits at mid-supply, 1.65 V, and the codec DVDD is 3.3 V, the pin may swing ±1.95 V before the limit: 1.38 Vrms for a sine, +5.0 dBu at the pin (calculated). Neither the bias nor the codec supply on the module is shown in the sources; both are on the list to measure.
- With +20 dB from the DI that is about **−15 dBu at the send** (calculated, without load), far below a mixer's nominal +4 dBu. An aux send turned up to line level would drive the codec past its absolute maximum.
- Nothing in the box limits the current then, only the DI itself: its output impedance (the mixer's output impedance times the ratio squared, plus the winding resistance) and its core saturating at high level. Neither is known for this DI. The datasheet gives no limit for the clamp current.
- **So the protection is the mixer setting:** aux send and aux master low before connecting, brought up while watching the level.
- For a line-level source without the DI, use an attenuator instead: 47 kΩ in series and 10 kΩ to ground in front of INR give about −18 dB, 0 dBFS at about +20 dBu, and keep the current below 0.5 mA even at +26 dBu (calculated).

### Test setup with a mixer

- **No loop through the mixer.** On the channel that brings the wet signal back, turn the send to the aux that feeds the box all the way down. Otherwise send → box → wet channel → send forms a loop, and with delay feedback it can build up to a loud level.
- **Cables.** Aux send to the DI's XLR with a TRS to XLR (male) cable; DI jack output to the box with a mono (TS) cable.
- **Hum.** If there is hum, try the DI's ground lift.

### To measure

When the input is connected, record the results here with the date, replacing the calculated values:

- [ ] Model and turns ratio of the DI.
- [ ] DC voltage at the codec side of C13 against AGND, with the firmware running: the input bias.
- [ ] Codec supply voltage on the module, if a test point can be reached.
- [ ] Gain at 1 kHz from the DI's XLR input to the codec side of C13, with the box connected.
- [ ] Send level at which the input reads −3 dBFS and 0 dBFS in the firmware.
- [ ] Noise and hum at the output with the send muted, with the DI ground lift on and off.
- [ ] Value of C13 and the low cut it gives with 20 kΩ.

## Analog board: one TL074

The whole analog path of SPEC section 5 on one board with one quad op amp. Designed 2026-12-14, assembled 2026-12-16. All values and levels here are **calculated** unless marked **measured**; the first checks on the hardware are in [Checked on the hardware](#checked-on-the-hardware-2026-12-16).

### Which TL074

| Part | Package | Input range at 9 V | Note |
|---|---|---|---|
| TL074CN (and other non-H) | DIP-14 | from 4 V above the negative rail | Fits perfboard. The reason VREF sits above mid-supply. |
| TL074H | SOIC-14 and smaller, no DIP listed | from 1.5 V above the negative rail | More headroom; needs a SOIC to DIP adapter. |

Figures from the TI TL07xx datasheet, SLOS080W p11 and p13 (not in docs/platform). The pinout is the same for DIP-14 and SOIC-14. The values below work with both.

### Circuit

![Schematic of the analog board](analog-board.svg)

The same circuit drawn around U1 as a DIP-14 package, top view, with every part wired to the pin it connects to, for building on perfboard: [analog-board-dip14.svg](analog-board-dip14.svg). Pinout from the TI TL07xx datasheet, the same for DIP-14 and SOIC-14.

The same circuit as text:

```text
POWER
  +9 V ──► 1N5817 ──► 22R ──┬──► V+ (pin 4)        V− (pin 11) ──► GND
                            ├── 220u ── GND
                            └── 100n ── GND (close to the chip)

VREF (U1D), about 4.8 V
  V+ ── 10k ──┬── pin 12                           pin 14 ── pin 13 ──► VREF
              ├── 10k ── 3k3 ── GND
              └── 47u ── GND

GAIN (U1A, non-inverting)
  input jack ── 1k ──┬── 100n film ──┬── pin 3
                     │               └── 470k ── VREF
                     └── 100p ── GND
  pin 1 ──┬── 10k ∥ 220p ── pin 2
          └──► PRE (to the dry path and the codec)
  pin 2 ── 3k3 ── 100k GAIN pot (variable resistor) ── +47u− ── GND

CODEC SEND
  PRE ── +1u− ── 12k ──┬──► LINE IN, right channel (INR, jack side of C13)
                       └── 15k ── AGND

SUM (U1B, inverting)
  PRE ── 43k ── DRY switch ──────────┬── pin 6
  codec output ── −1u+ ── 20k ───────┘
  pin 7 ── 27k ∥ 220p ── pin 6                     pin 5 ── VREF

VOLUME AND OUTPUT (U1C, inverting)
  pin 7 ── +10u− ── VOLUME pot top;  pot bottom ── GND
  pot wiper ── −1u+ ── 100k ── pin 9
  pin 8 ── 100k ∥ 22p ── pin 9                     pin 10 ── VREF
  pin 8 ── +10u− ── 100R ──┬──► output jack (to the output DI)
                           └── 100k ── GND
```

`+` and `−` mark the polarity of electrolytic capacitors, written on the side they face. The 1 µF capacitors may be film instead.

Both SUM and the output stage invert, so the dry path keeps its polarity. Both also hold their inputs still at VREF, so only U1A is limited by the input range of the TL074.

### Levels

| Point | Value |
|---|---|
| Input impedance | 470 kΩ |
| Gain | about +0.8 to +12 dB, **calculated** (GAIN pot 100 kΩ, 1 + 10 k / (3.3 k + pot)); the maximum is at the pot turned to 0 Ω |
| SUM | −4.0 dB for dry (27 k / 43 k), +2.6 dB for wet (27 k / 20 k), **calculated**, since 2026-12-30. The feedback resistor was planned as 22 k (−5.8 and +0.8 dB), and was 130 k by mistake until 2026-12-30 |
| Output stage | unity |
| VREF with V+ about 8.5 V | about 4.8 V |
| Op amp output before clipping (non-H, assumed 1.5 V from each rail) | about 2.1 V peak, +6 dBu |
| Highest input peak inside the non-H input range | about 0.8 V, −2 dBu |
| Codec send | −7.5 dB (with the 20 kΩ codec input) |
| CLIP LED (−3 dBFS) | at about 2.4 V peak at PRE, at or just above the onset of clipping |

The codec may swing about ±1.95 V (see [Protection](#protection)). The send divider keeps it below that with resistors alone, also for a TL074H swinging close to the rails, so no clamp diodes are needed. It holds only if the divider is in place and the bias assumption is right: measure the bias before connecting.

The expected level from the SM58 through the reversed DI is about −6 dBu for close singing (see [Levels](#levels-calculated)), 4 dB below the non-H input limit. Very loud singing would pass it.

### Change: GAIN knob instead of BOOST (2026-12-16)

Decision made while assembling the board. The BOOST switch, its 20 kΩ trimmer, the 680 Ω resistor and the 1 MΩ capacitor-charging resistor are gone. The 50 kΩ base-gain trimmer became a 100 kΩ potentiometer on the panel, below VOLUME (the former spare position). The gain range is about the same at the top (+12 dB) and goes slightly lower at the bottom (+0.8 dB instead of +1.5 dB). The 1 MΩ resistor is not needed: the 47 µF capacitor now always has a DC path to ground through the pot.

Not decided or not recorded yet: the pot taper (the gain changes fastest at the low-resistance end, so a reverse-log taper may feel more even than a linear one), and whether the wiper is tied to one end of the pot so a dirty wiper cannot open the circuit. Marked as untested until measured.

### Change: dry turned down at SUM (2026-12-25)

The wet signal was too quiet: with LEVEL at its maximum the dry voice was still much louder. Jakub replaced the 22 kΩ between PRE and the DRY switch with **43 kΩ**. By ear the balance of dry and wet is now good.

| | Before (22 kΩ) | Now (43 kΩ) |
|---|---|---|
| Gain of SUM for dry, **calculated** | 0 dB | −5.8 dB |
| Wet against dry, the analog path and the codec | −8.0 dB, **measured** 2026-12-21 | −2.2 dB, **calculated** from it |
| Highest peak SUM may be asked for, loud dry and wet together, **calculated** | 3.5 V | 2.5 V |

- The effects take about 2 dB more at SEND and LEVEL at their maximum (simulated with a voice, FEEDBACK at 0.5), so the repeats are then about 4 dB below the voice.
- Dry was turned down instead of wet up because SUM clips at about 2.1 V peak (calculated). A sum of the loudest dry and wet can still clip there, but by less than before.
- The cost: the voice leaves the box 5.8 dB quieter. With VOLUME or the mixer turned up to make up for it, the noise and hum of the codec output are 5.8 dB louder against the voice than before (calculated). Not judged yet.
- The codec PGA stays at 0 dB. The proposed +3 dB is not needed, and it would leave only about 1 dB between the clipping of the gain stage and the clipping of the codec input (calculated).

The gains and voltages in this section assume 22 kΩ as the feedback resistor of SUM. It was 130 kΩ by mistake until 2026-12-30, and is 27 kΩ since: dry −4.0 dB, wet +2.6 dB, highest peak asked for about 3.1 V (all **calculated**). The balance of dry and wet does not depend on it.

- [x] Repeat the codec check: wet about −2.2 dB against dry expected, flat with frequency. **Measured** 2026-12-30: −0.8 dB, flat, see the codec check of the new board below.

### Checked on the hardware (2026-12-16)

Qualitative checks on the assembled board, with no instruments, so none of the calculated numbers above is replaced yet:

- The dry path works.
- GAIN and VOLUME work, each over its whole range.
- **GAIN pot: 100 kΩ stays.** Its range of adjustment is good in use, so the value chosen in the previous section is confirmed.
- No interference from the ESP32 in the audio path was noticed.
- All panel potentiometers and switches are wired. The SONG/CHAOS switch is on ADS7830 CH6, to GND with a 16 kΩ pull-up to 3.3 V on the input (pedal: CH7). The pedal is an M-Audio EX-P expression pedal. Measured on 2026-12-20: with its sensitivity knob at minimum the resistance across the pedal's travel is 1 kΩ to 12 kΩ. Its M-Audio/Other switch chooses the contacts of the TRS plug: M-Audio works between sleeve and tip, Other between sleeve and ring. Heel down gives 1 kΩ, toe down 12 kΩ, so with a pull-up to 3.3 V the reading rises toward the toe. With the sensitivity knob at maximum it is 51.5 kΩ to 64.5 kΩ: the knob adds about 50 kΩ in series and barely changes the span. The box is meant for the knob at minimum, where the ratio between the ends is largest (12:1 against 1.25:1). The pedal and the CLIP LED were wired later (see below).

### CLIP LED (decided 2026-12-17)

The LED is driven by a GPIO of the ESP32, not by an analog comparator. The firmware watches the codec input (`ClipMeter`, FX_CORE_PLAN T17), holds an indicator for 150 ms after the last sample above -3 dBFS, counted in audio frames, and the control core lights the LED while the audio core reports the indicator through `PanelInbox` (SPEC section 7). Nothing is added to the analog board.

Why not an analog threshold:

- The digital threshold is exact: it is measured on what the codec sees, after the GAIN stage and the send divider, and it is a constant in the firmware configuration, with no trimmer.
- The analog threshold would sit at about 2.4 V peak at PRE (see [Levels](#levels)), at or just above the onset of clipping of the TL074, so the margin is small and the trimmer would need setting by measurement.
- The 150 ms hold is code, not an RC network.

Clipping in the TL074 before the codec is still shown: the clipped peak reaches the codec above -3 dBFS (calculated, not measured).

Wired (Jakub, 2026-12-20):

- A red LED, GPIO22 → series resistor → anode, cathode → GND: lit when the pin is high. It is the LED already in the box from RudeBox.
- The series resistor is 680 Ω, the same resistor as in RudeBox (RudeBox README). That gives a few mA, far below the pin's limits (calculated).
- The board's own LED4 is on the same pin, from 3.3 V through R14, so it lights when the pin is low. From reset until the firmware drives the pin, both glow dimly in series (docs/platform/FACTS.md).
- The firmware (D10) writes the pin only when the state changes, at most about 6 times a second. Jakub heard no click at the output when it switches.

Still open: the GPIO22 check against the −3 dBFS threshold in the checklist below.

### Pedal input (decided 2026-12-22)

The M-Audio EX-P goes into a TS jack with two switching contacts: one closed to the tip and one closed to the sleeve while nothing is plugged in, both open with a plug in. The pedal is a variable resistor between tip and sleeve (its switch on **M-Audio**: "Other" uses the ring, which a TS jack does not have). A pull-up to 3.3 V turns it into a voltage on CH7, through the same kind of RC filter as the knobs.

```
3.3 V ──[ Rp 3.9 kΩ ]──┬──[ 620 Ω ]──┬── ADS7830 CH7
                       │             │
                  jack tip         100 nF
                                     │
jack sleeve ── GND                  GND

contact closed to the tip:    not connected
contact closed to the sleeve: not connected (optional plug detection, see below)
```

- The ADS7830 runs with its internal reference off (`lib/fx_device/src/device/ads7830.cpp`), so full scale is the 3.3 V that also feeds the pull-up: the reading is ratiometric.
- Voltage on CH7: 3.3 V · R_pedal / (R_pedal + 3.9 kΩ).
- 3.9 kΩ is close to the value that gives the widest span for 1 kΩ to 12 kΩ (√(1 kΩ · 12 kΩ) ≈ 3.5 kΩ).
- 620 Ω and 100 nF filter the input like the knobs and limit the current into the ADS7830 from the tip, which comes from outside the box. With the source resistance of the divider (0.8 kΩ to 3.0 kΩ) the time constant is 0.14 ms to 0.36 ms, far below the 10 ms control scan.
- Current through the pull-up: at most 0.85 mA, with the tip shorted to the sleeve.

Readings, with the pedal's sensitivity knob at minimum (calculated, not measured):

| State | Pedal | CH7 | ADS7830 code |
|---|---|---|---|
| Heel down | 1 kΩ | 0.67 V | about 52 |
| Toe down | 12 kΩ | 2.49 V | about 192 |
| Nothing plugged in | open | 3.3 V | 255 |

- **No plug detection is needed.** The firmware maps heel to toe onto 0..1 and clamps; an empty jack reads above the toe, so it gives 1.0, as SPEC section 7 asks ("pedal = 1.0 when unplugged").
- If the firmware ever needs to know whether a pedal is in, a threshold between the toe and full scale (about 225) tells them apart without a GPIO.
- With the sensitivity knob at maximum (51.5 kΩ to 64.5 kΩ) the pedal would read about 237 to 240, almost an empty jack, with a span of three codes. The knob stays at minimum.
- Optional, not planned: the contact closed to the sleeve, wired to a GPIO with a pull-up, reads low with nothing plugged in (it touches the grounded sleeve) and high with a plug in. The contact closed to the tip cannot detect a plug here: the tip sits at 3.3 V through Rp when the jack is empty.

Measured 2026-12-22 (Jakub, wired, console monitor, sensitivity knob at minimum): CH7 moves over **75 to 196** across the pedal's travel, heel to toe.

- Against the calculation (52 to 192) the heel end is 23 codes higher. Back-calculated with the 3.9 kΩ pull-up, the pedal in this jack is about 1.6 kΩ at the heel and 13 kΩ at the toe, against 1 kΩ and 12 kΩ measured on the free plug. Not checked with an ohmmeter; the difference may come from the TS jack (the ring), the wiring or the resistor tolerances.
- The span is 121 codes, enough for 8 bits.
- The toe (196) still sits well below full scale, so an empty jack is told apart from the toe.
- With nothing plugged in CH7 reads **255**, as calculated, so an empty jack gives 1.0 with no detection.

In the firmware:

- The pedal (T18, built 2026-12-22: ends at codes 78 and 192, `PEDAL_HEEL_CODE` and `PEDAL_TOE_CODE`): checked on the device over the console the same day: empty jack CH7 255, `pedal` 1.00; heel 75, 0.00; toe 195 to 197, 1.00. By ear the pedal works very well (Jakub, 2026-12-22).

### Codec path check (2026-12-18)

**Measured** with the codec check firmware and script ([tools/codec_check.py](../../tools/codec_check.py), `pio run -e codec_check -t upload`). The firmware passes LINE IN right to the codec output with a fixed 250 ms delay, so in a recording of the box output the wet copy stands apart from the dry path and is measured against it; the mixer's gain and response cancel out. Setup: Allen & Heath ZEDi-10, USB outputs 1-2 into mixer channel 3, its aux send to the box input; box output on mixer channel 1, recorded over USB. The mixer levels were set roughly, so absolute levels below say little.

| Quantity | Result |
|---|---|
| Codec input, test sine | −41.2 dBFS RMS, no clipped samples, no I2S errors |
| Codec input, no signal | −74 dBFS RMS (analog noise ahead of the codec, mixer send included) |
| Latency of the wet path beyond the 250 ms delay | 46.9 ms, almost all of it the I2S DMA buffers of the check firmware (8 × 256 frames = 46.4 ms) |
| Wet relative to dry, by frequency | −25.4 dB at 31 Hz, −26.8 at 125 Hz, −31.7 at 500 Hz, **−35.2 at 1 kHz**, −37.2 at 2 kHz, −38 dB from 4 to 16 kHz |
| Wet path, 2nd and 3rd harmonic | about −42 dB re fundamental (approximate; the wet level is low) |
| Box output noise, wet on and off | the same within 1.2 dB: the wet path adds nothing measurable at this wet level |

Expected, calculated: about −7.5 dB at all frequencies (the send divider, with the codec's DAC full scale about equal to its ADC full scale). So about 28 dB at 1 kHz is missing, more at high frequencies than at low ones: the wet signal looks as if it reaches SUM through a low-pass network or a weak coupling, not from a line output.

What was thought ruled out: with both DACs and all four outputs (LOUT1, ROUT1, LOUT2, ROUT2) powered, the result did not change. **That test did not rule out the channel (found 2026-12-20):** both the codec check firmware and the box firmware send nothing to the right output mixer (register 0x2A = 0x00), so powering the right side put no signal on it. If the wire is on the right channel of J2, it carries only crosstalk from the left: weak, uneven with frequency, as measured. **Ruled out by Jakub on 2026-12-20:** with the firmware driving both channels of J2 (a trial branch, since deleted), the wet level did not change. So the wire carries a driven channel, and the missing level is not crosstalk. VOLUME at maximum raised the output and the noise together and left the ratio unchanged, as expected for a control after SUM. The on-board power amplifier stayed off throughout.

**Found 2026-12-18** (the 3.6 kΩ was replaced by 20 kΩ on 2026-12-21, see below)**:** the wet signal was lost at the 22 kΩ between the codec output (after the 1 µF) and the SUM input, pin 6: shorting it restored the wet signal, and replacing it with 3.6 kΩ gave a good wet level (level judged by ear, not measured yet). A 22 kΩ into a virtual ground should pass the signal at unity gain, so the resistor was not faulty. Replacing it with 3.6 kΩ raises the wet gain of SUM to 22 k / 3.6 k = about 6×, +15.7 dB (calculated). The more likely cause is that the codec output is much quieter than the calculation assumed (output volume registers of the codec, or the headphone output path through J2 / R21), and the smaller resistor only makes up for it. Not verified. To check: the AC level at the codec output side of the 1 µF with the codec check firmware playing, and the codec output volume setting. Then decide whether to fix the level in the codec setup (and go back to 22 kΩ for unity) or keep 3.6 kΩ. 3.6 kΩ also raises the noise and the codec's own errors by the same 15.7 dB.

To check next, as planned at the time (answered below: the wire is on earphone jack J2), on the hardware: which pad or jack the wire to the analog board's wet input is soldered to (earphone jack J2, or the output of the on-board power amplifier, which this firmware keeps off), and the 1 µF and 22 kΩ at the SUM input.

**Where the level is lost (reasoning, 2026-12-20, untested).** A wrong resistor at SUM (for example 2.2 MΩ read as 22 kΩ) or a bad joint would lose the same amount at every frequency; the measured loss grows with frequency, from about 250 Hz up, and flattens from a few kHz. The known coupling capacitors (C13, the 1 µF ones) and the ADC high-pass cut low frequencies instead. A shunt capacitance to ground behind a source resistance gives this shape. Candidates:

- The codec input. The send divider has a source impedance of about 6.7 kΩ (12 k ∥ 15 k). The capsule of the onboard microphone MIC2 has been off the board since the start of the project (Jakub, 2026-12-20), but its network is not: the schematic shows, on the module pin MIC2N, which shares the codec input RIN2 with LINEINR (see [Where to connect](#where-to-connect)), C23 straight to MGND, and C20 into M2N, which goes to MGND through C32 and through R44 and R45 (esp32-audio-kit-v2.2-schematic p2, MIC section; values not shown). So the send sees capacitors to ground on the codec pin, one of them in series with resistors: a load of the kind that loses more at high frequencies and flattens where the resistors take over. The same on MIC2P (C19, C24) concerns only LIN2, which the firmware powers down. Not measured; the part values are not known.
- The headphone side of the board: R21, R20 and any capacitors on the J2 lines.

**Found 2026-12-20 (Jakub, with an audio probe, by ear):** the signal drops a lot across the 12 kΩ of the codec send, from PRE (after the 1 µF) to LINE IN. So the loss is at the codec input, not on the J2 side: the node at INR is loaded by much less than the 15 kΩ ∥ 20 kΩ the calculation assumes. Not measured yet: how much, against frequency, and the probe's own input impedance, which also loads the node.

The plan to find the load, kept as a record; the fault was fixed on 2026-12-21 (below), so the unchecked items are not needed any more:

- [x] Power off, ohmmeter from INR to AGND: **14.69 kΩ, measured 2026-12-20**, the 15 kΩ within tolerance. No resistive load at INR and no wrong value in the divider at DC. What loads the node does so only for AC: behind C13, which the ohmmeter does not see through (the codec pin and the MIC2 network's capacitors), or the codec's input impedance being much lower than the 20 kΩ assumed.
- [x] ESP32 held in reset while listening at INR with the probe: **the level at INR does not change** (Jakub, 2026-12-20). The firmware's codec settings do not cause the load (they also set no attenuation: PGA 0 dB, ADC volume 0 dB, ALC off, `codec_settings.cpp`); it is passive, behind C13.
- [ ] Power off, continuity from the module side of C13 to module pin 14 (MIC2N): a beep confirms that LINEINR and MIC2N are one node, so the MIC2 network hangs on the input. Then, from pin 14, find the capacitor pads that beep with it (C20 or C23); the one whose other pad beeps with ground is C23.
- [ ] Disconnect the wire at INR and probe its open end, the 12 kΩ and 15 kΩ alone: about −5 dB from PRE expected. If the large drop stays, the divider itself is wrong; if it goes, the load is on the Audio Kit side (C13, the codec pin and the MIC2 network).
- [ ] With the wire connected, the drop at a low tone (100 Hz) against a high one (4 kHz): a much larger drop at the high tone points to capacitors to ground behind C13, such as C23 or C20.

Measurements that would split the path (not needed after the fix), with the codec check firmware playing a 1 kHz sine and a meter on its AC millivolt range:

- [ ] AC at PRE and at INR (jack side of C13). Expected −7.5 dB between them; much more points to the codec input.
- [ ] AC at INR against the `in_rms` reported by `tools/codec_check.py`: about 20·log(V_INR / 1 V) dBFS expected at the codec's full scale of about 1 Vrms.
- [ ] AC at J2 with the wire to the analog board disconnected. The check firmware passes input to output at 0 dB, so about the level at INR is expected.
- [x] Whether MIC2 is still on the board: the capsule is off since the start of the project (2026-12-20); C20, C23 and the resistors around M2N were still fitted then; three capacitors of the group left of MIC2 were removed on 2026-12-21.
- [x] Done 2026-12-21, see the table of removed capacitors below. The plan was: if the loss is at the codec input: remove C23 (SMD: the whole part, not one leg lifted; Jakub cannot lift legs easily, 2026-12-20), then C20 if needed, and repeat the codec check. Without touching the Audio Kit, a lower-impedance send divider (for example 1.2 kΩ and 1.5 kΩ instead of 12 kΩ and 15 kΩ, the same ratio) would drive the load harder; how much it helps depends on the unknown part values, and it loads PRE more. The wet level should rise toward −7.5 dB against dry, flat with frequency, and the 22 kΩ at SUM could go back.

**Removed from the Audio Kit on 2026-12-21 (Jakub), three capacitors in all**, all in the middle column of the group left of MIC2 (designators not confirmed):

| Order | Position in the column | Effect on the tilt |
|---|---|---|
| 1 | Lowest | None |
| 2 | Second from the bottom | None |
| 3 | Top | Tilt gone; most likely C20 |

**Changed 2026-12-21 (Jakub):** one capacitor of the MIC2 network removed from the Audio Kit, and the wet resistor at SUM changed again, from 3.6 kΩ to 20 kΩ (originally 22 kΩ). This lowers the gain of SUM for the wet signal, and for the codec's own noise and hum, by 14.9 dB (calculated). By ear, the signal-to-noise ratio is now good, and the wet path is still a little too quiet. Not measured yet. The removed capacitor is the lowest one in the group left of MIC2 (confirmed by Jakub); its designator in the schematic (C20 or C23) is not known.

The same fault is reported by others for ES8388 boards marked V2.2: the microphones share the codec inputs with LINE IN and cannot be switched off in software. None of the reports has measurements.

- [Phil Schatzmann, the AudioKit audio input bug](https://www.pschatzmann.ch/home/2021/12/15/the-ai-thinker-audiokit-audio-input-bug/), with the capacitor changes in the comments.
- [Photo of the capacitor positions on a V2.2 A247 board](https://community.home-assistant.io/t/esp32-a1s-audio-kit-for-voice-assistant/568301/18). The layout of our board looks the same, but both of the two lowest positions were fitted.

A wet level below dry is still expected: −7.5 dB from the send divider and +0.8 dB at SUM, about −6.7 dB (calculated).

- [x] Repeat the codec check: wet relative to dry, by frequency, about −6.7 dB and flat expected. **Measured 2026-12-21**, codec check firmware, DRY on:

| | 31 Hz | 125 Hz | 500 Hz | 1 kHz | 2 kHz | 4 kHz | 8 kHz | 16 kHz |
|---|---|---|---|---|---|---|---|---|
| 2026-12-18 (22:03) | −26.9 | −26.9 | −31.8 | −35.1 | −37.3 | −38.4 | −38.0 | −38.5 |
| 2026-12-21 | −9.8 | −10.3 | −15.1 | −18.7 | −20.8 | −22.0 | −21.9 | −21.0 |

The level rose by 16 to 17.5 dB at every frequency; the tilt of about 12 dB did not change. 2nd and 3rd harmonic −56 and −52 dB. So there were two faults (reasoning, not verified):

- A loss equal at all frequencies, now mostly gone. It went with the work at SUM: a wrong resistor value or a bad joint there has this effect, a capacitor at the codec input does not.
- The tilt, still there. A capacitor in series with a resistor to ground, at a node fed from about 5 to 7 kΩ, fits all ten points within 0.33 dB RMS: about 60 to 90 nF and 1.6 to 2.2 kΩ. In the schematic that is the path C20, R44, R45 on MIC2N. So C20 is probably still fitted, and the capacitor removed was another one of the group.

- [x] The capacitor one position above removed too (Jakub, 2026-12-21), codec check repeated: **no change** (−10.4 dB at 125 Hz, −18.7 at 1 kHz, −22.0 at 4 kHz). Whether it was on the MIC2N node was not reported.
- [x] **The tilt is at the codec input, measured 2026-12-21**: single tones at −20 dBFS peak from USB, level at the codec input as the firmware reports it (idle noise subtracted):

  | 63 Hz | 125 Hz | 250 Hz | 500 Hz | 1 kHz | 2 kHz | 4 kHz | 8 kHz |
  |---|---|---|---|---|---|---|---|
  | −24.4 | −24.9 | −26.7 | −29.8 | −33.2 | −35.4 | −36.2 | −36.2 dBFS |

  It falls by 11.9 dB from 63 Hz to 4 kHz, as the whole wet path does (12.6 dB), while the dry output falls by 1.5 dB. So the path from the codec output to SUM is flat, and the load is between PRE and the ADC.
- [x] **Fixed 2026-12-21:** Jakub removed the top capacitor of the middle column in the group left of MIC2, and the codec check was repeated (20:02). The tilt is gone:

  | 31 Hz | 63 Hz | 125 Hz | 250 Hz | 500 Hz | 1 kHz | 2 kHz | 4 kHz | 8 kHz | 16 kHz |
  |---|---|---|---|---|---|---|---|---|---|
  | −8.5 | −7.7 | −8.0 | −8.0 | −8.0 | −7.9 | −8.0 | −8.1 | −8.1 | −7.7 dB |

  The calculation gives −6.7 dB, so about 1.3 dB is unexplained. At the codec input the 1 kHz test tone rose from −33.2 to −22.5 dBFS RMS. 2nd and 3rd harmonic −58 and −62 dB. Noise added by the wet path at the box output: −61.4 dBFS RMS, against −60.0 dBFS with the wet path off. From the fit above this capacitor is most likely C20; the designator is not confirmed. The two capacitors removed before it had no measurable effect on the tilt. They served only the microphone, so they need not go back.
- [x] Decide on a gain in software (codec PGA +3 dB proposed): not needed. The dry path was turned down instead, see [Dry level](#change-dry-turned-down-at-sum-2026-12-25).

### Dry path against the direct microphone (2026-12-27)

Recorded by Jakub on the ZEDi-10, two 48 kHz, 24-bit files of the same take, not kept in the repository: the microphone on channel 1, recorded directly, and the box output on channel 3. The box was fed from channel 1 through an aux send, with no DI box on either side, and the EQ of both mixer channels was flat (Jakub). Analysed the same day. Levels are not comparable in absolute terms, only across frequency and over time.

**Measured**, box against direct, relative to 1 kHz:

| 63 Hz | 250 Hz | 1 kHz | 2.5 kHz | 4 kHz | 6.3 kHz | 8 kHz | 10 kHz |
|---|---|---|---|---|---|---|---|
| +0.4 dB | +0.2 dB | 0 dB | -0.6 dB | -1.5 dB | -3.0 dB | -4.4 dB | -5.6 dB |

- The high end is lost, about like a first-order low-pass at 6 kHz. So neither a DI nor the mixer EQ causes it. Capacitors of the values in the circuit as drawn do not explain it (calculated).
- No compression in this take: the level difference stays within 0.3 dB of 4.0 dB from -55 to -20 dBFS of the direct recording, and the crest factor is unchanged within 0.4 dB. The input was fed from an aux send at one level, so this says nothing about other input levels.
- No delay between the two (1 sample), same polarity.
- Noise in the silent end of the take: -69 dBFS RMS from the box, -80 dBFS RMS direct, so about 7 dB more after allowing for the 4 dB of gain. Above 1 kHz the difference is above 20 dB: broadband hiss. The 689 Hz and 100 Hz lines of [Hum](#hum-2026-12-20) are present but weak. Which block makes the hiss is not known.

- [x] Feedback capacitors checked (Jakub, 2026-12-28): 200 pF (two of 100 pF) between pins 1 and 2 and between pins 6 and 7, 20 pF between pins 8 and 9. All match the circuit, so they are not the cause of the lost high end.
- [x] Aux send straight into channel 3, without the box, against the direct recording of channel 1 (2026-12-28, one four-channel file): **measured** flat within 0.1 dB from 63 Hz to 10 kHz. The mixer path does not lose the high end, so the loss is in the box.
- [x] Does the loss follow VOLUME or GAIN? Not VOLUME (2026-12-28, below); the take with GAIN at maximum clipped. The cause was found on 2026-12-30: a wrong resistor at SUM, see below.
- [x] Capacitor from the input, after the 1 k, to ground (Jakub, 2026-12-28): marked 101 (100 pF), as in the circuit.

**Where the high end is lost** (2026-12-30, from recordings and readings already made; nothing new measured on the board):

- The loss was there in the first usable sweep of 2026-12-18 and has not changed since: -3.0 to -3.1 dB at 6.3 kHz and -5.5 to -5.6 dB at 10 kHz on 2026-12-18, 21 and 30, with both Audio Kits (**measured**). The first sweeps of 2026-12-18 look flat only because they were overdriven: with the peaks cut off, every frequency comes out equally loud.
- It is after the gain stage. On 2026-12-21 single tones were read at the codec input, which hangs on PRE. With the load of LINE IN of that day taken off, PRE is flat: +0.3 dB at 4 kHz and +0.2 dB at 8 kHz against 1 kHz (**calculated** from measured values), while the box output is at -1.5 and -4.3 dB.
- It is in the part shared by dry and wet: the wet signal joins at SUM and is flat against dry, so it loses the same.
- It does not follow VOLUME (2026-12-28). That leaves SUM (pins 6 and 7), the output stage (pins 8 and 9) and the 100 ohm at the output.

What would give this loss there (**calculated**, one of them is enough):

| Place | Needed | In the circuit |
|---|---|---|
| Across the 22 k, pins 6 and 7 | about 1.2 nF; 1 nF and 200 pF together give -3.1 dB at 6.3 kHz, -5.7 dB at 10 kHz | 220 pF |
| Across the 100 k, pins 8 and 9 | about 240 to 265 pF; 240 pF gives -2.8 and -5.4 dB | 22 pF |
| After the 100 ohm, to ground | about 265 nF | nothing |

The values noted on 2026-12-28 give only -0.2 and -0.4 dB, so one of these places must differ from the notes, in a value or in a part not seen. Suspected, not checked.

- [x] Not needed any more, the resistor was the cause: read the marking of every capacitor that touches pins 6, 7, 8 and 9. 101 = 100 pF, 220 = 22 pF, 221 = 220 pF, 102 = 1 nF.
- [x] Resistances with the power off (Jakub, 2026-12-30): **measured** about 100 k between pins 8 and 9, about 100 ohm from the output 10 uF to the jack tip, both as in the circuit. **Between pins 6 and 7 the meter starts at 80 k and rises**; the final value was not noted. With a good 22 k there it could not settle above 22 k, because everything in parallel only lowers the reading. So the 22 k feedback resistor of SUM has a wrong value, is damaged, or has a bad joint.

  About 130 k with the 200 pF fitted explains the high end (**calculated**): -3.0 dB at 6.3 kHz and -5.6 dB at 10 kHz, against -3.0 and -5.5 dB measured. A fully open resistor does not fit: it would lose 16 dB at 6.3 kHz. The same value would make SUM about 15 dB louder than designed and raise its own noise by about 11 to 12 dB, which would fit the hiss that enters at SUM and the early overdrive of 2026-12-18. Not confirmed until the resistor is replaced and the box recorded again.
- [x] **Found: the resistor between pins 6 and 7 is 130 k, not 22 k** (Jakub read the bands, 2026-12-30: brown, orange, black, orange, brown = 130 k, 1 %). It is the value calculated above from the lost high end. How it got there (Jakub): 30 k was meant to go in, and the resistors were labelled so that 130 k looked like 30 k; it was not measured before soldering. Measure every resistor before it is fitted.
- [x] **27 k fitted there** (Jakub, 2026-12-30), not the 22 k of the plan. All the recordings after the repair were made with it. Against 22 k, **calculated**: dry and wet both 1.8 dB louder, their balance the same; 0.54 dB lost at 10 kHz instead of 0.38, 1.3 dB at 16 kHz instead of 0.9; the noise made in SUM up by 1.1 dB, less than the signal; 1.8 dB less headroom in SUM. No reason to change it.
- [x] **Fixed, the box recorded again** (Jakub, 2026-12-30 about 18:08, five four-channel files; channel 1 the microphone, channel 3 the box output). SUM has about 14 dB less gain than before (130 k to 27 k, **calculated**), for dry and wet alike.

  High end of the dry path against channel 1, relative to 1 kHz, **measured**. The new files have effects in them, so only the first 6 ms of the response were used, before the wet signal arrives; the old dry-only file went through the same analysis:

  | | 2 kHz | 4 kHz | 6.3 kHz | 8 kHz | 10 kHz |
  |---|---|---|---|---|---|
  | 130 k (dry only) | -0.4 | -1.5 | -3.3 | -4.6 | -6.0 dB |
  | 27 k (reverb only) | 0.0 | -0.1 | -0.2 | -0.4 | -1.0 dB |
  | 27 k (effects at maximum) | -0.1 | -0.2 | -0.3 | -0.5 | -0.9 dB |

  Noise in the quietest second without a signal: **measured** -87.7 dBFS RMS against -63.0 before, 24.7 dB lower. Part of it is the lower mixer gain, which was not noted, so the share of the box is not known (10 to 11 dB calculated for SUM). Against the loud parts of the voice the noise is about 16 dB lower than before, at input levels that were not the same.
- [x] Not needed any more, for the same reason: record the same test signal at the box output and then at pin 7, taken through 1 uF (plus on pin 7) and 1 k. Loss already at pin 7: SUM. Pin 7 flat: the output stage or what follows it.

- [ ] Find the source of the hiss: record the box output in one file, about 10 s a step, mixer settings untouched, the aux cable left in the input with its send at zero, effects at zero: (1) GAIN minimum, DRY on, VOLUME as for playing; (2) GAIN maximum; (3) GAIN minimum, DRY off; (4) DRY on, the reset button held; (5) reset released, after a few seconds VOLUME at zero.

- [x] Noise with DRY off (2026-12-28, box output on channel 3, effects at zero, the same mixer settings): **measured** -64 dBFS RMS with VOLUME at maximum, -71 dBFS with VOLUME at half, whether GAIN was at minimum or maximum. With DRY off the gain stage does not reach SUM, and the noise still follows VOLUME: it enters before VOLUME, at SUM or from the codec output. The same recordings show a test signal from the input leaking to the output through about a first-order high-pass at 4.5 kHz; its path is not known.

- [x] The same with DRY on, white noise from the computer through an aux send (2026-12-28), **measured**:

  | GAIN, VOLUME | 6.3 kHz | 10 kHz | Noise, DRY on | Noise, DRY off |
  |---|---|---|---|---|
  | minimum, maximum | -3.0 dB | -5.5 dB | -63.9 dBFS | -64.0 dBFS |
  | minimum, half | -3.0 dB | -5.5 dB | -69.9 dBFS | -70.8 dBFS |
  | maximum, half | -1.7 dB | -3.7 dB | -68.6 dBFS | -70.9 dBFS |

  The high-frequency loss is the same as with the microphone and does not depend on VOLUME. The row with GAIN at maximum cannot be compared: the box clipped there (the peak rose 5.2 dB while the RMS rose 9.3 dB, and the coherence fell to 0.95). Above 200 Hz the gain stage adds no measurable hiss; below 200 Hz it adds hum at GAIN maximum.
- [ ] Record the noise with the ESP32 held in reset, VOLUME at maximum, to tell the codec output from the op amp stages after the GAIN stage. Tried from the computer on 2026-12-28, not conclusive: with the USB cable of the box connected the noise at the output rose by 13 dB (**measured**, mostly multiples of 30 Hz) and covered the hiss. Measure with that cable unplugged.

- [x] Codec outputs switched off and on every 6 s by a temporary firmware (register 0x04, 0xC0 and 0x68, read back), USB unplugged, recorded at the box output (2026-12-28): **measured** the same noise in both states in every band above 200 Hz (within 1 dB), 3 dB difference below 200 Hz. The switching is heard as clicks, so it reached the output. **The hiss does not come from the codec output.** It follows VOLUME and is there with DRY off, so it enters at SUM or around it: the op amp, VREF, the supply, the wiring at the summing node, or pickup from the running ESP32.

- [x] TL074 swapped for another one for a TL074ACN (Jakub, 2026-12-28; same input range as the TL074CN), the box output recorded again: **measured** -63.1 dBFS RMS against -63.9 before, within 0.1 dB from 200 Hz to 4 kHz and 1.5 to 1.7 dB higher from 4 to 20 kHz. The mixer had reconnected over USB in between and the knob positions were not checked. The hiss does not come from a faulty op amp.

- [x] An extra 100 uF added from pin 12 of the TL074 (VREF divider) to ground (Jakub, 2026-12-28): **measured** -63.2 dBFS RMS against -63.1 before, every band within 1 dB. Noise on VREF from the supply is not the cause.
- [x] 5 V converter disconnected from the 9 V input, so the converter and the ESP32 are off and the analog board still runs (2026-12-28). **Measured**, against the converter connected: **the hiss is gone.**

  | | All | 20-200 Hz | 200 Hz-1 kHz | 1-4 kHz | 4-10 kHz | 10-20 kHz |
  |---|---|---|---|---|---|---|
  | Converter connected | -63.2 | -75.2 | -68.8 | -72.6 | -68.4 | -69.9 |
  | Converter disconnected | -76.0 | -76.8 | -84.2 | -94.9 | -101.3 | -99.6 |

  Levels in dBFS RMS. What is left is mostly 50 Hz and its odd harmonics. So the hiss comes from the converter or the ESP32, through the supply, the ground or the wiring.
- [x] Converter running, its 5 V output disconnected from the Audio Kit (2026-12-28). **Measured**: -76.1 dBFS RMS; 200 Hz-1 kHz -86.7, 1-4 kHz -80.7, 4-10 kHz -80.7, 10-20 kHz -83.5, lines at multiples of 595 Hz. So the converter alone, with no load, puts some noise into the output, 8 to 12 dB below the level with the ESP32 running above 1 kHz. A converter without load behaves differently, so this does not tell the converter under load from the ESP32.
- [x] Converter disconnected and the Audio Kit powered from a USB power bank (2026-12-28). **Measured**: -49.3 dBFS RMS after the switch-on thump, far louder than with the converter. Not conclusive: a power bank has a switching converter of its own, and which ground wires stayed connected was not recorded.
- [x] A linear regulator (7805) from 9 V to 5 V in place of the converter, feeding the BAT pads of the Audio Kit (2026-12-28): 5.12 V under load, but the CLIP light stayed on and the effects did not work, so its noise (-66.3 dBFS RMS) says nothing about the source of the hiss. The effects worked only with the ground wires taken off the regulator's middle pin, which is not a safe state: the regulator then no longer holds 5 V. Not explained. Abandoned.
- [x] New supply path (Jakub, 2026-12-28): 9 V, a new step-down converter to 5 V (a WeAct module with the Silergy SY8205, 5 A, about 500 kHz at higher loads, or one like it), a B0505S-3WR3 isolated converter, the POWER USB socket of the Audio Kit. The BAT pads no longer power the board; the cause is not known.
- [x] Output with this supply, recorded (signal.wav, 2026-12-28). **Measured**: a steady tone at 388 Hz with harmonics, -11.4 dBFS RMS. The effects can be heard under it. The tone drifts (387.6 to 388.6 Hz) and its level moves by about 2.5 dB, and 388 Hz is not the audio block rate (689 Hz, here at -47 dBFS), so it looks like an oscillation, not a clock.
- [x] Cause of the tone: the isolated converter has no wire between its input and output minus, so the digital node had lost its connection to the analog node. With the analog ground joined to the output minus of the B0505S (Jakub, 2026-12-28) **the 388 Hz tone is gone**.
- [x] Noise against SPACE with that ground wire (signal-noise-reverb.wav, 2026-12-28; VOLUME, GAIN and what was plugged into the input not recorded). **Measured**: -73.5 dBFS RMS with SPACE down, up to -47.0 with SPACE up, and back to -73.5: 26 dB more. It is mostly hiss, with lines at 100, 589 and 689 Hz among the strongest. The reverb makes no sound of its own, so it plays back noise that is already at the codec input; the 689 Hz (audio block rate) and 100 Hz (control scan) lines show that at least part of it comes from the ESP32.
- [ ] SPACE up, nothing in the input: does the noise follow GAIN? If yes, it enters at or before the gain stage; if not, after it.
- [x] Analog ground joined to a GND pin of the ESP32 board instead (Jakub, signal-noise-reverb2.wav, 2026-12-28; all effects at zero; whether the wire to the B0505S was removed, not recorded). **Measured**: -69.7 dBFS RMS, the same within 0.1 dB for all 12 s. The 689 Hz line is -94 dBFS against -78 before with SPACE down, and the noise between the lines is about 10 dB lower. What is left is almost only a tone at 390.5 Hz with harmonics, strongest at 1.2 to 2.3 kHz.
- That tone drifts slowly (390.4 to 390.8 Hz), too much for a crystal clock, and the firmware makes no such frequency. It is close to the 388 Hz tone of signal.wav, so the two may have one source, and then the missing ground only made it loud, instead of causing an oscillation. Suspected, **not tested**: one of the two new converters, working in bursts.
- [x] The same ground wire with SPACE turned up: **by ear** it now changes the hum only slightly (Jakub, 2026-12-28), so the 26 dB rise is gone. The delay repeats the hum, so the tone also reaches the codec input, not only the output. Not recorded.
- [ ] Only if the noise comes back: move the ground wire to the sleeve of the LINE IN jack J1 (AGND), as the only connection between the two nodes, and record again.
- [ ] The 390 Hz tone: record with the analog board on its own 9 V battery (plus and minus of the 9 V supply off the board). Tone gone: it comes through the shared 9 V supply or its ground. Tone still there: it comes from the Audio Kit side.
- [x] The 390 Hz tone with a 7805 in place of the WeAct converter, the B0505S and the POWER USB socket as before (signal-noise-7805.wav, 2026-12-28). **Measured**: the tone is still there, now at 373.0 to 373.8 Hz, rising slowly; -70.9 dBFS RMS against -69.7, noise between the lines unchanged. So the WeAct converter is not its source, and the source changes its pitch a little with the supply.
- Suspects left, **not tested**: the B0505S, and the battery charger of the Audio Kit (U1). The charger is powered only from the USB sockets, so it did not run while the board was fed through BAT; with no battery it may keep starting and stopping on the small capacitor at BAT (C6).
- [x] Capacitor added across the BAT pads (Jakub, 2026-12-29): **by ear** the tone gets lower. The B0505S does not see that capacitor in a way that would set its pitch, so **the source of the tone is the battery charger of the Audio Kit (U1)**, cycling with no battery connected. It runs whenever the board is powered through a USB socket.
- [x] R3 removed (Jakub, 2026-12-29; the resistor marked 122, from the PROG pin 2 of U1 to ground, esp32-audio-kit-v2.2-schematic p2), to stop the charger. **The board no longer starts:** D3 (3.3 V) is dark. Touching the PROG side of the empty R3 with a voltmeter lights D2 (charging), so 5 V reaches the charger and its LED from the USB socket.
- Suspected, **not tested**: the Schottky diode D1 (marked S4), the normal path from the USB socket to the board, is open. Then the board had been running through the charger, U1 to BAT to Q1, and the 390 Hz tone was the charger failing to carry the board's current.
- [x] D1, DC voltage against ground, powered through POWER USB (Jakub, 2026-12-29): **measured** 5.36 V on the USB side, 1.96 V behind it. A working Schottky diode drops about 0.2 to 0.5 V, so D1 does not conduct as it should. What damaged it is not known.
- [x] No short from the far side of D1 to ground (Jakub, 2026-12-29). The old D1 was to be taken off, its pads joined, and a 1N5819 put into the 5 V wire of the supply cable, R3 left out: **this did not bring the board back** (what was measured after it was not recorded).
- **Decision (Jakub, 2026-12-29): this Audio Kit is not repaired any further; it is replaced with another ESP32-A1S Audio Kit V2.2.** The Daisy Seed was considered (its own 5 to 17 V supply input, 12 analog inputs, 64 MB of SDRAM), but was not in stock.

- Treble of the dry path: **by ear** the voice was very clear in the last tests before the Audio Kit failed (Jakub, 2026-12-29), so the dull sound of the rehearsal was no longer heard. Not measured since. Changed between the measured loss (-3 dB at 6.3 kHz) and those tests: the op amp (TL074ACN), 100 uF more on VREF, the supply and the ground wiring. Which of them matters, if any, is not known; less hiss alone can also make a voice sound clearer.
- [x] Treble of the dry path measured again on 2026-12-30: the loss is still there, see the recordings with the new board below.

**Bringing up the new board** (plan, 2026-12-29; wet path fixed 2026-12-30). One change at a time, so that a fault has one possible cause:

State on 2026-12-30 (Jakub): the new board is in the box and plays. It is marked "V2.2 A618", the old one only "V2.2", and the layout differs a little. **By ear** the sound is clean; any noise left is quiet, not measured yet.

- [ ] Unmodified, nothing soldered, powered only from USB: upload the box firmware and read the boot report and `errors=0`. The board must carry an ES8388; some boards sold as V2.2 have an AC101. Firmware uploaded and running (2026-12-30); the boot report and `errors` were not recorded.
- [ ] Still unmodified: `make codec-check`, as the reference for this board.
- [x] MIC2 capsule removed (Jakub, 2026-12-30), after a check that it was live. The capacitors stay for now, because this is another version of the board: they come off only if the codec check shows the loss.
- [x] The codec check showed the loss (2026-12-30, below), and C20 was removed: the capacitor that loaded LINE IN, C20 in the schematic. **Do not go by its position on the old board: the parts around MIC2 are laid out differently on the V2.2 A618.** Power off, with a continuity meter: the capacitor with one pad on module pin 14 (MIC2N) and the other on the minus pad of the empty MIC2 place (M2N; esp32-audio-kit-v2.2-schematic p2; it matched on this board). On the old board it was the top one of the middle column in the group left of MIC2 (see the table of removed capacitors). The other two removed from the old board had no measurable effect. Repeat the codec check: the wet path flat again.
- [x] Supply in use (Jakub, 2026-12-30): 9 V, a 7805 instead of the step-down converter, the B0505S-3WR3, the BAT connector. The voltage at the plug was not recorded. The plan was: 9 V, the step-down converter, the B0505S-3WR3, the BAT connector, as in Samplotron, which works that way. Before connecting the board: 5.5 V at most at the plug, and the polarity checked against the markings on the board. The charger gets no supply this way. Never the BAT plug and USB at the same time; the 9 V supply of the analog board may stay on, see [Testing on the hardware](../hardware-testing.md#setup).
- [ ] Ground: the analog ground joined to a GND pin of the Audio Kit with one wire, and nowhere else to the output minus of the B0505S.
- [ ] Record the box output with the effects at zero and with SPACE and FEEDBACK up, VOLUME at maximum and GAIN at minimum. To compare: -63.2 dBFS RMS with the old supply; about -94 to -96 dBFS in each band between the lines with this supply and ground (VOLUME not recorded then).

**SEND did not work, fixed** (Jakub, 2026-12-30): the voltage at the wiper followed the knob, but at ADS7830 CH0 it stayed near zero. The CH0 input was shorted to ground through the enclosure. Rebuilt so that it cannot touch again.

**Recordings of the box with the new board** (Jakub, 2026-12-30, ten four-channel files from the ZEDi-10, 48 kHz, not kept in the repository). Channel 1 is the microphone, channel 3 the box output. The box is fed from an aux send, so channel 3 also carries the gain of the aux send, the aux master and its own channel: about 29 dB over channel 1, which says nothing about the box. The knob positions were not recorded, except TONE, at about half in most files (Jakub).

- [x] Noise at the output, no signal, effects at zero, DRY on: **measured** -62.8 dBFS RMS; 20-200 Hz -68.7, 200 Hz-1 kHz -67.0, 1-4 kHz -72.6, 4-10 kHz -70.8, 10-20 kHz -72.7. The same with DRY off. Mostly hiss; the largest lines are 100 Hz (-75 dBFS) and 589, 689 and 789 Hz (-82 to -85). The absolute level cannot be compared with the older recordings, the mixer gains may differ. About 63 dB below the highest peaks of the speech.
- [x] The 390 Hz tone: **gone**, no line found there.
- [x] Noise with SPACE at maximum, after the reverb has died away: **measured** -62.5 dBFS RMS, within 1 dB of the effects at zero. The 26 dB rise of 2026-12-28 is gone.
- [x] Treble of the dry path, from speech (coherence 0.99 or more up to 10 kHz), relative to 1 kHz: **measured**, unchanged from 2026-12-27, about a first-order low-pass at 6 kHz. So the op amp, the capacitor on VREF, the supply and the ground wiring did not change it, although the voice sounded clear by ear:

  | 63 Hz | 250 Hz | 1 kHz | 2 kHz | 4 kHz | 6.3 kHz | 8 kHz | 10 kHz |
  |---|---|---|---|---|---|---|---|
  | -0.1 dB | +0.1 dB | 0 dB | -0.3 dB | -1.5 dB | -3.2 dB | -4.5 dB | -5.8 dB |

- [x] Treble of the wet path, from the reverb recording against the same speech through the firmware's own reverb on the computer. TONE was at about half in most of the recordings (Jakub), so its exact value was fitted: at TONE 0.6 the difference, after the loss of the dry path is taken off, is a shelf 11 dB deep centred near 680 Hz, with 0.8 dB RMS left over (1.0 and 0.3 dB in the two halves of the file). That is close to the 12 dB tilt of the old board before its LINE IN capacitor was removed. **Very likely the new board has the same load at LINE IN**; not confirmed, because the shape at the low end rests on the fitted TONE. The treble does not: TONE is a high-pass, and at any setting from 0 to 0.5 the wet path loses 5 to 6 dB more than the dry one from 2.5 to 6.3 kHz, relative to 1 kHz. The codec check decides.
- Clipping: channel 3 reaches full scale in six files, for 86 to 723 samples in five of them, and for 89,794 samples (1.9 s) in the CHAOS file, up to 58 samples in a row. These recordings cannot tell whether the mixer or the box clips.
- `mic-delay-off-reverb-max-dry-on.wav` has no dry signal in it: DRY was off in that take, or the file name is wrong.
- [x] **Codec check of the new board** (2026-12-30 17:09, MIC2 capsule removed, all capacitors still fitted; Audio Kit on USB, analog board on 9 V, box output on channel 3): **measured**, the wet path against the dry one:

  | 31 Hz | 63 Hz | 125 Hz | 250 Hz | 500 Hz | 1 kHz | 2 kHz | 4 kHz | 8 kHz | 16 kHz |
  |---|---|---|---|---|---|---|---|---|---|
  | -2.7 | -2.1 | -3.0 | -4.6 | -7.7 | -11.2 | -13.5 | -14.6 | -14.8 | -14.8 dB |

  **Confirmed: the new board has the same load at LINE IN as the old one**, a loss of about 12.5 dB from 63 Hz to 4 kHz. At 63 Hz the level is the calculated one (-2.2 dB), so nothing else is wrong. No I2S errors, no clipped samples, 2nd and 3rd harmonic -55 and -54 dB. The noise at the output, -49.7 dBFS with the wet path on or off, is raised by the USB cable and says nothing about the box.
- [x] **C20 removed** (Jakub, 2026-12-30; found with a continuity meter, one pad on module pin 14, the other on the minus pad of MIC2; the first part below MIC2 with the module's antenna to the left), codec check repeated at 17:19 with the same mixer settings: **measured**, the loss is gone:

  | 31 Hz | 63 Hz | 125 Hz | 250 Hz | 500 Hz | 1 kHz | 2 kHz | 4 kHz | 8 kHz | 16 kHz |
  |---|---|---|---|---|---|---|---|---|---|
  | -1.5 | -0.7 | -0.9 | -0.9 | -0.9 | -0.8 | -0.9 | -1.0 | -0.9 | -0.8 dB |

  Flat within 0.3 dB from 50 Hz to 15 kHz, and 0.8 dB below the dry path. At the codec input the same 1 kHz tone rose from -29.7 to -19.4 dBFS RMS, so the CLIP light and the codec's full scale now come about 10 dB earlier at 1 kHz. 2nd and 3rd harmonic -66 and -67 dB, no I2S errors, no clipped samples. Noise added by the wet path at the box output: -53.5 dBFS RMS with the USB cable connected, which raises it. So C20 is confirmed as the load; the other capacitors around MIC2 stay.
- [x] CHAOS recorded again after the 27 k was fitted (2026-12-30): **measured** no sample at full scale in either file, peaks at -6.5 and -8.9 dBFS, against 1.9 s at full scale before. By ear it has headroom and does not distort; the limiter is heard pumping a little, and Jakub is fine with keeping it as part of the effect.

### Hum (2026-12-20)

**DC voltages, measured** with a multimeter against GND, box running:

| Point | Measured | Calculated |
|---|---|---|
| TL074 V+ (pin 4) | 8.85 V | - |
| VREF | 4.90 V | 5.05 V from 8.85 V and the 10 k / 13.3 k divider; 3 % lower is within 5 % resistors |
| SUM inverting input (pin 6) | 4.86 V | equal to VREF (pin 5) within the op amp offset, a few mV |
| DC converter output | 5.14 V | - |
| ADC supply (ADS7830) | 3.44 V | - |

Pin 6 sits 40 mV below VREF, more than the TL074C offset (13 mV maximum, TI SLOS080W). Not explained yet: VREF and pin 6 may have been measured at different points; to check, measure pin 5 against pin 6 directly and the DC at pin 7.

**Observed by ear:**

- The hum grows as GAIN is turned up. So it enters at the gain stage U1A or ahead of it: the input jack and its wire, the input ground, the bias to VREF, or the ground end of the gain leg (3k3, GAIN pot, 47 µF). Hum entering after U1A would not follow GAIN.
- Moving the ground wire of the VOLUME pot from the ground of another pot straight to the common ground point did not remove it. That fits: VOLUME comes after the gain stage.

**Recording noise.wav, 2026-12-19**, before the VOLUME ground was moved (box output on the mixer, recorded over USB; VOLUME turned up and down during it; GAIN and what was plugged into the input were not recorded). Its spectrum, analysed 2026-12-20:

- 100 Hz with harmonics at 200 and 300 Hz; very little at 50 Hz. Twice the mains frequency points to rectifier charging currents or supply ripple returning through a shared ground, not to 50 Hz picked up by a high-impedance wire.
- 689 Hz with a harmonic at 1378 Hz: 44.1 kHz / 64, the rate of the firmware's audio blocks (`DMA_FRAMES = 64`, lib/fx_device/src/device_config.h). That is ESP32 current at each I2S block reaching the analog path through ground or supply.
- Both rise and fall together by about 40 dB while VOLUME is turned, so they enter at the same point, ahead of VOLUME.

**Tests, 2026-12-20** (by ear):

- [x] Box powered from a power bank instead of the mains adapter: **the hum stays.** So the adapter is not the cause.
- [x] Input jack shorted (tip tied to sleeve), and then with no plug in the input at all; the only cable connected is the box output to the mixer: **the hum stays, and still grows with GAIN.** So it is not a ground loop through the cables and not in the mixer's send: it is made inside the box. (An earlier note that shorting removed the hum was wrong: the output had been shorted, not the input.)

**Recording noise-no-ads.wav, 2026-12-20**, with the ADS7830 supply disconnected (box output on the mixer, recorded over USB). VOLUME and GAIN start at zero; VOLUME is raised to maximum, then GAIN. Analysed 2026-12-20:

| Component | Level at full VOLUME and GAIN | Share of the noise power |
|---|---|---|
| 689 Hz (44.1 kHz / 64, the firmware's audio block rate) | −44.7 dBFS | 50 % |
| 1378 Hz, its 2nd harmonic; then 2756, 3445, 4824, 5513 Hz | −51.2 dBFS | 11 %, the rest about 3 % |
| Multiples of 16.7 Hz (a 60 ms period): 16.7, 33, 50, 67 Hz and up | −51.4 dBFS at 16.7 Hz, −55.8 dBFS at 50 Hz | about 25 % |
| 100 Hz | −71.3 dBFS | 0.1 % |
| All together | −41.6 dBFS RMS | |

- Turning GAIN from minimum to maximum raises every component by the same 10.6 dB, which matches the calculated GAIN range of about 11 dB: all of it enters at U1A or ahead of it.
- The hum stays with the ADS7830 unpowered, so the ADS7830 is not its source.
- Most of it is the ESP32's audio block rate: current drawn at every I2S block reaching the input of U1A through ground or supply.
- The 100 Hz that led in noise.wav (mains adapter, 2026-12-19) is almost gone. The 60 ms series is not explained: nothing in the firmware runs every 60 ms (the control scan is 10 ms, the report 500 ms). How the box was powered and what was in the input were not recorded.

- [x] Audio Kit powered alone from a power bank through its USB port, the mains adapter disconnected, so the analog board has no supply at all: **the hum is still heard** (2026-12-20). So at least part of it reaches the output without U1A: through the codec output wire into SUM and the unpowered op amp and its resistors, or through the grounds. Whether it changed with GAIN or VOLUME in this test was not recorded.
- The 100 Hz series in noise.wav (2026-12-19) is probably the ADS7830 scan, every 10 ms, not the mains: it is almost gone in noise-no-ads.wav, recorded with the ADS7830 unpowered. Not checked under the same settings.

What is left (untested): the hum is made inside the box by the running Audio Kit and amplified by U1A. Which way it reaches U1A is not known yet: through ground, through the 9 V supply shared with the converter, or picked up by the wires of the GAIN pot. With the input shorted, U1A amplifies whatever lies between the ground at the input jack and the ground at the bottom of its gain leg (the 47 µF), by up to about 4 times, plus noise on VREF reaching pin 3 and noise picked up by the wires to the GAIN pot. The likely sources are the currents of the ESP32 and the 5 V converter: the recording above shows the firmware's 689 Hz block rate. The 100 Hz in it is not explained by a power bank supply; the recording was made on the mains adapter, and the hum heard now has not been recorded.

To check next (untested):

- [x] Record the hum now: noise-no-ads.wav, above.
- [x] Hold the ESP32 in reset (the EN or RST button) while listening: **the hum disappears completely** (2026-12-20). So all of it, the 689 Hz series and the 16.7 Hz series alike, comes from the running Audio Kit: the ESP32's (and the codec's) currents, not the mains.
- [ ] AC voltage on V+ (pin 4) and on VREF, with a meter on its AC millivolt range, or a scope. Also between the input jack sleeve and the 47 µF ground. Each with the ESP32 running and in reset.
- [x] Ground wiring inside the box, as wired on 2026-12-20. Two ground nodes, joined only through the DC converter (its input and output minus are one node inside a non-isolated converter):
  - **Digital node**, the converter's output minus: the ESP32 supply minus, an ESP32 GND pin (removing this wire did not change the hum), the ADS7830 supply minus.
  - **Analog node**, the minus of the 9 V input ahead of the converter: the potentiometers, the analog board GND, the input jack sleeve, the output jack sleeve.
  - Not recorded yet: where the panel pots of the ADS7830 take their 3.3 V from, and whether the wires to and from the codec (send to INR, return from the codec output) carry a ground of their own.
- [x] Box powered as usual: the wire from the codec output disconnected from the analog board: **silence at the output, no hum** (2026-12-20). So the hum travels on the codec output wire into SUM, not through the box's ground wiring.
- [x] SEND and SPACE at zero: **the hum stays** (2026-12-20). The host tests (test/test_panel/test_silent_box.cpp) check that the firmware's output is exactly zero then, for the pedal positions that send nothing; the pedal is not wired yet, so its reading is not known. So the hum is most likely electrical noise on the codec output, not in the digital audio.
- [x] **Ruled out 2026-12-20** (was the likely cause): the wire sits on the right channel of J2, which the firmware leaves without signal (see [Codec path check](#codec-path-check-2026-12-18)). Then the wet signal is only crosstalk, about 28 dB too low, and the 3.6 kΩ at SUM amplifies the codec's own noise by about 6 times to make up for it. Test: move the wire to the other contact of J2 (tip against ring). If the wet level rises by about 28 dB, put the 22 kΩ back and listen to the hum again.
- [x] Firmware with both channels of J2 driven (a trial branch, since deleted: right DAC to the right mixer, ROUT1 at 0 dB, both DACs on): **the hum stays** (2026-12-20), **and the wet level does not change** (Jakub, 2026-12-20). So the wet signal is not crosstalk from the undriven channel; see [Codec path check](#codec-path-check-2026-12-18).
- [x] GAIN checked again (2026-12-20): **it does not change the hum, only VOLUME does.** The earlier observation was wrong. This fits the hum arriving on the codec output wire into SUM, after GAIN.
- **Recording noise-lr.wav, 2026-12-20**, VOLUME at maximum, the firmware above, ADS7830 powered. Analysed 2026-12-20, against noise-no-ads.wav at the same VOLUME:

  | Component | noise-lr.wav | noise-no-ads.wav |
  |---|---|---|
  | 689 Hz, the audio block rate | −40.0 dBFS | −44.7 dBFS |
  | 1378 Hz | −48.8 dBFS | −51.2 dBFS |
  | 100 Hz, with 200, 300, 500, 600, 900 Hz | −44.1 dBFS | −71.3 dBFS |
  | Multiples of 16.7 Hz | −92.5 dBFS at 16.7 Hz | −51.4 dBFS |
  | All together | −37.0 dBFS RMS | −41.6 dBFS RMS |

  The 100 Hz series is back with the ADS7830 powered: it is most likely the control scan, which reads the ADS7830 every 10 ms. The 16.7 Hz series came only with the ADS7830 unpowered. So both lines come from digital activity on the Audio Kit side: the audio blocks and the I2C scans.
- [ ] The codec's output registers are already at 0 dB (LOUT1 and LOUT2, register 0x2E and 0x30, lib/fx_device/src/device/codec_settings.cpp), so the quiet wet level found on 2026-12-18 is not a low volume setting. The wire is soldered to one channel of the headphone jack J2 (2026-12-20). Disconnecting the ground of J2 from the box's ground changed neither the wet signal nor the hum, so a ground loop through J2 is not the cause.
- [ ] Disconnect the 3.3 V feed of the ADS7830 panel pots, with the ESP32 running.
- [x] Listen to J2 alone: the analog board's wire off J2, a cable from J2 straight to a mixer channel, the box output not connected: **the hum is there** (2026-12-20). So the codec output itself carries it, against its own ground; the analog board and the box's ground wiring are not the cause.
- On this board the ES8388 sits inside the ESP32-A1S module, which has one 3.3 V pin for both (esp32-audio-kit-v2.2-schematic p2: M1 pin 2). J2 takes HPOUTL and HPOUTR through R21 and R20, with its sleeve on AGND. So the ESP32's supply current, pulsing with the audio blocks and the control scans, reaches the codec's output drivers inside the module. Not verified: it is the likely path, not a measured one.
- [x] Trial firmware `flat_load` (a trial branch, since deleted): a busy task on each core keeps the CPU from stopping between blocks, so the current does not pulse. **By ear the hum is gone** (2026-12-20). Recording noise-flat-load.wav, VOLUME at maximum, analysed against noise-lr.wav under the same setup:

  | Component | noise-flat-load.wav | noise-lr.wav | Change |
  |---|---|---|---|
  | 100 Hz, the control scan | −87.3 dBFS | −44.1 dBFS | −43 dB, gone |
  | 689 Hz, the audio block rate | −57.8 dBFS | −40.0 dBFS | −18 dB, still the largest line |
  | 1378 Hz | −65.5 dBFS | −48.8 dBFS | −17 dB |
  | 20 to 500 Hz | −63.3 dBFS | −43.5 dBFS | −20 dB |
  | 4 to 20 kHz (hiss) | −52.5 dBFS | −49.1 dBFS | −3 dB |
  | All together | −50.1 dBFS RMS | −37.0 dBFS RMS | −13 dB, now mostly hiss |

  A faint new series at about 190, 380 and 570 Hz (−69 to −75 dBFS) is not explained. What is left of the 689 Hz line may be the I2S DMA and PSRAM traffic at every block, which a busy CPU does not hide.
- Cause, as far as tested: the CPU stopping in the idle tasks between audio blocks and control scans makes the supply current of the ESP32-A1S module pulse, and the codec output inside the module carries it. Costs of the trial, not measured: a higher steady current from the 3.3 V supply, and the idle tasks' watchdogs are off.
- [ ] Not needed, the firmware fix worked: a low-ESR capacitor of 100 to 470 µF with 10 µF ceramic on the module's 3.3 V pin (M1 pin 2, at C11 and C9), to lower the ripple there.
- [ ] Compare the hum at J2 with a full-scale wet signal there: the wet level found on 2026-12-18 was about 28 dB too low, and the 3.6 kΩ at SUM raises the hum by about 15.7 dB to make up for it. With a full-level wet signal the 22 kΩ could go back. Since 2026-12-21 the resistor is 20 kΩ, so the hum from the codec should be 14.9 dB lower than with 3.6 kΩ (calculated, not measured).
- [ ] AC voltage between the J2 sleeve and the analog board GND, ESP32 running and in reset: the ground difference that adds to the codec output on its way to SUM.
- [ ] AC voltage between the digital node and the analog node (converter output minus against input minus), ESP32 running and in reset.
- [ ] The wires from the board to the GAIN pot: length, and whether they run past the converter or the Audio Kit.
- [ ] Pin 5 against pin 6 directly, and the DC at pin 7 (see the table above).

### Not verified

- Which connector carries the codec output the firmware uses. The schematic shows HPOUTL reaching the earphone jack J2 through R21 (esp32-audio-kit-v2.2-schematic p2); RudeBox powers the left DAC output. Measured 2026-12-18: the board takes the left side, at a level far below the expected one (see [Codec path check](#codec-path-check-2026-12-18)).
- The value of the existing VOLUME pot. 10 kΩ to 50 kΩ works here.
- Behaviour at switch-on: the output may thump while VREF rises. Bring the mixer channel up after the box.

### To check on the board

- [x] Before inserting the chip: V+ and polarity at pins 4 and 11. Checked 2026-12-16, values not recorded.
- [x] V+, VREF and pins 1, 7, 8 (all three outputs at VREF) without signal. Checked 2026-12-16; V+ and VREF measured 2026-12-20, see [Hum](#hum-2026-12-20).
- [ ] DC voltage at the codec send node is 0 V; peak voltage there with PRE clipping is below 1.95 V.
- [ ] Gain at minimum and maximum of the GAIN pot, at 1 kHz (works by hand; the numbers are not measured).
- [ ] No click from the DRY switch, and none or only a faint scratch when turning GAIN.
- [ ] No hum or whine with the ESP32 running (stage 1 "done when"): none noticed 2026-12-16, but hum heard 2026-12-20, growing with GAIN; see [Hum](#hum-2026-12-20). Not measured; a noise figure with the send muted is still on the list above.
- [ ] CLIP LED connected and checked against the −3 dBFS threshold: raise a sine slowly and compare the moment the LED lights with the level in a codec capture; check the 150 ms hold.
- [x] Pedal: CH7 codes at heel and toe (75 and 196, 2026-12-22) and with nothing plugged in (255, 2026-12-22) (see [Pedal input](#pedal-input-decided-2026-12-22)).

## Sources

- es8388-datasheet p30: absolute maximum input voltage.
- es8388-datasheet p31: full-scale input level, input impedance, ADC dynamic range.
- esp32-audio-kit-v2.2-schematic p2: LINE IN jack J1, C12 and C13, microphones.
- RudeBox `README.md` and `src/es8388.cpp`: LINE IN channel selection and the microphones shared with LINE IN, tested on the hardware.
