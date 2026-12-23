# Awesome Gamepad Tools [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of browser-based gamepad testers, stick drift and deadzone calibration utilities, controller remappers, drivers, latency measurement tools, and W3C Gamepad API resources for PS5 DualSense, Xbox, Nintendo Switch, and PC controllers.

## Contents

- [Browser-Based Gamepad Testers](#browser-based-gamepad-testers)
- [Stick Drift & Hardware Calibration](#stick-drift--hardware-calibration)
- [Desktop Diagnostics & Polling Rate](#desktop-diagnostics--polling-rate)
- [Controller Remappers & Drivers](#controller-remappers--drivers)
- [W3C Gamepad API & Developer Libraries](#w3c-gamepad-api--developer-libraries)
- [Buying & Repair Guides](#buying--repair-guides)

---

## Browser-Based Gamepad Testers

- **[PadCheck.io](https://padcheck.io/)** — Free, 100% local browser gamepad tester with dedicated Pass / Warn / Fail diagnostics for [stick drift](https://padcheck.io/stick-drift-test), [deadzone & circularity](https://padcheck.io/deadzone-test), [buttons & triggers](https://padcheck.io/button-test), [rumble motors](https://padcheck.io/vibration-test), and [polling rate](https://padcheck.io/polling-rate-test). Supports PS5 DualSense, Xbox, Switch Pro, iPhone/iPad Safari, and Android Chrome.
- **[Hardware Tester Gamepad](https://hardwaretester.com/gamepad)** — Classic minimalist W3C Gamepad API viewer showing live axis values, circularity error percentages, and button states.
- **[DualShock / DualSense Calibration GUI](https://dualshock-tools.github.io/)** — WebHID-based browser calibration tool for permanently adjusting stick center and range on PlayStation DualShock 4 and DualSense controllers.
- **[Gamepad Viewer](https://gamepadviewer.com/)** — Customizable controller input overlay designed for OBS and livestreaming.
- **[Sensorial](https://sensorial-web-jet.vercel.app/)** — Free 3D playground for the PS5 DualSense over WebHID (Chrome or Edge, USB-C): buttons, sticks, adaptive triggers, haptics, touchpad and gyro.

## Stick Drift & Hardware Calibration

- **[PadCheck Stick Drift Test](https://padcheck.io/stick-drift-test)** — Measure resting X/Y offset on both thumbsticks with clear Pass / Warn / Fail warranty thresholds.
- **[PadCheck Deadzone & Circularity Test](https://padcheck.io/deadzone-test)** — Inspect inner deadzone and outer-ring circularity accuracy for competitive FPS tuning.
- **[DualSense Edge / DS4 WebHID Calibrator](https://github.com/dualshock-tools/dualshock-tools.github.io)** — Open-source WebHID utility to recalibrate PlayStation analog modules directly from Chrome or Edge.
- **[Joy-Con Toolkit](https://github.com/CTCaer/jc_toolkit)** — Utility for Nintendo Switch Joy-Con and Pro Controller colors, calibration inspection, and diagnostics.

## Desktop Diagnostics & Polling Rate

- **[MultiPadTester](https://github.com/nefarius/MultiPadTester)** — Self-contained Windows tool polling XInput, Raw Input, DirectInput, HIDAPI, and GameInput side-by-side in real time.
- **[Polling (Gamepadla)](https://github.com/cakama3a/Polling)** — Cross-platform controller polling rate and stick latency testing utility.
- **[hidusbf](https://github.com/LordOfMice/hidusbf)** — Windows USB polling rate driver utility widely used for testing and overclocking wired USB gamepads.
- **[SDL2 Gamepad Tool](https://generalarcade.com/gamepadtool/)** — Generate and test SDL2 GameController mapping strings across Windows, macOS, and Linux.
- **[AntiMicroX](https://github.com/AntiMicroX/antimicrox)** — Cross-platform graphical app for inspecting gamepad inputs and mapping buttons/axes to keyboard and mouse actions.

## Controller Remappers & Drivers

- **[DS4Windows](https://github.com/Ryochan7/DS4Windows)** — Popular Windows utility for using PlayStation DualShock 4, DualSense, Switch Pro, and Joy-Con controllers as emulated Xbox 360/DS4 pads.
- **[ViGEmBus](https://github.com/nefarius/ViGEmBus)** — Windows kernel-mode virtual gamepad emulation driver powering DS4Windows and other remappers.
- **[BetterJoy](https://github.com/Davidobot/BetterJoy)** — Use Nintendo Switch Pro Controller, Joy-Con, and SNES controllers with Cemu and Windows PC games.
- **[JoyShockMapper](https://github.com/Electronicks/JoyShockMapper)** — Open-source gyro aiming and flick-stick remapper for PlayStation and Nintendo controllers.
- **[x360ce](https://github.com/x360ce/x360ce)** — Xbox 360 Controller Emulator mapping legacy DirectInput gamepads to XInput.
- **[xone](https://github.com/medusalix/xone)** — Linux kernel driver for Xbox One and Xbox Series X|S accessories.

## W3C Gamepad API & Developer Libraries

- **[MDN Web Docs: Gamepad API](https://developer.mozilla.org/en-US/docs/Web/API/Gamepad_API)** — Complete reference for `navigator.getGamepads()`, button states, axes, and haptic actuators in modern browsers.
- **[W3C Gamepad Specification](https://w3c.github.io/gamepad/)** — Official W3C standard defining browser gamepad interfaces and standard gamepad button layouts.
- **[SDL_GameControllerDB](https://github.com/mdqinc/SDL_GameControllerDB)** — Community-maintained database of thousands of game controller mappings for SDL2/SDL3.
- **[gilrs](https://gitlab.com/gilrs-project/gilrs)** — Game Input Library for Rust supporting Linux, Windows, macOS, and WASM.
- **[gamecontrollerdb](https://github.com/libsdl-org/SDL)** — Upstream Simple DirectMedia Layer controller subsystem and HIDAPI drivers.

## Buying & Repair Guides

- **[Used Controller Buying Checklist](https://padcheck.io/guides/check-used-controller-before-buying)** — Step-by-step hardware inspection routine before buying a second-hand PS5, Xbox, or Switch controller.
- **[How Much Stick Drift Is Normal?](https://padcheck.io/guides/how-much-stick-drift-is-normal)** — Reference resting-axis tolerances for potentiometer vs. Hall-effect / TMR thumbsticks.
- **[Controller Not Detected Troubleshooting](https://padcheck.io/guides/controller-not-detected)** — Fix USB charge-only cables, Bluetooth pairing issues, and browser Gamepad API wake-up behavior.
- **[How to Test Any Gamepad Online (Full Walkthrough)](https://indie-web-tools.blogspot.com/2026/12/online-gamepad-tester-stick-drift.html)** — Practical guide covering stick drift, deadzones, triggers, rumble motors, and polling rate.
- **[iFixit Game Controller Repair Guides](https://www.ifixit.com/Device/Game_Controller)** — Teardown and analog module replacement guides for DualSense, Xbox, and Switch Pro controllers.

---

## Contributing

Contributions are welcome! Please open a Pull Request with a clear, concise description and make sure the tool is actively maintained and relevant to controller testing, calibration, or gamepad development.
