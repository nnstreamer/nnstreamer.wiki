In order to just run a nnstreamer on an Ubuntu machine or modify & build your own package to meet your needs,
PPA (Personal Package Archive) starts to release nnstreamer & its related packages.
Currently we only support for __Ubuntu 16.04 (xenial)__.

### Released packages
* tensorflow-c-dev
* tensorflow-lite-dev
* nnstreamer
* nnstreamer-dev
* nnstreamer-tensorflow
* nnstreamer-tensorflow-lite


### How to add PPA for nnstreamer to your Ubuntu system
Just run as below.
```bash
$ sudo add-apt-repository ppa:nnstreamer/ppa
$ sudo apt-get update
$ apt-cache search nnstreamer
nnstreamer-dev - NNStreamer development package
nnstreamer - NNStreamer plugins for Gstreamer
```

### How to install packages
#### tensorflow / tensorflow-lite
```bash
$ sudo apt-get install tensorflow-c-dev tensorflow-lite-dev -y
```

Although these are built with "cpu-only" option, you may use "gpu-support" built
as shared objects, replacing the binaries of such packages in launch-time. [#1109](https://github.com/nnsuite/nnstreamer/issues/1109)


#### nnstreamer
```bash
$ sudo apt-get install nnstreamer nnstreamer-dev nnstreamer-tensorflow nnstreamer-tensorflow-lite -y
```