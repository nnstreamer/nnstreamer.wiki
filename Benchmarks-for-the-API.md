NNStreamer provides [singleshot C-API](https://github.com/nnstreamer/nnstreamer/blob/master/api/capi/include/nnstreamer-single.h) to invoke a Neural Network model directly.
Below are the benchmarks for the latency induced by this API for different architectures and frameworks.

| Framework     |  x64  | armv7 |
| ------------- |:-----:|:----:|
| Tensorflow-lite | <6µs | <11µs |
| NNFW-runtime    |  N/A | <21µs |

The x64 benchmark was run on i7-4790 machine running Ubuntu 16.04, and armv7l benchmark was run on Raspberry-PI 4 type B.
Both these benchmarks performs the time-critical invoke operation for 1000 times, and latency is averaged over all the runs.

These benchmarks can be extended for other supported frameworks and reproduced running the [latency unittest](https://github.com/nnstreamer/nnstreamer/blob/master/tests/tizen_capi/unittest_tizen_capi_latency.cc) (after merging [#2569](https://github.com/nnstreamer/nnstreamer/pull/2569)) on your device.

### Below is the screenshot for the benchmark results:

Results on RPI4 for Tensorflow-lite and NNFW-runtime:
![](https://user-images.githubusercontent.com/6565775/92069937-b1881280-ede5-11ea-9f48-f3779eecb86b.png)

Results on x64 for Tensorflow-lite:
![](https://user-images.githubusercontent.com/6565775/92070021-ea27ec00-ede5-11ea-89c0-c9f4c7ddae78.png)