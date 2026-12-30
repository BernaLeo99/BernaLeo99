<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./banner-light.svg">
  <img alt="LEO drawn as a circuit board that powers on. The display reads: embedded hardware and firmware. Then a capacitor burns out and it adds: fixed in rev B" src="./banner-light.svg" width="1200">
</picture>
 
I'm Leonardo. I design electronic boards and write the firmware that runs on them, which means I have nobody else to blame.
 
### Now building: Aria
 
An open source desk monitor for indoor air quality. It will measure CO2, tell you when to open a window, and report to Home Assistant over Bluetooth.
 
- **Hardware:** custom nRF52840 board in KiCad, Sensirion SCD40 CO2 sensor, secure element, soldered by hand
- **Firmware:** Zephyr RTOS, LVGL interface
- **Security:** MCUboot secure boot, signed updates over BLE with rollback, a written threat model
- **Quality:** unit tests with Ztest, CI on GitHub Actions
 
**Status, December 2026:** requirements and architecture. The list above is the plan, and there is no hardware yet. First comes a breadboard prototype on an ST dev kit, then rev A. The banner already knows about rev B.
