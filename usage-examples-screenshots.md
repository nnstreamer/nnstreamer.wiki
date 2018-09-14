# How to run examples

## Build examples (Ubuntu)

Use Cmake.

See [Getting started](https://github.com/nnsuite/nnstreamer/blob/tizen/Documentation/getting-started.md) : **Approach 2.** Build with Cmake

- Build example (set your path for NNST_ROOT, then gst plugin path is ```$NNST_ROOT/lib```)

```bash
$ sudo apt-get install python-gi python3-gi  # for python example
$ sudo apt-get install python-gst-1.0 python3-gst-1.0
$ sudo apt-get install python-gst-1.0-dbg python3-gst-1.0-dbg

$ export NNST_ROOT=$HOME/nnstreamer  # set your own path to install libs and header files
$ export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$NNST_ROOT/lib
$ export GST_PLUGIN_PATH=$GST_PLUGIN_PATH:$NNST_ROOT/lib

$ cd workspace/nnstreamer   # move to nnstreamer directory (git cloned)
$ mkdir -p build  # We recommend to build in a "build" directory
$ cd build
$ rm -rf *        # Ensure the build directory is empty
$ cmake -DCMAKE_INSTALL_PREFIX=${NNST_ROOT} \
    -DINCLUDE_INSTALL_DIR=${NNST_ROOT}/include \
    -DGST_INSTALL_DIR=${NNST_ROOT}/lib ..
$ make install    # Install nnstreamer plugin libraries into $NNST_ROOT/lib
$ cd ..
```

- Set-up testing environment
```bash
$ mkdir bin
$ cp build/nnstreamer_example/example_filter/nnstreamer_example_filter bin/
$ cp nnstreamer_example_filter/example_filter/nnstreamer_example_filter.py bin/
$ cp build/nnstreamer_example/example_cam/nnstreamer_example_cam bin/
$ cp build/nnstreamer_example/example_sink/nnstreamer_sink_example bin/
$ cp build/nnstreamer_example/example_sink/nnstreamer_sink_example_play bin/
$ rm -rf build
$ cd bin    
```

- Download tensorflow-lite model file and labels.
```bash
$ mkdir tflite_model
$ cd tflite_model
$ wget https://github.com/nnsuite/testcases/tree/master/DeepLearningModels/tensorflow-lite/Mobilenet_1.0_224_quant/mobilenet_v1_1.0_224_quant.tflite
$ wget https://raw.githubusercontent.com/nnsuite/testcases/master/DeepLearningModels/tensorflow-lite/Mobilenet_1.0_224_quant/labels.txt
$ cd ..
```
## Example : filter for image classification

```bash
v4l2src -- tee -- textoverlay -- videoconvert -- ximagesink
            |
            --- videoscale -- tensor_converter -- tensor_filter -- tensor_sink
```

NNStreamer example for image recognition.
- Download tflite model 'Mobilenet_1.0_224_quant' from [Here](https://github.com/nnsuite/testcases/tree/master/DeepLearningModels/tensorflow-lite)

Displays video sink.

1. 'tensor_filter' for image recognition. (classification with 224x224 image).
2. 'tensor_sink' updates recognition result to display in textoverlay.

- Run example
```bash
$ cd build/nnstreamer_example/example_filter
$ mkdir tflite_model
# cd tflite_model
# wget https://github.com/nnsuite/testcases/tree/master/DeepLearningModels/tensorflow-lite/Mobilenet_1.0_224_quant/mobilenet_v1_1.0_224_quant.tflite
# wget https://raw.githubusercontent.com/nnsuite/testcases/master/DeepLearningModels/tensorflow-lite/Mobilenet_1.0_224_quant/labels.txt
$ cd ..
$ ./nnstreamer_example_filter  # run C/C++ example
$ python nnstreamer_example_filter.py  # run python example
```

- Screenshot

<img src="./example-screenshot/exam_filter_keyboard.png" width="320"> <img src="./example-screenshot/exam_filter_mouse.png" width="320">

## Example : video mixer with NNStreamer plug-in

```
v4l2src -- tee ------------------------------------------ videomixer -- videoconvert -- ximagesink (Mixed)
            |                                                 |
            --- tensor_converter -- tensordec -- videoscale ---
            |
            --- videoconvert -- ximagesink (Original)
```

Displays two video sinks,

1. Original from cam
2. Mixed : original + scaled (tensor_converter-tensor_dec-videoscale)

In pipeline, converter-decoder passes video frame.

- Run example
```bash
$ cd build/nnstreamer_example/example_cam
$ ./nnstreamer_example_cam
```

- Screenshot

<img src="./example-screenshot/exam_cam_mix.png" width="640">

## Example : tensor sink

Two simple examples to use tensor sink.

#### 1. 100 buffers passed to tensor sink

```bash
videotestsrc -- tensor_converter -- tensor_sink
```

Displays nothing, this sample code shows how to get buffer from tensor sink.

- Run example
```bash
$ cd build/nnstreamer_example/example_sink
$ ./nnstreamer_sink_example
```

#### 2. launch two pipelines

```bash
videotestsrc -- tensor_converter -- tensor_sink
[push buffer from tensor_sink to appsrc]
appsrc -- tensordec -- videoconvert -- ximagesink
```

Displays video sink.

Tensor sink receives buffer and pushes it into appsrc in 2nd pipeline.

- Run example
```bash
$ cd build/nnstreamer_example/example_sink
$ ./nnstreamer_sink_example_play
```
