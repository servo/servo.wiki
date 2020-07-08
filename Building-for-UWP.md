### Set up the required build pieces
1. Install [Python 2](https://www.python.org/downloads/release/python-2716/) and [Python 3](https://www.python.org/downloads/release/python-374/)
1. Set up virtualenv for Python 2 by running `path\to\python2.exe -m pip install virtualenv`
1. Set the `PYTHON3` environment variable to point to a python3 executable.
1. Install [Windows 10 SDK, version 1809 (10.0.17763.0)](https://developer.microsoft.com/en-us/windows/downloads/sdk-archive) and Visual Studio 2019
1. from a powershell terminal with administrator privileges, run [this command](https://github.com/servo/taskcluster-config/blob/818d3db243c886185c1744aade4d4323bfbb27b3/config/windows-first-boot.ps1#L16) followed by [these commands](https://github.com/servo/taskcluster-config/blob/818d3db243c886185c1744aade4d4323bfbb27b3/config/windows-first-boot.ps1#L76-L94) to install the required components for building FxR
1. (optional) Install the [HoloLens 2 emulator](https://docs.microsoft.com/en-us/windows/mixed-reality/using-the-hololens-emulator)
1. Open `support/hololens/ServoApp.sln` in Visual Studio 2019
1. Activate [Developer Mode](https://docs.microsoft.com/en-us/windows/uwp/get-started/enable-your-device-for-development?OCID=WinClient_Ver1703_Settings_DevMode) (Settings -> For developers -> Developer mode) if it is not already active.

### (Option 1) Make a debug desktop build
1. Open a terminal to the root of the Servo repository.
1. `path\to\python2.exe mach build -d --uwp`
1. When the build is complete, select the "Debug" and "x64" build configurations in Visual Studio.
1. Press the "> Local Machine" button to build and launch the UWP app.

### (Option 2) Make a release desktop build
1. Open a terminal to the root of the Servo repository.
1. `path\to\python2.exe mach build -r --uwp`
1. When the build is complete, select the "Release" and "x64" build configurations in Visual Studio.
1. Press the "> Local Machine" button to build and launch the UWP app.

### (Option 3) Make a release arm64 build for HoloLens 2
1. Open a terminal to the root of the Servo repository.
1. `path\to\python2.exe mach build -r --uwp --win-arm64`
1. When the build is complete, select the "Release" and "ARM64" build configuration in Visual Studio.
1. Press the "> Device" button to build and then launch the UWP app on a connected device.

### (Sidebar) Make a build with a debug version of ANGLE for investigating GL issues
1. Open the NuGet Package manager, select "Include prereleases", and select the appropriate -debug package of ANGLE.WindowsStore.Servo:
![NuGet Package Manager](https://user-images.githubusercontent.com/403333/75180951-d0a13b80-5702-11ea-846e-babb3cf70f8d.png)
1. Configure Visual Studio to allow code other than Just My Code to be debugged:
![Debug Options](https://user-images.githubusercontent.com/403333/75180084-16f59b00-5701-11ea-90ac-7089aef1b51a.png)
1. Start a debugging session, open the Modules window (Debug | Windows | Modules), find the entry for libEGL, and select "Load Symbols":
![Debug Modules Window](https://user-images.githubusercontent.com/403333/75180392-ba46b000-5701-11ea-9944-7c514f1542a4.png)
1. The symbols can be found in the folder `packages\ANGLE.WindowsStore.Servo.VERSION\bin\UAP\ARCH`, and the source (for step debugging) can be found in `packages\ANGLE.WindowsStore.Servo.VERSION\src`.

See [Publishing a new Nuget ANGLE version](https://github.com/servo/servo/wiki/Publishing-a-new-ANGLE-NuGet-version) for how the nuget debug package is created.
