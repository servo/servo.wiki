1. download the appropriate win64 exe from http://releases.llvm.org/download.html
1. obtain the installed directories (use The Unarchiver on macOS)
1. find the directory that contains `bin`, `include`, `lib`, `libexec`, `share`
1. make a new directory named `llvm-[version]` and move the directories into it
1. `zip -r llvm-[version].zip llvm-[version]`
1. `s3put -b servo-deps-2 --prefix $(pwd) --key_prefix msvc-deps/  --grant public-read llvm-[version].zip` (requires the `boto` pip package)
1. update [this line](https://github.com/servo/servo/blob/b49e74b1f277587b4899fb8feea6bb50d3a41312/python/servo/packages.py#L7) to reflect the new version