# Velostat information.

Used for pressure sensitive analog buttons.

Notes written within context of creating a button e.g. on a guitar controller and for specific sheet of Velostat purchased. Other sheets/sizes/thicknesses may vary.

## Velostat characteristics

- Velostat is a carbon‑black‑loaded polyethylene film
- It is flexible and suitable for tactile sensors
- It shows nonlinear deformation under load
- Hysteresis depends on force velocity (rate of loading/unloading

|Thickness|Details|
|------|-------|
|Documented thickness|0.1mm|
|Velostat|0.08mm -> 0.09mm|
|Squished Velostat|0.04mm -> 0.05mm|

Note that thicknesses were approx, measured with calipers.

Recommended assumption - during testing ranged from 0.9 -> 0.5mm as it compressed.

|State|Resistance|
|-----|----------|
|1x2cm|~40k-20k ohm|
|Squished|Down to effectively 0 ohm, but use 100 as a bottom end guide|

Note that un-squished resistance was some what unreliable and depended on resting position of components. Realistically around 20k ohm was measured as being a good 'untouched' start value, also accounting for e.g. finger touching without applying actual usable pressure.

## Support material characteristics

Copper tape, used to sandwich Velostat and to solder to...

|State|Details|
|------|-------|
|Copper tape thickness|0.05mm|
|Squished copper tape thickness|0.04mm|

Note that thicknesses were approx, measured with calipers.

Recommended assumption - 0.05mm

---

# Auto Calibration

Calibration Algorithm for Velostat / FSR / Force Sensors

## Overview

Assume:

- Sensor + fixed resistor as a voltage divider into ADC
- You read a raw value: 0->4095

Force sensors (Velostat, FSR, DIY FSR stacks) produce a raw ADC value that must be:

- Stabilized
- Baseline‑corrected
- Normalized
- Drift‑compensated
- Debounced with hysteresis


## One‑time startup calibration

### Baseline (no‑load)

At boot, capture the no‑load baseline and an approximate max‑load.

Step A — Baseline

- Take N samples (e.g. 200) over ~0.5–1 s with no touch
- Average them →  ```baseline_raw```

```
float calibrateBaseline(int samples) {
    long sum = 0;
    for (int i = 0; i < samples; i++) {
        sum += analogRead(PIN);
        delay(2);
    }
    return (float)sum / samples;
}
```

Step B (Optional) - Max load (optional but nice)

- Press “full force” once during a guided calibration
- Capture peak → max_raw

If you skip this, you can use a best estimate default, or learn max_raw over time (see later).

## Per‑Sample Processing Pipeline

Per‑sample processing pipeline

For each ADC read:

- Read & smooth
- Subtract baseline
- Clamp
- Normalize
- Apply deadzone + hysteresis

### Smoothing (EMA)

```
float ema = 0;
const float alpha = 0.2; // 0–1, lower = smoother

int raw = analogRead(PIN);
ema = alpha * raw + (1.0 - alpha) * ema;
```

### Baseline subtraction

```
float delta = ema - baseline_raw;
if (delta < 0) delta = 0;
```

### Normalization

```
float norm = 0.0;
if (max_raw > baseline_raw + 1) {
    norm = delta / (max_raw - baseline_raw);
}
if (norm > 1.0) norm = 1.0;
```

Now norm is 0.0–1.0 force.

Map to MIDI, etc.:

```
int value = (int)(norm * 127.0f + 0.5f);
```

### Deadzone + hysteresis

Avoid flicker around zero:


```
const float threshold_on  = 0.05; // 5%
const float threshold_off = 0.03; // 3%

static bool active = false;

if (!active && norm > threshold_on)  active = true;
if (active  && norm < threshold_off) active = false;
```

## Drift compensation (auto‑rebaseline)

Velostat/FSR will drift. You can slowly adapt baseline when you’re confident there’s no touch.

Logic:

- If norm is very low for a while → treat as “no touch”
- Slowly move baseline_raw toward current ema

```
const float drift_alpha = 0.001; // very slow
const float idle_threshold = 0.02; // 2%

if (norm < idle_threshold) {
    baseline_raw = (1.0 - drift_alpha) * baseline_raw
                 + drift_alpha * ema;
}
```

You can also learn max over time:

```
if (norm > 0.9 && ema > max_raw) {
    max_raw = ema;
}
```

## Multi‑pad / grid calibration

For an array (e.g. Velostat + 3D grid):

- Store per‑pad:
- baseline_raw[i]
- max_raw[i]
- ema[i]
- Run the same pipeline per pad
- Optionally normalize across pads so they “feel” similar:
- e.g. scale each pad so typical hit → same output

## Velocity vs Pressure (Drum‑Style Use)

If you want velocity (how fast it was hit) and pressure (how hard it’s held):

- Velocity: peak delta / rise time at onset
- Pressure: steady‑state norm after a few tens of ms

Simple velocity estimate:

```
// On rising edge:
float velocity = (delta_peak - delta_baseline) / rise_time_ms;
```

You can approximate by just using the max delta in first 30–50 ms after touch

Optional: normalize pads so they feel consistent.

## Minimal Working Loop (Pseudo‑C)

```
void loop() {
    int raw = analogRead(PIN);

    // 1) EMA
    ema = alpha * raw + (1.0 - alpha) * ema;

    // 2) Delta
    float delta = ema - baseline_raw;
    if (delta < 0) delta = 0;

    // 3) Normalize
    float norm = 0.0;
    if (max_raw > baseline_raw + 1) {
        norm = delta / (max_raw - baseline_raw);
    }
    if (norm > 1.0) norm = 1.0;

    // 4) Drift correction
    if (norm < idle_threshold) {
        baseline_raw = (1.0 - drift_alpha) * baseline_raw
                     + drift_alpha * ema;
    }

    // 5) Deadzone + hysteresis
    if (!active && norm > threshold_on)  active = true;
    if (active  && norm < threshold_off) active = false;

    // 6) Use norm / active
    // e.g. send MIDI, trigger event, etc.
}
```

## Output Mapping

### MIDI‑style

```
value = int(norm * 127)
```

### Continuous control

```
value = norm (0.0–1.0)
```

## Notes

- EMA smoothing stabilizes noisy Velostat/FSR readings.
- Drift compensation is essential for Velostat due to material creep.
- Hysteresis prevents false triggers.
- Max‑value learning adapts to different users and pad stiffness.