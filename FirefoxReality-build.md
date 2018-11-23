These steps assume the use of [Android Studio](https://developer.android.com/studio/). If you don't want to install Android Studio, command line instructions are also provided.

## Making a Servo-enabled Firefox Reality build using Servo nightly builds

1. clone https://github.com/MozillaReality/FirefoxReality/, checkout the upstream `servo` branch
1. follow [these steps](https://github.com/MozillaReality/FirefoxReality/#experimental-servo-support)
1. modify [this line](https://github.com/MozillaReality/FirefoxReality/blob/e92f5a311fcd68506042b8b10f4e97451de2a96c/servo/build.gradle#L50) to use the desired nightly version
1. select your flavor (oculus or googlevr) in the "Build Variants" panel (docked at the bottom left of Android Studio) 
1. follow the appropriate [build steps](https://github.com/MozillaReality/FirefoxReality/#setup-instructions) for the target platform

## Making a Servo-enabled Firefox Reality build using a local Servo build

Follow the above steps, and add to the `user.properties` file: `servoViewLocal=<path/to/servo>/target/armv7-linux-androideabi/release/servoview.aar` (where <path/to/servo> is an absolute path to your servo working directory), and replace `release` with `debug` as appropriate

If you wish to have WebVR support, flip the `dom.webvr.enabled` pref, and build servo with `./mach build --android --features googlevr` or `--features oculusvr`. Once the build completes, run `./mach package --android -f googlevr` or `-f oculusvr`

## Installing and running a local Firefox Reality build

Pressing the Android Studio "Play" button will build, install and run the apk. But if you want to open a specific URL or only use the command line, you can do (without Android Studio):

1. Build and install the APK: `./gradlew --no-daemon assembleGooglevrArmDebug installGooglevrArmDebug` (change `Google` to `Oculus` and `Debug` to `Release` when necessary)
1. run `adb shell am force-stop org.mozilla.vrbrowser && adb shell am start -a android.intent.action.VIEW -d "[URL]" org.mozilla.vrbrowser/org.mozilla.vrbrowser.VRBrowserActivity` to launch with a particular `[URL]` value as the home page.

## Switching from Gecko to Servo.

Firefox Reality will launch using the gecko backend, so be sure to switch to Servo mode in the app before testing Servo behaviour. To do so, in Firefox Reality, go the Developer Options panel in the Settings, and toggle the Servo option (it's persistent across sessions). Then a new button will be added to the navigation bar. Clicking that button will reload the current page with Servo. **The Servo button will only show up for whitelisted urls. You can change the whitelist [here](https://github.com/MozillaReality/FirefoxReality/blob/2824710e5d086a410710996f2231b3ec06ed3c72/servo/src/main/res/values/servo_white_list.xml).**

## Testing new Servo changes

1. edit Servo files
1. run `./mach build --android`
1. rebuild Firefox Reality
1. reinstall Firefox Reality
1. launch Firefox Reality