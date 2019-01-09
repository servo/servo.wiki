Servo Travis builds run on Ubuntu Trusty, which has [very old GStreamer packages](https://packages.ubuntu.com/trusty/libgstreamer1.0-0) (1.2, while we need at least 1.14), so we need to build a more modern version of these packages for this platform. To do so, the recommended process (on Linux) is the following:

* Create and start a Trusty [chroot](http://packaging.ubuntu.com/html/chroots.html)
```
sudo debootstrap trusty trusty
sudo chroot trusty
```
* Install dependencies
```
sudo apt-get install language-pack-en git build-essential make libssl-dev zlib1g-dev libbz2-dev libreadline-dev libsqlite3-dev wget curl llvm-3.4 libncurses5-dev libncursesw5-dev xz-utils tk-dev libffi-dev liblzma-dev unzip libogg-dev libvorbis-dev flex bison libglib2.0-dev
```
(language-pack-en is optional, but needed to silence some warnings)

* Install python 3.5 (via pyenv)
```
curl -L https://github.com/pyenv/pyenv-installer/raw/master/bin/pyenv-installer | bash
~/.pyenv/bin/pyenv install 3.5.0
```

* Install meson
```
~/.pyenv/versions/3.5.0/bin/pip3 install --user meson
export PATH=$PATH:~/.local/bin
```

* Install ninja
```
cd /usr/local/bin
wget https://github.com/ninja-build/ninja/releases/download/v1.8.2/ninja-linux.zip
unzip ninja-linux.zip && rm ninja-linux.zip
```

* Clone and build ffmpeg
```
cd
git clone https://github.com/MathieuDuponchelle/FFmpeg.git
cd FFmpeg
./configure --extra-cflags="-fPIC -m64" --enable-pic --extra-ldexeflags=-pie --enable-shared --disable-x86asm
make
sudo make install
```

* Clone and init gst-build
```
cd
git clone https://github.com/GStreamer/gst-build.git
cd gst-build
rm -rf subprojects/dssim.wrap (there's probably a cleaner way to disable this)
mkdir build
meson build --prefix=/root/gstreamer
```

* Configure gst-build

    * On <= 1.14:
    ```
    meson configure -Ddisable_gst_plugins_ugly=true -Ddisable_introspection=true -Ddisable_gst_devtools=true -Ddisable_gst_editing_services=true -Ddisable_rtsp_server=true -Ddisable_gst_omx=true -Ddisable_gstreamer_vaapi=true -Ddisable_gstreamer_sharp=true build
    ```

    * On > 1.14
    ```
    meson configure -Dbad=enabled -Dugly=disabled -Dlibav=enabled -Dintrospection=disabled -Dgtk_doc=disabled -Dexamples=disabled build
    ```
* Build GStreamer
```
cd ~/gst-build
ninja -C build
```

* Install GStreamer
```
ninja -C build install
```

This will install GStreamer at `/root/gstreamer`

* Copy required ffmpeg libs into GStreamer's installation libs directory

```
cp /usr/local/lib/libav*.so /root/gstreamer/lib/x86_64-linux-gnu/
cp /usr/local/lib/libsw*.so /root/gstreamer/lib/x86_64-linux-gnu/
ln -s /root/gstreamer/lib/x86_64-linux-gnu/libswresample.so /root/gstreamer/lib/x86_64-linux-gnu/libswresample.so.3
ln -s /root/gstreamer/lib/x86_64-linux-gnu/libswscale.so /root/gstreamer/lib/x86_64-linux-gnu/libswscale.so.5
```