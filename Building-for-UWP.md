To set up the required build pieces:
1. Follow the [instructions](https://github.com/servo/servo/#on-windows-msvc) for setting up a Windows Servo build.
1. Set the `PYTHON3` environment variable to point to a python3 executable.
1. Install [Windows 10 SDK, version 1809 (10.0.17763.0)](https://developer.microsoft.com/en-us/windows/downloads/sdk-archive)
1. (optional) Install the [HoloLens 2 emulator](https://docs.microsoft.com/en-us/windows/mixed-reality/using-the-hololens-emulator)
1. Open `support/hololens/ServoApp.sln` in Visual Studio 2017
1. click on _restore nugets packages_ under the context menu of "Solution" (in the right panel). This will automatically download Angle which comes with libEGL.dll, necessary to build servo.
1. Start a build of the Visual Studio project - this is expected to fail, but it ensures that the ANGLE libraries are set up correctly for later.
1. Activate [Developer Mode](https://docs.microsoft.com/en-us/windows/uwp/get-started/enable-your-device-for-development?OCID=WinClient_Ver1703_Settings_DevMode) (Settings -> For developers -> Developer mode) if it is not already active.

To make a debug build:
1. Open a terminal to the root of the Servo repository.
1. `mach build -d --uwp`
1. When the build is complete, select the "Debug" and "x64" build configurations in Visual Studio.
1. Press the "> Local Machine" button to build and launch the UWP app.

To make a release build:
1. Open a terminal to the root of the Servo repository.
1. `mach build -r --uwp`
1. When the build is complete, select the "Release" and "x64" build configurations in Visual Studio.
1. Press the "> Local Machine" button to build and launch the UWP app.

To make a Windows arm64 build:
1. Open a terminal to the root of the Servo repository.
1. run `set PKG_CONFIG_ALLOW_CROSS=1`
1. `python mach build -r --uwp --win-arm64`
1. When the build is complete, select the "Release" and "ARM64" build configuration in Visual Studio.
1. Press the "> Remote machine" button to build and then launch the UWP app on a remote device.

To make a build with a debug version of ANGLE for investigating GL issues:
1. Follow https://github.com/servo/servo/wiki/Publishing-a-new-ANGLE-NuGet-version without publishing any new package
1. Make Debug releases by changing the appropriate flags in the gn setup
1. Remove the ANGLE nuget package that's current installed for Servo, and add a new package location which points at the local ANGLE source directory.
1. Install the new package from the local package location.