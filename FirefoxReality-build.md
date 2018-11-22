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