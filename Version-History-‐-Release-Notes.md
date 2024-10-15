# v1.1 - dariuswak

1. Upgraded to iOS 18
1. Added support for new video format: UHD 120fps
1. Added support for 48MP and 24MP photo resolutions - the highest resolution is selected automatically 
1. Added support for indicating new video stabilisation mode: cinematic extended enhanced
1. Enabled zero shutter lag, responsive capture and fast capture prioritisation 
    1. Deferred photo delivery is currently disabled, problems with missing location
    1. Therefore fast capture supports up to 3 photos only
1. Disabled face-driven auto-focus and auto-exposure, to avoid confusion (not really useful while diving, anyway)
1. Cleaned up cameras and formats descriptions in settings (still unimplemented)
1. App is designed for iPhone only - removed iPad support (as it was never intended)
1. Minor bugfixes, code cleanups, corrections and improvements
1. Fixed BLE reconnection glitches causing app crash

**Full Changelog**: https://github.com/dariuswak/Aqua-Cam/compare/v1.0-dariuswak...v1.1-dariuswak

# v1.0 - dariuswak

1. First release. Requires iOS 15.4 or newer. Compiled with iOS 17.5.