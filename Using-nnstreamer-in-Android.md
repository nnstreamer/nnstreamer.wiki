
## Android.mk for nnstreamer is coming soon!


1. Get ```libnnstreamer.a``` and ```libtensor_filter_*.a``` according to your needs
    - You may use nnstreamer-dev package from [nnstreamer PPA](https://launchpad.net/~nnstreamer/+archive/ubuntu/ppa)
        - We are going to release for armhf, arm64, and x86_64 in the PPA.
        - For armhf/arm64 development, you need to download nnstreamer-dev-arm* and extract it manually.
    - Or you may build yourself.

2. [Prepare gstreamer-Android app builds](https://gstreamer.freedesktop.org/documentation/tutorials/android/index.html)
    - Use nnstreamer archives along with gstreamer archive.
    - Build your own android app with the given archive files!