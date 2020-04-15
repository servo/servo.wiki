### Set up the required build pieces
1. Install [Python 2](https://www.python.org/downloads/release/python-2716/) and [Python 3](https://www.python.org/downloads/release/python-374/)
1. Set the `PYTHON3` environment variable to point to a python3 executable.
1. Install [Windows 10 SDK, version 1809 (10.0.17763.0)](https://developer.microsoft.com/en-us/windows/downloads/sdk-archive) and Visual Studio 2019
1. (optional) Install the [HoloLens 2 emulator](https://docs.microsoft.com/en-us/windows/mixed-reality/using-the-hololens-emulator)
1. Open `support/hololens/ServoApp.sln` in Visual Studio 2019
1. click on _restore nugets packages_ under the context menu of "Solution" (in the right panel). This will automatically download Angle which comes with libEGL.dll, necessary to build servo.
1. Start a build of the Visual Studio project - this is expected to fail, but it ensures that the ANGLE libraries are set up correctly for later.
1. Activate [Developer Mode](https://docs.microsoft.com/en-us/windows/uwp/get-started/enable-your-device-for-development?OCID=WinClient_Ver1703_Settings_DevMode) (Settings -> For developers -> Developer mode) if it is not already active.

### Make a debug build
1. Open a terminal to the root of the Servo repository.
1. `mach build -d --uwp`
1. When the build is complete, select the "Debug" and "x64" build configurations in Visual Studio.
1. Press the "> Local Machine" button to build and launch the UWP app.

### Make a release build
1. Open a terminal to the root of the Servo repository.
1. `mach build -r --uwp`
1. When the build is complete, select the "Release" and "x64" build configurations in Visual Studio.
1. Press the "> Local Machine" button to build and launch the UWP app.

### Make a Windows arm64 build
1. Open a terminal to the root of the Servo repository.
1. run `set PKG_CONFIG_ALLOW_CROSS=1`
1. `python mach build -r --uwp --win-arm64`
1. When the build is complete, select the "Release" and "ARM64" build configuration in Visual Studio.
1. Press the "> Remote machine" button to build and then launch the UWP app on a remote device.

### Make a build with a debug version of ANGLE for investigating GL issues
1. Open the NuGet Package manager, select "Include prereleases", and select the appropriate -debug package of ANGLE.WindowsStore.Servo:
![NuGet Package Manager](https://user-images.githubusercontent.com/403333/75180951-d0a13b80-5702-11ea-846e-babb3cf70f8d.png)
1. Configure Visual Studio to allow code other than Just My Code to be debugged:
![Debug Options](https://user-images.githubusercontent.com/403333/75180084-16f59b00-5701-11ea-90ac-7089aef1b51a.png)
1. Start a debugging session, open the Modules window (Debug | Windows | Modules), find the entry for libEGL, and select "Load Symbols":
![Debug Modules Window](https://user-images.githubusercontent.com/403333/75180392-ba46b000-5701-11ea-9944-7c514f1542a4.png)
1. The symbols can be found in the folder `packages\ANGLE.WindowsStore.Servo.VERSION\bin\UAP\ARCH`, and the source (for step debugging) can be found in `packages\ANGLE.WindowsStore.Servo.VERSION\src`.

See [Publishing a new Nuget ANGLE version](https://github.com/servo/servo/wiki/Publishing-a-new-ANGLE-NuGet-version) for how the nuget debug package is created.
