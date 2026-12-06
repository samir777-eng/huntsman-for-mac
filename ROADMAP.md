# Roadmap: huntsman-mac
priority: 2

## Objectives
- Tune a Razer Huntsman V3 Pro fully from a Mac (actuation, Rapid Trigger, Snap Tap, lighting) with no Synapse, Windows or virtual machine.
- Keep lighting effects running in the background after the app is closed, from a menu bar service.
- Anyone can install it in a few clicks: a Mac installer and a Windows installer on every release.
- Grow to the other Huntsman models once testers confirm them, as a public open-source project people can find.

## Phase: First open-source release   [done]
- [x] v0.1.0: Huntsman for Mac, first open-source version (2026-11-17)
- [x] v0.2.0: Lighting Studio and background lighting service (2026-11-17)
- [x] README and CHANGELOG show what was checked on hardware (2026-11-17, #1)

## Phase: More models and public presence   [done]
- [x] v0.3.0: six more Huntsman models (experimental), key tester in Actuation, new README (2026-11-18, #2)
- [x] GitHub social preview image (2026-11-18, #3)
- [x] GitHub Pages landing page (2026-11-18, #4)

## Phase: Windows build and live key tester   [done]
- [x] v0.4.0: Windows build, V2 Analog actuation, UX audit fixes (2026-11-22, #6)   [L]
- [x] v0.4.1: live key tester (2026-11-23, #7)
- [x] v0.4.2: ⌘ ends live view, live-view hardware results (2026-11-24, #9)

## Phase: Installers   [done]
- [x] v0.5.0: Mac .pkg installer with a self-contained app (2026-11-24, #11)   [L]
- [x] v0.6.0: Windows installer wizard with WebView2 auto-install (2026-11-24, #13)   [L]
- [x] Download link in the README's top links (2026-11-24, #15)   [S]

## Phase: Real-world verification   [now]
- [ ] Windows installer and app on a real PC with a Huntsman (wizard, SmartScreen, WebView2 install, upgrade, uninstall)   [L] [blocked: Samir]
- [ ] Gatekeeper Open Anyway route for the pkg
- [ ] macOS permission names for the lighting service (Microphone, Input Monitoring)
- [ ] Lighting restore at logout and shutdown, KeepAlive restart after a crash
- [ ] Smart lighting over a long session (sleep, lock) and system-audio input

## Phase: Trusted Mac installer   [next]
- [ ] Enrol in the Apple Developer Program ($99/yr)   [blocked: Samir]
- [ ] Sign the pkg with a Developer ID and notarize it in the Mac build
- [ ] Docs drop the Gatekeeper workaround

## Phase: Experimental models to verified
- [ ] Collect tester reports for the six experimental models
- [ ] Promote confirmed models to verified and fix their LED maps
- [ ] Confirm V2 Analog actuation on real hardware
