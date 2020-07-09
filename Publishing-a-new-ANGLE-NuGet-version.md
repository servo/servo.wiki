1. Clone https://github.com/servo/ms-angle/ and checkout the most recent `servo-master-YYYY-MM-DD` branch
1. Rebase against a particular revision of https://github.com/google/angle/, run `gclient sync`
1. Based on https://chromium.googlesource.com/angle/angle/+/master/doc/DevSetup.md:
1. `gn args out/Release-x64` [1]
1. 1. `gn args out/Release-x86` [2]
1. `gn args out/Release-arm64` [3]
1. `gn args out/Debug-x64` [1] but with `is_debug = true`
1. `gn args out/Debug-x86` [2] but with `is_debug = true`
1. `gn args out/Debug-arm64` [2] but with `is_debug = true`
1. `autoninja -C out/Release-x64`
1. `autoninja -C out/Release-x86`
1. `autoninja -C out/Release-arm64`
1. `autoninja -C out/Debug-x64`
1. `autoninja -C out/Debug-x86`
1. `autoninja -C out/Debug-arm64`
1. Increment the version number in `nuget/angle.nuspec`
1. `nuget pack nuget/angle.nuspec -Properties Configuration=Release`
1. `nuget pack nuget/angle.nuspec -Properties Configuration=Debug -Suffix debug`
1. Upload the resulting packages to https://www.nuget.org/packages/manage/upload
1. Push to a new `servo-master-YYYY-MM-DD` branch

---

[1]

```
target_os = "winuwp"
is_debug = false
is_clang = false
```

[2]

```
target_os = "winuwp"
target_cpu = "x86"
is_clang = false
is_debug = false
```

[3]

```
target_os = "winuwp"
target_cpu = "arm64"
is_clang = false
is_debug = false
```
