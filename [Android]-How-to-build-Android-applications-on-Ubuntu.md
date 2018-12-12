
This manual is successfully evaluated and verified on Ubuntu 16.04 LTS x86_64 distribution. 

### Reference
* https://developer.android.com/ndk/guides/
* https://developer.android.com/studio/intro/
* https://gstreamer.freedesktop.org/documentation/tutorials/android/index.html
* https://gitlab.freedesktop.org/gstreamer/cerbero
* https://github.com/centricular/cerbero-docs/blob/master/start.md

### Pre-requisites
* Download Android NDK
   * wget https://dl.google.com/android/repository/android-ndk-r16b-linux-x86_64.zip
* Download Android SDK (= Android Studio)
   * wget https://dl.google.com/dl/android/studio/ide-zips/3.2.0.26/android-studio-ide-181.5014246-linux.zip
* Download Gstream prebuilt binary
   * firefox https://gstreamer.freedesktop.org/data/pkg/android/
* Download example applications for GStreamer
   * git clone https://gitlab.freedesktop.org/gstreamer/gst-docs.git


### Firewall setting 
```bash
## Android Studio
1. Proxy: File - Settings Appearance & Behavior - System Settings - HTTP Proxy 
2. SSL certificate: File - Settings - Tools - Server Certificates 
3. Check gradle.properties
systemProp.https.proxyPort=8080
systemProp.http.proxyHost=192.168.1.1
systemProp.https.proxyHost=192.168.1.1
systemProp.http.proxyPort=8080
```


### Setting of environment variables
Note that Android studio use 'Gradle' instead of 'ndk-build' command to build Android applications.
```bash
$ vi ~/.bashrc

## gst-root-android, Android NDK/SDK
export GSTREAMER_ROOT_ANDROID=/var/www/gst-android/gst_root_android

#export ANDROID_NDK=$HOME/Android/Sdk/ndk-bundle
export ANDROID_NDK=/var/www/gst-android/android-ndk-r16b
export PATH=$ANDROID_NDK:$PATH

export ANDROID_SDK=$HOME/Android/Sdk
export ANDROID_HOME=$HOME/Android/Sdk
export PATH=$PATH:$ANDROID_HOME

```


### Troubleshooting

* Q: Install missing platform(s) and sync project
   * A: Just press a link to install required packages

* Q: Failed to update the version of the Android Gradle plugin.
   * A: Just press a link to install required packages

* Q: error: undefined reference to 'gst_plugin_coreelements_register'
   * A: You need to use gradle of Android studio instead of nkd-build command

* Q: /usr/bin/ld.gold: error: cannot open crti.o with gradle
   * A: I recommend that you try to use NDK r16b instead of latest version such as NDK r18b/ndk-bundle of Android Studio)

* Q: How to run Android emulator on AWS/X86_64 EC2
   * A: You can not basically run the Android emulator on AWS/X86_64 because a AWS instance is running on KVM hypervisor. 

* Q: Cannot generate armeabi and mips libraries
   * A: Officially, NDK r18b does not support out-of-date CPU (armeabi) and unpopular CPU (mips).

