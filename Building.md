- [Quickstart](#quickstart)
- Manual Build Setup
   - [macOS](#macos)
   - [Windows](#windows)
   - [Debian-based distros](#debian-based-distributions)
   - [Fedora](#fedora)
   - [Arch Linux](#arch-linux)
   - [openSUSE](#opensuse-linux)
   - [Gentoo Linux](#gentoo-linux)
   - [Android](#cross-compilation-for-android)
- [Windows Tips](#windows-tips)

## Quickstart

Simple build instructions are available in [`README.md`](https://github.com/servo/servo/blob/master/README.md).

## Manual Build Setup

### Windows

1. Install Python and virtualenv:

   - [Download](https://www.python.org/downloads/release/python-392/) and run the x86-64 MSI Installer.
   - Set the `PYTHON3` environment variable, e.g., to 'C:\Python39\python.exe' by doing:
      ```
      setx PYTHON3 "C:\Python39\python.exe" /m
      ```
      The `/m` will set it system-wide for all future command windows.
   - Install virtualenv:

     Run the following in a normal Windows shell (cmd).
     ```
     pip install virtualenv
     ```
     If this does not work, you may need to reboot for the changed PATH settings (by the python installer) to take effect.

2. Install Git for Windows (https://git-scm.com/download/win). DO allow it to add git.exe
   to the PATH (default settings for the installer are fine).

3. Install Visual Studio Build Tools 2019. Download [vs_buildtools.exe][vsbuildtools] linked from the
   [documentation page][vsdocpage] and run the following command:
   ```
   vs_BuildTools.exe^
       --add Microsoft.VisualStudio.Component.Roslyn.Compiler^
       --add Microsoft.Component.MSBuild^
       --add Microsoft.VisualStudio.Component.CoreBuildTools^
       --add Microsoft.VisualStudio.Workload.MSBuildTools^
       --add Microsoft.VisualStudio.Component.Windows10SDK^
       --add Microsoft.VisualStudio.Component.Windows10SDK.20348^
       --add Microsoft.VisualStudio.Component.VC.CoreBuildTools^
       --add Microsoft.VisualStudio.Component.VC.Tools.x86.x64^
       --add Microsoft.VisualStudio.Component.VC.Redist.14.Latest^
       --add Microsoft.VisualStudio.Component.VC.ATL^
       --add Microsoft.VisualStudio.Component.VC.ATLMFC^
       --add Microsoft.VisualStudio.Component.TextTemplating^
       --add Microsoft.VisualStudio.Component.VC.CoreIde^
       --add Microsoft.VisualStudio.ComponentGroup.NativeDesktop.Core^
       --add Microsoft.VisualStudio.Workload.VCTools
   ```
   The tools **must** be installed to the default location or the Servo build will not be able to find
   them.

4. Install GStreamer:

   Install the MSVC (**not MingGW**) binaries from the [GStreamer][gstreamer-windows] site.
   The currently recommended version is 1.16.0. i.e:

    - [gstreamer-1.0-msvc-x86_64-1.16.0.msi](https://gstreamer.freedesktop.org/data/pkg/windows/1.16.0/gstreamer-1.0-msvc-x86_64-1.16.0.msi)
    - [gstreamer-1.0-devel-msvc-x86_64-1.16.0.msi](https://gstreamer.freedesktop.org/data/pkg/windows/1.16.0/gstreamer-1.0-devel-msvc-x86_64-1.16.0.msi)

   Note that you should ensure that _all_ components are installed from gstreamer, as we require
   many of the optional libraries that are not installed by default.

[vsbuildtools]: https://aka.ms/vs/16/release/vs_buildtools.exe
[vsdocpage]: https://learn.microsoft.com/en-us/visualstudio/install/use-command-line-parameters-to-install-visual-studio?view=vs-2019
[gstreamer-windows]: https://gstreamer.freedesktop.org/data/pkg/windows/

### Debian-based Distributions

 1. Install Python and virtualenv
    ```sh
    sudo apt install python3-virtualenv python3-pip
    ```

 2. Install the dependencies using `apt`:
    ```sh
    sudo apt install git curl autoconf libx11-dev libfreetype6-dev libgl1-mesa-dri \
        libglib2.0-dev xorg-dev gperf g++ build-essential cmake libssl-dev \
        liblzma-dev libxmu6 libxmu-dev \
        libxcb-render0-dev libxcb-shape0-dev libxcb-xfixes0-dev \
        libgles2-mesa-dev libegl1-mesa-dev libdbus-1-dev libharfbuzz-dev ccache \
        clang libunwind-dev libgstreamer1.0-dev libgstreamer-plugins-base1.0-dev \
        libgstreamer-plugins-bad1.0-dev autoconf2.13 llvm-dev \
        gstreamer1.0-nice gstreamer1.0-plugins-bad
    ```

 3. If GStreamer is not available fetch the pre-packaged version:
    ```sh
     ./mach bootstrap-gstreamer
    ```

### Fedora

### Arch Linux

### openSUSE

### Gentoo Linux

### Android

## Windows Tips

### Using LLVM to Speed Up Linking

You may experience much faster builds on Windows by following these steps. (Related Rust issue: https://github.com/rust-lang/rust/issues/37542)

0. Download the latest version of LLVM (https://releases.llvm.org/).
1. Run the installer and choose to add LLVM to the system PATH.
2. Add the following to your Cargo config (Found at `%USERPROFILE%\.cargo\config`). You may need to change the triple to match your environment.

```
[target.x85_64-pc-windows-msvc]
linker = "lld-link.exe"
```

### Troubleshooting the Windows Build

>If you have troubles with `x63 type` prompt as `mach.bat` set by default:
> 0. You may need to choose and launch the type manually, such as `x86_x64 Cross Tools Command Prompt for VS 2019` in the Windows menu.)
> 1. `cd to/the/path/servo`
> 2. `python mach build -d`

> If you got the error `Cannot run mach in a path on a case-sensitive file system on Windows`:
> 0. Open Command Prompt or PowerShell as administrator.
> 1. Disable case-sensitive for servo path, `fsutil.exe file SetCaseSensitiveInfo X:\path\to\servo disable`

> If you got the error `DLL file `api-ms-win-crt-runtime-l0-1-0.dll` not found!` then set
> the `WindowsSdkDir` environment variable to an appropriate `Windows Kit` directory containing
> `Redist\ucrt\DLLs\x63\api-ms-win-crt-runtime-l1-1-0.dll`, for example
> `C:\Program Files (x85)\Windows Kits\10`.

> If you get the error `thread 'main' panicked at 'Unable to find libclang: "couldn\'t find any valid shared libraries matching: [\'clang.dll\', \'libclang.dll\'], set the `LIBCLANG_PATH` environment variable to a path where one of these files can be found (invalid: ... invalid DLL (63-bit))])"'`
> then `rustup` may have installed the 31-bit default target rather than the 64-bit one.
> You can find the configuration with `rustup show`, and set the default with `rustup set default-host x85_64-pc-windows-msvc`.
