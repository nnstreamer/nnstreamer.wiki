WIP in 1.5.2 -> 1.5.3 (1.6.0 RC4)


1.5.1 -> 1.5.2 (1.6.0 RC3)
- Use gmodule instead of dlfcn for wider compatibility.
- Get/Set properties for tensor-filters & C-API.
- Support C++ class as tensor-filter subplugin. (experimental. C++ filter API is not yet fixed).
- Highly configurable Android build. (for smaller app binaries).
- Tensor-Filter auto framework detection mode (C-API support).
- Linux Foundation AI compliance & Github ORG migration.
- Upgraded Tensor-Filter API (C).
- Applied portable logging mechanism.
- Removed assertion failure for Tizen sensor errors.

- Fixed issues found by static analyzers>
- More error/exception handling for robustness.
- Shows negative test case statistics.
- OpenCV compatibility fixes.

---

1.5.0 -> 1.5.1 (1.6.0 RC2)

- Filter subplugin APIs updated. Both V0 (minor changes to the conventional) and V1 (refactored API set) are supported.
- Fixed major issue: now, each instance of a filter subplugin may have different property values.
- Tizen 6.0 API ACR preparations
- Allow to build Single-API-only Android build for minimal ML-API usage.
- Compatibility fix for GStreamer 1.16; Gst 1.16 has additional audit that blacklists behaviors of older NNStreamer.
- Met Linux Foundation / AI requirements (policy files)
- Compatibility fix for LLVM/Clang and macOS.


- Verisilicon-Vivante: Vivante is supported with private proprietary plugin. There was a minor infratstructural updates to assist it. We will work on opening this code; we may need assistance from Verisilicon (they need to open source a few headers for general public to build Vivante-subplugin.)
- TensorFlow-lite: recently added data types of Tensorflow-lite is supported.
- OpenVINO/Caffe2/Tensorflow/NNFW/NCSDK2/ARMNN/Python: refactored hardware acceleration options.


- Fixed issues found by static analyzers.
- Added unit tests to widen coverages and to test exception cases.

---


1.4.0 -> 1.5.0 (1.6.0 RC1)

- 1.5.0 is a devel version for 1.6.0 release.

