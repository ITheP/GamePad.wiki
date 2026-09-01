# Battery information

🔋 Battery readings during development

Taken from Olimex ESP32-S3-DevKit-Lipo Development Board with built in battery monitoring + USB charging.

Battery used was a 3.7v 3000mah with built in protection board. Read that protection board can often limit power to 3.7. Experience with other LIPO batteries has them showing around 4.2v fully charged.

Battery reading is accurate when not charging. When charging, the reading given is actually the charge voltage. No real easy way of compensating - can do something like take off 0.08-0.15v off the reading when charging to get the effective battery voltage but it's still likely to be wrong.

Documentation gave power divider ratios to work out voltage on pin. When trying these, found the voltage to be inaccurate. Found it easier just to grab a multimeter, take some readings measuring the power directly myself against some pin readings and just use that to map to the battery range and give a voltage/battery estimate.

|State|Battery Voltage|Raw Voltage|Powered By Battery|Powered By USB|Is Charging|
|-|-|-|-|-|-|
|USB Plugged In|3.565v|1995|❌|✅|✅|
|Unplugged|3.504|1846|✅|❌|❌|

# Battery Issues

During testing on an ESP32-S3 with DIY LIPO battery handling and a Buck Module.

Devices suffered from random occasional restarts and/or reboot cycles which was tracked down to when `bleGamepad.begin(&bleGamepadConfig);` code executed. i.e. crashes when bluetooth starts to be used.

Reading up, BLE/WiFi spikes can be as high as 350mA, and the 3.3v rail can sag down to 2.8-3.0v - even battery measuring 3.6v was dropping out. No crash log was being generated and no brownout reset was happening. Best described as a silent reboot.

Advice given is to add a 100-470uF electrolytic/tantalum capacitor on the 3.3v rail and both a 1uF and a 0.1uF ceramic capacitor close to the ESP32-S3. They can of course be squished together but distance isn't as important for the large electrolytic.

Didn't help, and in fact introduced some weird stuff with the ESP32-S3. There was more success putting capacitors on the power input of the Buck Module the battery was going through to power the ESP32-S3. Suspect the buck module wasn't up to the job. Was rated for 600ma, which should be almost twice what the ESP32-S3 should draw, but - you know how it goes sometimes.

Also tried running device off a desktop PSU with voltage and current monitoring in place of battery - still reset.

- [Brownout Info](https://embeddedprep.com/esp32-brownout-tutorials/)
