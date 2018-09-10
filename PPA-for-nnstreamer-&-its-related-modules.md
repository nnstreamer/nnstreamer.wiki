In order to just run a nnstreamer on an Ubuntu machine or modify & build your own package to meet your needs,
PPA (Personal Package Archive) starts to release nnstreamer & its related packages.
Currently we only support for __Ubuntu 16.04 (xenial)__.

### Released packages
* tensorflow-dev
* tensorflow-lite-dev
* nnstreamer
* nnstreamer-dev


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
#### tensorflow / tensorflow-lite (for CPU)
```bash
$ sudo apt-get install tensorflow-dev tensorflow-lite-dev -y
```

#### nnstreamer
```bash
$ sudo apt-get install nnstreamer nnstreamer-dev -y
```