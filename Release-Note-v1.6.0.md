Changes since the last stable release (1.4.0):

1.5.3 -> 1.6.0
	- This is an official release for Tizen (6.0-M2) and Android developers. 1.6.y will be an LTS released with hotfixes in the future. We will move on to 1.7.0 after this release.

	- Tizen
		- Minor API and documentation updates
		- APIs for custom filters
		- C API latency optimization

	- Android
		- Java API latency optimization
		- nnfw (ONE) runtime support, custom-easy support.
		- Size optimization for products.

	- Major features
		- Plug-and-play sub-plugins for converters
		- Flatbuf --> NNStreamer converter
		- Protobuf --> NNStreamer converter
		- NNStreamer --> Flatbuf decoder
		- NNStreamer-Check utility for nnstreamer developers.
		- Decoders accept dynamic configurations.
		- Converters may emit multi-tensor streams.
		- NNShark subproject being integrated.
		- Tensorflow-lite 2 support

	- Minor features
		- Decoder subplugins w/ NEON support (depth/deeplab)
		- Unregister for custom-easy
		- Version fetching mechanisms.
		- More profiling capabilities.
		- Edge-AI examples and tests.
		- NNFW support for latest versions and more tensor types.
		- Product-wise size and build-time optimization.
		- Memory operation optimization.
		- More exception handling routines.
		- NEON and other CPU optimization techniques determined in run-time.

	- Fixes
		- Each instance of a custom filter or subplugin now have independent properties.
		- Decoder (image-seg), performance profiling property of filter
		- Transform negotiation errors, auto-fw filter, repo-sink, memory leaks
		- Build-deps cleaned up, Code-style check setup for C++,
		- Edge-TPU & Movidius subplugins tested and fixed.
		- Packaging issues, permission issues of sensor-src (Tizen)
		- Caffe2/Pytorch w/ Protobuf issues. Per-arch build and test issues.
		- EOS handling with APIs.
		- 0 SVACE and 0 Coverity issues.

1.5.2 -> 1.5.3
	- Mediapipe's graphs (NNStreamer pipeline equivalent) may be embedded as an element in NNStreamer pipeline
	- Qualcomm SNPE is supported (tensor-filter subplugin)
	- Verisilicon Vivante is supported (tensor-filter subplugin)
	- NNStreamer --> Protobuf decoder added.
	- New tensor-filter subplugin API "v1" released. (with v0 backward compatibility)
	- Tensor-filter now accepts C++ classes as a subplugin. Edge-TPU subplugin is re-written as an example.

	- Meson script re-worked.
	- Semantics of hardware-acceleration options for tensor-filter re-worked.
	- API/Android: nnfw-runtime (neurun) and SNPE support
	- API/Android: usability update.
	- API/Android: less invokation latency. (more optimization coming in next versions)
	- API/C: bugfixes, architectural upgrade, latency reduction.
	- tensor-filter has latency and throughput performance monitors.
	- tensor-sink is by default "sync=false". If appsink or tensor_sink in NNStreamer Pipeline API's pipeline has sync=true, emit warning messages.
	- Architectural updates: lower CC, less duplication, removed dependency cycles, less complicated #if statements and blocks.
	- Test suite updates: timeout handling, arm-arch error fixes, more test cases (supplying more negative cases), floating-point handling. and a lot more fixes and performance (latency) optimizations.
	- Build script updates: cleaned up dependencies and applied "feature" meson feature.
	- No more essential class in assert() for optimized binaries.
	- Much less assertions. Apply error-handling instead.
	- Daily build & test activated and published.
	- Rules & policy updated to comply with LF/AI.
	- Memory leaks removed: from demux, split, and a few more components.

	- Known bug: edge-TPU subplugin is not working in Tizen devices recently.

1.5.1 -> 1.5.2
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

1.5.0 -> 1.5.1
	- Filter subplugin APIs updated. Both V0 (minor changes to the conventional) and V1 (refactored API set) are supported.
	- Fixed major issue: now, each instance of a filter subplugin may have different property values.
	- Tizen 6.0 API ACR preparations.
	- Allow to build Single-API-only Android build for minimal ML-API usage.
	- Compatibility fix for GStreamer 1.16; Gst 1.16 has additional audit that blacklists behaviors of older NNStreamer.
	- Met Linux Foundation / AI requirements. (policy files)
	- Compatibility fix for LLVM/Clang and macOS.

	- Verisilicon-Vivante: Vivante is supported with private proprietary plugin. There was a minor infrastructural updates to assist it. We will work on opening this code; we may need assistance from Verisilicon. (they need to open source a few headers for general public to build Vivante-subplugin.)
	- TensorFlow-lite: recently added data types of Tensorflow-lite is supported.
	- OpenVINO/Caffe2/Tensorflow/NNFW/NCSDK2/ARMNN/Python: refactored hardware acceleration options.

	- Fixed issues found by static analyzers.
	- Added unit tests to widen coverages and to test exception cases.

1.4.0 -> 1.5.0
	- 1.5.0 is a devel version for 1.6.0 release.