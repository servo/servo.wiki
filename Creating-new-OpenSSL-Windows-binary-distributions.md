1. Install [vcpkg](https://docs.microsoft.com/en-us/cpp/build/vcpkg?view=vs-2017) on a machine with MSVC 2017 installed
1. Run `vcpkg install openssl-windows:x86-windows openssl-windows:x64-windows openssl-windows:arm64-windows`
1. Run `vcpkg export openssl-windows:x86-windows --zip`
1. Run `vcpkg export openssl-windows:x64-windows --zip`
1. Run `vcpkg export openssl-windows:arm64-windows --zip`
1. Combine the three exported zip files' contents into a new zip with top-level `x86-windows`, `x64-windows`, and `arm64-windows` directories
1. Upload the new combined zip file to the msvc-deps s3 bucket