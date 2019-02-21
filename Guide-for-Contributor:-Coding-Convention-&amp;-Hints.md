# Introduction

First, please review [Code of Conduct](https://github.com/nnsuite/nnstreamer/blob/master/CODE_OF_CONDUCT.md) and read [How to Contribute](https://github.com/nnsuite/nnstreamer/blob/master/Documentation/contributing.md).

Note that coding convention is included in [How to Contribute](https://github.com/nnsuite/nnstreamer/blob/master/Documentation/contributing.md) and we mostly follow that of the GStreamer community because we intend to upstream most plugins into GStreamer-plugins-good. However, we have not yet decided the up/down-streaming model once some plugins are upstreamed as intended.

# Source Code Locations

### ```/Documentation/```

Obviously, this is where documentation files are located except for some ```README.md``` files of their corresponding source directories and few in-root documentations.


### ```debian```

Debian/Ubuntu packaging information

### ```gst```

NNStreamer code that exist as a GStreamer plugin, ```nnstreamer```, represented by ```libnnstreamer.so```.

### ```nnstreamer_example```

Example custom filters used by unit tests.

### ```packaing```

RPM packaging information. The main target OS is Tizen; however, we expect that with minor updates, this can be used for Redhat/Fedora/SUSE and so on.

### ```tests```

Unit Test Cases. In addition to gtest, we use SSAT to test nnstreamer with gst-launch.

### ```tools```

A few scripts that may help nnstreamer developers


### ```.TAOS-CI```

TAOS-CI (continuous integration) configuration files

### ```ext```

nnstreamer subplugins that are supposed to be detached from the main file, ```libnnstreamer.so```.
Subplugins are usually supposed to be written by third party developers; thus, we need to ensure that such subplugins can be written and built without the need for nnstreamer source code. They should be able to be built with nnstreamer devel package only (header and .so files)


# Informal Guide of Contribution

Other than the [How to Contribute](https://github.com/nnsuite/nnstreamer/blob/master/Documentation/contributing.md), we have the following informal guide for developers.