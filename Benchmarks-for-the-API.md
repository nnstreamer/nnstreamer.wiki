NNStreamer provides [singleshot C-API](https://github.com/nnstreamer/nnstreamer/blob/master/api/capi/include/nnstreamer-single.h) to invoke a Neural Network model directly.
Below are the benchmarks for the latency induced by this API for different architectures and frameworks.

| Framework     |  x64  | armv7 |
| ------------- |:-----:|:----:|
| Tensorflow-lite | <6µs | <11µs |
| NNFW-runtime    |  N/A | <21µs |

The x64 benchmark was run on i7-4790 machine running Ubuntu 16.04, and armv7l benchmark was run on Raspberry-PI 4 type B.
Both these benchmarks performs the time-critical invoke operation for 1000 times, and latency is averaged over all the runs.

These benchmarks can be extended for other supported frameworks and reproduced running the [latency unittest](https://github.com/nnstreamer/nnstreamer/blob/master/tests/tizen_capi/unittest_tizen_capi_latency.cc) (after merging [#2569](https://github.com/nnstreamer/nnstreamer/pull/2569)) on your device.