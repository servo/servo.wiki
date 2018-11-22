These steps assume the use of [Android Studio](https://developer.android.com/studio/).

# Making a Servo-enabled Firefox Reality build using Servo nightly builds
1. clone https://github.com/MozillaReality/FirefoxReality/, checkout the upstream `servo` branch
1. follow [these steps](https://github.com/MozillaReality/FirefoxReality/#experimental-servo-support)
1. modify [this line](https://github.com/MozillaReality/FirefoxReality/blob/e92f5a311fcd68506042b8b10f4e97451de2a96c/servo/build.gradle#L50) to use the desired nightly version
1. follow the appropriate [build steps](https://github.com/MozillaReality/FirefoxReality/#setup-instructions) for the target platform

# Making a Servo-enabled Firefox Reality build using a local Servo build
1. clone https://github.com/MozillaReality/FirefoxReality/, checkout the upstream `servo` branch
1. build Servo for android (`./mach build --android` (`-r` if you want to test Servo's performance))
1. follow [these steps](https://github.com/MozillaReality/FirefoxReality/#experimental-servo-support), but in place of `enableServo=1`, add `servoViewLocal=<path/to/servo>/target/armv7-linux-androideabi/release/servoview.aar` (where <path/to/servo> is an absolute path to your servo working directory), and replace `release` with `debug` as appropriate
1. follow the appropriate [build steps](https://github.com/MozillaReality/FirefoxReality/#setup-instructions) for the target platform
1. choose the `Build APK` menu option to start the build


If you wish to have WebVR support, flip the `dom.webvr.enabled` pref, and build servo with `./mach build --android --features googlevr` or `--features oculusvr`. Once the build completes, run `./mach package --android -f googlevr` or `-f oculusvr`

# Installing and running a local Firefox Reality build

1. choose the `Build APK` menu option to start the build
1. run `adb install -r <path/to/FirefoxReality>/app/build/outputs/apk/[flavor]/debug/*.apk` (where `[flavor]` is likely one of `oculusvrServoArm` or `googlevrServoArm` based on the build flavor selected for the target platform)
1. run `adb shell am start -a android.intent.action.VIEW -d "[URL]" org.mozilla.vrbrowser/org.mozilla.vrbrowser.VRBrowserActivity` to launch with a particular `[URL]` value as the home page; this will launch using the gecko backend, so be sure to switch to Servo mode in the app before testing Servo behaviour.

# Testing new Servo changes

1. edit Servo files
1. run `./mach build --android`
1. rebuild Firefox Reality
1. reinstall Firefox Reality
1. launch Firefox Reality