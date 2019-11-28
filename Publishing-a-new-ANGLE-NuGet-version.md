1. Clone https://github.com/servo/ms-angle/ and checkout the `servo-nuget` branch
1. Rebase against a particular revision of https://github.com/google/angle/, run `gclient sync` on the unmodified upstream HEAD commit before rebasing
1. Based on https://chromium.googlesource.com/angle/angle/+/master/doc/DevSetup.md:
1. `gn args out/Release-x64` [1]
1. `gn args out/Release-arm64` [2]
1. `autoninja -C out/Release-x64`
1. `autoninja -C out/Release-arm64`
1. Increment the version number in `nuget/angle.nuspec`
1. `nuget pack nuget/angle.nuspec`
1. Upload the resulting package to https://www.nuget.org/packages/manage/upload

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
target_cpu = "arm64"
is_clang = false
is_debug = false
```