The controller itself includes more components than listed below, but these are what were documented at the time of writing.

# Neck

# Fret Buttons

5 inputs, linked up to 8 lines. We re-used the lines for 5 buttons, gnd, +ve and a signal line for LED's.

# Slider

The slider is the control on the next you can slide a finger up and down. Only 1 slider position will be registered at a time, even if more than one is pressed - always the one nearest the bottom of the slider.

## Overview

TThe RSF‑3031‑3‑C “next‑fret” sensor used in Guitar Hero guitars outputs a variable duty cycle pulse signal proportional to capacitive touch. It is not a digital on/off switch — it behaves like a capacitive proximity sensor whose duty cycle changes depending on finger contact.

Duty cycle is the length if time a pulsed signal remains high/low, not the frequency of the pulse.

Because no public datasheet exists for the RSF‑3031‑3‑C (it’s an OEM‑only part used in RedOctane/Harmonix hardware), here is what is known from reverse‑engineering of GH controllers and from the behaviour of similar 3‑pin capacitive sensors.

The RSF‑3031‑3‑C has:

- VCC (usually 3.3V in GH guitars
- GND
- OUT (analog voltage)

Warning: The OUT pin _appears_ to produce a smooth analog voltage if measured with a multi meter and it will give a variable voltage, changing with finger contact. Looks like you can just feed this into an ADC pin and read it, but you can't!

- ~0.2–0.4V when untouched
- ~1.0–2.0V when a finger is near
- ~2.5–3.0V when fully touched

Exact values vary by board revision.

Need to read that signal as a pulse!

## Details

The RSF-3031-3-C is a dedicated capacitive touch sensor controller used on the Guitar Hero (World Tour / GH5) neck slider PCB. To minimize wire count through the neck ribbon cable back to the mainboard, it encodes 5-zone touch position into a single-line, variable pulse-width signal rather than using a bus protocol like I2C or SPI. Signal Characteristics Voltage Level: 3.0V – 3.3V logic (powered directly from the guitar’s regulated battery rail).

It is directly safe to wire to ESP32-S3 3.3V GPIO pins.

- Signal Format: Pulse Width Modulation (PWM) / Duty Cycle modulation
- Base Frequency: Typically runs in the 1 kHz to 5 kHz range (period of roughly 200 µs to 1000 µs)
- Position Encoding:No
- Touch: Pin remains idling (either constant state or a fixed default baseline pulse, depending on board revision)
- Touch Active: The high-pulse duration ($\mu s$) scales proportionally from the top zone (highest fret) down to the bottom zone (lowest fret)
- Multi-Touch / Slides: Sliding between zones produces smooth linear transitions in pulse width rather than step jumps
  
## How to Measure on an ESP32-S3

Because the ESP32-S3 operates at native 3.3V logic, measuring this signal requires only a direct pin connection and a timing-capable peripheral or interrupt handler.

Hardware Connection

- VCC: Connect Slider Board VCC $\rightarrow$ ESP32-S3 3.3V
- GND: Connect Slider Board GND $\rightarrow$ ESP32-S3 GND
- Data Out: Connect Slider DATA $\rightarrow$ ESP32-S3 GPIO4 (or any available GPIO)

## ESP32-S3 Measurement Implementation

There are two primary ways to decode the pulse width on the ESP32-S3

Method 1: GPIO Interrupts with esp_timer_get_time() (Easiest)

This method captures exact microsecond timestamps on every edge transition. 
It works well for standard pulse width measurement without heavy resource overhead.

However, it is a software method, meaning more overhead and slower execution. Code below is an example for reference.

``` C++
#include <Arduino.h>

#define SLIDER_PIN 4

volatile uint32_t riseTime = 0;
volatile uint32_t highPulseUs = 0;
volatile uint32_t totalPeriodUs = 0;
volatile bool freshData = false;

void IRAM_ATTR handleSliderEdge() {
    uint32_t now = esp_timer_get_time(); // Microseconds since boot
    if (digitalRead(SLIDER_PIN) == HIGH) {
        totalPeriodUs = now - riseTime;
        riseTime = now;
    } else {
        highPulseUs = now - riseTime;
        freshData = true;
    }
}

void setup() {
    Serial.begin(115200);
    pinMode(SLIDER_PIN, INPUT_PULLDOWN);
    attachInterrupt(digitalPinToInterrupt(SLIDER_PIN), handleSliderEdge, CHANGE);
}

void loop() {
    if (freshData) {
        freshData = false;

        uint32_t high_us = highPulseUs;
        uint32_t period_us = totalPeriodUs;

        if (period_us > 0) {
            float frequencyHz = 1000000.0f / period_us;
            float dutyCycle = ((float)high_us / period_us) * 100.0f;

            Serial.printf("High Time: %4d us | Period: %4d us | Freq: %6.1f Hz | Duty: %4.1f%%\n", 
                          high_us, period_us, frequencyHz, dutyCycle);
        }
    }
    delay(20); // Throttle serial output
}
```

Method 2: Hardware monitoring - low cpu overheads and more accurate!

- RMT Peripheral. If you are using ESP-IDF or want a zero-CPU-overhead background reader, use the ESP32-S3 RMT (Remote Control) hardware receiver. There may be conflicts, and we only had success trying this with ESP-IDF 5.x - which in turn caused issues with FastLED and in the end we couldn't use it.
. MCPWM pulse width monitoring. Another hardware method of monitoring incoming signal, and we had success using it along with FastLED, but required ESP-IDF 4.x to be used (which in turn FastLED was happier with).

We currently use the MCPWM method, with a little bit of smoothing.

Mapping definitions for relevant duty cycle of selected button to how we want to use it is part of the ControllerConfig.cpp as VitualPulseInputs.