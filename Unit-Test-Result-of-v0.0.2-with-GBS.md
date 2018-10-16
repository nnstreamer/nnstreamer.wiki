- Unit Test / Gtest Common Lib: 15/15 Passed
- Unit Test / Gtest NNStreamer Test Cases: 42/42 Passed
- Unit Test / GSTLaunch based Test Cases: 199/199 Passed

Total: 256 of 256 Cases Passed.


```
[   18s] + ./unittest_common
[   18s] [==========] Running 15 tests from 3 test cases.
[   18s] [----------] Global test environment set-up.
[   18s] [----------] 10 tests from common_get_tensor_type
[   18s] [ RUN      ] common_get_tensor_type.int32
[   18s] [       OK ] common_get_tensor_type.int32 (0 ms)
[   18s] [ RUN      ] common_get_tensor_type.int16
[   18s] [       OK ] common_get_tensor_type.int16 (0 ms)
[   18s] [ RUN      ] common_get_tensor_type.int8
[   18s] [       OK ] common_get_tensor_type.int8 (0 ms)
[   18s] [ RUN      ] common_get_tensor_type.uint32
[   18s] [       OK ] common_get_tensor_type.uint32 (0 ms)
[   18s] [ RUN      ] common_get_tensor_type.uint16
[   18s] [       OK ] common_get_tensor_type.uint16 (0 ms)
[   18s] [ RUN      ] common_get_tensor_type.uint8
[   18s] [       OK ] common_get_tensor_type.uint8 (0 ms)
[   18s] [ RUN      ] common_get_tensor_type.float32
[   18s] [       OK ] common_get_tensor_type.float32 (0 ms)
[   18s] [ RUN      ] common_get_tensor_type.float64
[   18s] [       OK ] common_get_tensor_type.float64 (0 ms)
[   18s] [ RUN      ] common_get_tensor_type.int64
[   18s] [       OK ] common_get_tensor_type.int64 (0 ms)
[   18s] [ RUN      ] common_get_tensor_type.uint64
[   18s] [       OK ] common_get_tensor_type.uint64 (0 ms)
[   18s] [----------] 10 tests from common_get_tensor_type (0 ms total)
[   18s] 
[   18s] [----------] 1 test from common_find_key_strv
[   18s] [ RUN      ] common_find_key_strv.key_index
[   18s] [       OK ] common_find_key_strv.key_index (0 ms)
[   18s] [----------] 1 test from common_find_key_strv (0 ms total)
[   18s] 
[   18s] [----------] 4 tests from common_get_tensor_dimension
[   18s] [ RUN      ] common_get_tensor_dimension.case1
[   18s] [       OK ] common_get_tensor_dimension.case1 (0 ms)
[   18s] [ RUN      ] common_get_tensor_dimension.case2
[   18s] [       OK ] common_get_tensor_dimension.case2 (0 ms)
[   18s] [ RUN      ] common_get_tensor_dimension.case3
[   18s] [       OK ] common_get_tensor_dimension.case3 (0 ms)
[   18s] [ RUN      ] common_get_tensor_dimension.case4
[   18s] [       OK ] common_get_tensor_dimension.case4 (0 ms)
[   18s] [----------] 4 tests from common_get_tensor_dimension (0 ms total)
[   18s] 
[   18s] [----------] Global test environment tear-down
[   18s] [==========] 15 tests from 3 test cases ran. (0 ms total)
[   18s] [  PASSED  ] 15 tests.
```


```
[   18s] + ./unittest_sink --gst-plugin-path=/home/abuild/rpmbuild/BUILDROOT/nnstreamer-0.0.2-stable1.x86_64/usr/lib64
[   18s] [==========] Running 42 tests from 2 test cases.
[   18s] [----------] Global test environment set-up.
[   18s] [----------] 6 tests from tensor_sink_test
[   18s] [ RUN      ] tensor_sink_test.properties
[   18s] [       OK ] tensor_sink_test.properties (8 ms)
[   18s] [ RUN      ] tensor_sink_test.signals
[   18s] [       OK ] tensor_sink_test.signals (174 ms)
[   18s] [ RUN      ] tensor_sink_test.emit_signal
[   18s] [       OK ] tensor_sink_test.emit_signal (185 ms)
[   18s] [ RUN      ] tensor_sink_test.signal_rate
[   18s] [       OK ] tensor_sink_test.signal_rate (211 ms)
[   18s] [ RUN      ] tensor_sink_test.caps_error
[   18s] [       OK ] tensor_sink_test.caps_error (33 ms)
[   18s] [ RUN      ] tensor_sink_test.caps_tensors
[   19s] [       OK ] tensor_sink_test.caps_tensors (135 ms)
[   19s] [----------] 6 tests from tensor_sink_test (746 ms total)
[   19s] 
[   19s] [----------] 36 tests from tensor_stream_test
[   19s] [ RUN      ] tensor_stream_test.video_rgb
[   19s] [       OK ] tensor_stream_test.video_rgb (184 ms)
[   19s] [ RUN      ] tensor_stream_test.video_rgb_padding
[   19s] [       OK ] tensor_stream_test.video_rgb_padding (179 ms)
[   19s] [ RUN      ] tensor_stream_test.video_rgb_3f
[   19s] [       OK ] tensor_stream_test.video_rgb_3f (188 ms)
[   19s] [ RUN      ] tensor_stream_test.video_bgrx
[   19s] [       OK ] tensor_stream_test.video_bgrx (187 ms)
[   19s] [ RUN      ] tensor_stream_test.video_bgrx_2f
[   20s] [       OK ] tensor_stream_test.video_bgrx_2f (178 ms)
[   20s] [ RUN      ] tensor_stream_test.video_gray8
[   20s] [       OK ] tensor_stream_test.video_gray8 (188 ms)
[   20s] [ RUN      ] tensor_stream_test.video_gray8_padding
[   20s] [       OK ] tensor_stream_test.video_gray8_padding (189 ms)
[   20s] [ RUN      ] tensor_stream_test.video_gray8_3f_padding
[   20s] [       OK ] tensor_stream_test.video_gray8_3f_padding (178 ms)
[   20s] [ RUN      ] tensor_stream_test.audio_s8
[   20s] [       OK ] tensor_stream_test.audio_s8 (162 ms)
[   20s] [ RUN      ] tensor_stream_test.audio_u8_100f
[   20s] [       OK ] tensor_stream_test.audio_u8_100f (36 ms)
[   20s] [ RUN      ] tensor_stream_test.audio_s16
[   20s] [       OK ] tensor_stream_test.audio_s16 (160 ms)
[   20s] [ RUN      ] tensor_stream_test.audio_u16_1000f
[   20s] [       OK ] tensor_stream_test.audio_u16_1000f (36 ms)
[   20s] [ RUN      ] tensor_stream_test.audio_s32
[   21s] [       OK ] tensor_stream_test.audio_s32 (61 ms)
[   21s] [ RUN      ] tensor_stream_test.audio_u32
[   21s] [       OK ] tensor_stream_test.audio_u32 (59 ms)
[   21s] [ RUN      ] tensor_stream_test.audio_f32
[   21s] [       OK ] tensor_stream_test.audio_f32 (61 ms)
[   21s] [ RUN      ] tensor_stream_test.audio_f64
[   21s] [       OK ] tensor_stream_test.audio_f64 (61 ms)
[   21s] [ RUN      ] tensor_stream_test.text_utf8
[   21s] [       OK ] tensor_stream_test.text_utf8 (103 ms)
[   21s] [ RUN      ] tensor_stream_test.text_utf8_3f
[   21s] [       OK ] tensor_stream_test.text_utf8_3f (93 ms)
[   21s] [ RUN      ] tensor_stream_test.octet_1
[   21s] [       OK ] tensor_stream_test.octet_1 (102 ms)
[   21s] [ RUN      ] tensor_stream_test.octet_2
[   21s] [       OK ] tensor_stream_test.octet_2 (14 ms)
[   21s] [ RUN      ] tensor_stream_test.custom_filter_tensor
[   21s] [       OK ] tensor_stream_test.custom_filter_tensor (184 ms)
[   21s] [ RUN      ] tensor_stream_test.custom_filter_tensors
[   21s] [       OK ] tensor_stream_test.custom_filter_tensors (140 ms)
[   21s] [ RUN      ] tensor_stream_test.tensors_mix
[   21s] [       OK ] tensor_stream_test.tensors_mix (136 ms)
[   21s] [ RUN      ] tensor_stream_test.typecast_int32
[   21s] [       OK ] tensor_stream_test.typecast_int32 (24 ms)
[   21s] [ RUN      ] tensor_stream_test.typecast_uint32
[   22s] [       OK ] tensor_stream_test.typecast_uint32 (23 ms)
[   22s] [ RUN      ] tensor_stream_test.typecast_int16
[   22s] [       OK ] tensor_stream_test.typecast_int16 (23 ms)
[   22s] [ RUN      ] tensor_stream_test.typecast_uint16
[   22s] [       OK ] tensor_stream_test.typecast_uint16 (23 ms)
[   22s] [ RUN      ] tensor_stream_test.typecast_float64
[   22s] [       OK ] tensor_stream_test.typecast_float64 (23 ms)
[   22s] [ RUN      ] tensor_stream_test.typecast_float32
[   22s] [       OK ] tensor_stream_test.typecast_float32 (23 ms)
[   22s] [ RUN      ] tensor_stream_test.typecast_int64
[   22s] [       OK ] tensor_stream_test.typecast_int64 (23 ms)
[   22s] [ RUN      ] tensor_stream_test.typecast_uint64
[   22s] [       OK ] tensor_stream_test.typecast_uint64 (22 ms)
[   22s] [ RUN      ] tensor_stream_test.video_split
[   22s] [       OK ] tensor_stream_test.video_split (158 ms)
[   22s] [ RUN      ] tensor_stream_test.video_aggregate_1
[   23s] [       OK ] tensor_stream_test.video_aggregate_1 (1158 ms)
[   23s] [ RUN      ] tensor_stream_test.video_aggregate_2
[   24s] [       OK ] tensor_stream_test.video_aggregate_2 (1146 ms)
[   24s] [ RUN      ] tensor_stream_test.audio_aggregate_s16
[   24s] [       OK ] tensor_stream_test.audio_aggregate_s16 (37 ms)
[   24s] [ RUN      ] tensor_stream_test.audio_aggregate_u16
[   24s] [       OK ] tensor_stream_test.audio_aggregate_u16 (37 ms)
[   24s] [----------] 36 tests from tensor_stream_test (5600 ms total)
[   24s] 
[   24s] [----------] Global test environment tear-down
[   24s] [==========] 42 tests from 2 test cases ran. (6346 ms total)
[   24s] [  PASSED  ] 42 tests.
```

```
[   45s] =================================================
[   45s] Testing: nnstreamer_converter
[   45s] =================================================
[   45s] Test Case Generation Started
[   45s] [PASSED] gst-launch with case 1
[   45s] [PASSED] gst-launch with case 1
[   45s] [PASSED] golden test comparison case 1-1
[   45s] [PASSED] golden test comparison case 1-2
[   45s] [PASSED] golden test comparison case 1-3
[   45s] [PASSED] gst-launch with case 2-1
[   45s] [PASSED] golden test comparison case 2-1
[   45s] [PASSED] gst-launch with case 2-2
[   45s] [PASSED] golden test comparison case 2-2
[   45s] [PASSED] gst-launch with case 2-3
[   45s] [PASSED] golden test comparison case 2-3
[   45s] [PASSED] gst-launch with case 2-4
[   45s] [PASSED] golden test comparison case 2-4
[   45s] [PASSED] gst-launch with case 2-5
[   45s] [PASSED] golden test comparison case 2-5
[   45s] [PASSED] gst-launch with case 2-6
[   45s] [PASSED] golden test comparison case 2-6
[   45s] [PASSED] (Supposed to be failed and actually failed) gst-launch with case 5-F
[   45s] [PASSED] (Supposed to be failed and actually failed) gst-launch with case 6-F
[   45s] [PASSED] gst-launch with case 7-1
[   45s] [PASSED] golden test comparison case 7-2
[   45s] [PASSED] gst-launch with case 7-3
[   45s] [PASSED] golden test comparison case 7-4
[   45s] [PASSED] gst-launch with case 7-5
[   45s] [PASSED] golden test comparison case 7-6
[   45s] [PASSED] gst-launch with case 7-7
[   45s] [PASSED] gst-launch with case 8
[   45s] [PASSED] golden test comparison case 8
[   45s] =================================================
[   45s] Testing: nnstreamer_decoder_image_labeling
[   45s] =================================================
[   45s] [PASSED] gst-launch with case 
[   45s] [PASSED] Golden test comparison: 1
[   45s] =================================================
[   45s] Testing: transform_stand
[   45s] =================================================
[   45s] Test Case Generation Started
[   45s] [PASSED] gst-launch with case 0
[   45s] [PASSED] gst-launch with case 1
[   45s] [PASSED] Golden test comparison: 1
[   45s] =================================================
[   45s] Testing: transform_dimchg
[   45s] =================================================
[   45s] Test Case Generation Started
[   45s] [PASSED] gst-launch with case 0
[   45s] [PASSED] gst-launch with case 1
[   45s] [PASSED] Golden test comparison: 1
[   45s] [PASSED] gst-launch with case 2
[   45s] [PASSED] Golden test comparison: 2
[   45s] =================================================
[   45s] Testing: nnstreamer_split
[   45s] =================================================
[   45s] Test Case Generation Started
[   45s] [PASSED] gst-launch with case 1
[   45s] [PASSED] golden test comparison case 1
[   45s] [PASSED] gst-launch with case 2
[   45s] [PASSED] golden test comparison case 2_0
[   45s] [PASSED] golden test comparison case 2_1
[   45s] [PASSED] gst-launch with case 3
[   45s] [PASSED] golden test comparison case 3_0
[   45s] [PASSED] golden test comparison case 3_1
[   45s] [PASSED] golden test comparison case 3_2
[   45s] [PASSED] gst-launch with case 4
[   45s] [PASSED] golden test comparison case 4
[   45s] [PASSED] gst-launch with case 5
[   45s] [PASSED] golden test comparison case 5_0
[   45s] [PASSED] golden test comparison case 5_1
[   45s] [PASSED] gst-launch with case 6
[   45s] [PASSED] golden test comparison case 6_0
[   45s] [PASSED] golden test comparison case 6_1
[   45s] [PASSED] golden test comparison case 6_2
[   45s] =================================================
[   45s] Testing: nnstreamer_demux
[   45s] =================================================
[   45s] Test Case Generation Started
[   45s] [PASSED] gst-launch with case 1
[   45s] [PASSED] golden test comparison case 1
[   45s] [PASSED] gst-launch with case 2
[   45s] [PASSED] golden test comparison case 2_0
[   45s] [PASSED] golden test comparison case 2_1
[   45s] [PASSED] gst-launch with case 3
[   45s] [PASSED] golden test comparison case 3_0
[   45s] [PASSED] golden test comparison case 3_1
[   45s] [PASSED] golden test comparison case 3_2
[   45s] [PASSED] gst-launch with case 4
[   45s] [PASSED] golden test comparison case 4
[   45s] [PASSED] gst-launch with case 5
[   45s] [PASSED] golden test comparison case 5_0
[   45s] [PASSED] golden test comparison case 5_1
[   45s] [PASSED] gst-launch with case 6
[   45s] [PASSED] golden test comparison case 6_0
[   45s] [PASSED] golden test comparison case 6_1
[   45s] [PASSED] golden test comparison case 6_2
[   45s] [PASSED] gst-launch with case 7
[   45s] [PASSED] golden test comparison case 7_0
[   45s] [PASSED] golden test comparison case 7_1
[   45s] [PASSED] golden test comparison case 7_2
[   45s] [PASSED] golden test comparison case 7_3
[   45s] [PASSED] gst-launch with case 8
[   45s] [PASSED] golden test comparison case 8_0
[   45s] [PASSED] gst-launch with case 9
[   45s] [PASSED] golden test comparison case 9_0
[   45s] [PASSED] gst-launch with case 10
[   45s] [PASSED] golden test comparison case 10_0
[   45s] [PASSED] gst-launch with case 11
[   45s] [PASSED] golden test comparison case 11_0
[   45s] [PASSED] gst-launch with case 12
[   45s] [PASSED] golden test comparison case 12_0
[   45s] [PASSED] golden test comparison case 12_1
[   45s] [PASSED] gst-launch with case 13
[   45s] [PASSED] golden test comparison case 13_0
[   45s] [PASSED] golden test comparison case 13_1
[   45s] =================================================
[   45s] Testing: transform_arithmetic
[   45s] =================================================
[   45s] Test Case Generation Started
[   45s] [PASSED] gst-launch with case 0
[   45s] [PASSED] gst-launch with case 1
[   45s] [PASSED] Golden test comparison: 1
[   45s] [PASSED] gst-launch with case 2
[   45s] [PASSED] Golden test comparison: 2
[   45s] [PASSED] gst-launch with case 3
[   45s] [PASSED] Golden test comparison: 3
[   45s] [PASSED] (Supposed to be failed and actually failed) gst-launch with case 3-F
[   45s] [PASSED] Golden test comparison: 3-F
[   45s] [PASSED] gst-launch with case 4
[   45s] [PASSED] Golden test comparison: 4
[   45s] [PASSED] gst-launch with case 4-OK
[   45s] [PASSED] Golden test comparison: 4-OK
[   45s] [PASSED] gst-launch with case 5
[   45s] [PASSED] Golden test comparison: 5
[   45s] [PASSED] (Supposed to be failed and actually failed) gst-launch with case 5-F1
[   45s] [PASSED] Golden test comparison: 5-F1
[   45s] [PASSED] (Supposed to be failed and actually failed) gst-launch with case 5-F2
[   45s] [PASSED] Golden test comparison: 5-F2
[   45s] [PASSED] (Supposed to be failed and actually failed) gst-launch with case 5-F3
[   45s] [PASSED] Golden test comparison: 5-F3
[   45s] [PASSED] gst-launch with case 6
[   45s] [PASSED] Golden test comparison: 6
[   45s] =================================================
[   45s] Testing: transform_typecast
[   45s] =================================================
[   45s] Test Case Generation Started
[   45s] [PASSED] gst-launch with case 0
[   45s] [PASSED] gst-launch with case 1
[   45s] [PASSED] Golden test comparison: 1
[   45s] [PASSED] gst-launch with case 2
[   45s] [PASSED] Golden test comparison: 2
[   45s] [PASSED] gst-launch with case 3
[   45s] [PASSED] Golden test comparison: 3
[   45s] [PASSED] gst-launch with case 4
[   45s] [PASSED] Golden test comparison: 4
[   45s] [PASSED] gst-launch with case 5
[   45s] [PASSED] Golden test comparison: 5
[   45s] [PASSED] gst-launch with case 6
[   45s] [PASSED] Golden test comparison: 6
[   45s] [PASSED] gst-launch with case 7
[   45s] [PASSED] Golden test comparison: 7
[   45s] =================================================
[   45s] Testing: nnstreamer_filter_tensorflow_lite
[   45s] =================================================
[   45s] [PASSED] gst-launch with case 1
[   45s] [PASSED] Golden test comparison: 1
[   45s] =================================================
[   45s] Testing: nnstreamer_merge
[   45s] =================================================
[   45s] Test Case Generation Started
[   45s] [PASSED] gst-launch with case 1
[   45s] [PASSED] golden test comparison case 1
[   45s] [PASSED] gst-launch with case 2
[   45s] [PASSED] golden test comparison case 2
[   45s] [PASSED] gst-launch with case 3
[   45s] [PASSED] golden test comparison case 3
[   45s] [PASSED] gst-launch with case 4
[   45s] [PASSED] golden test comparison case 4
[   45s] [PASSED] gst-launch with case 5
[   45s] [PASSED] golden test comparison case 5
[   45s] [PASSED] gst-launch with case 6
[   45s] [PASSED] golden test comparison case 6
[   45s] [PASSED] gst-launch with case 7
[   45s] [PASSED] golden test comparison case 7
[   45s] =================================================
[   45s] Testing: nnstreamer_mux
[   45s] =================================================
[   45s] Test Case Generation Started
[   45s] [PASSED] gst-launch with case 1
[   45s] [PASSED] golden test comparison case 1
[   45s] [PASSED] gst-launch with case 2
[   45s] [PASSED] golden test comparison case 2
[   45s] [PASSED] gst-launch with case 3
[   45s] [PASSED] golden test comparison case 3
[   45s] [PASSED] gst-launch with case 4
[   45s] [PASSED] golden test comparison case 4
[   45s] [PASSED] gst-launch with case 5
[   45s] [PASSED] golden test comparison case 5
[   45s] [PASSED] gst-launch with case 6
[   45s] [PASSED] golden test comparison case 6
[   45s] [PASSED] gst-launch with case 7
[   45s] [PASSED] golden test comparison case 7
[   45s] =================================================
[   45s] Testing: nnstreamer_filter_custom
[   45s] =================================================
[   45s] Test Case Generation Started
[   45s] [PASSED] gst-launch with case 0
[   45s] [PASSED] gst-launch with case 1
[   45s] [PASSED] golden test comparison case 1
[   45s] [PASSED] gst-launch with case 2
[   45s] [PASSED] golden test comparison case 2
[   45s] [PASSED] gst-launch with case 3
[   45s] [PASSED] golden test comparison case 3
[   45s] [PASSED] gst-launch with case 4-1
[   45s] [PASSED] golden test comparison case 4-2
[   45s] [PASSED] gst-launch with case 4-3
[   45s] [PASSED] golden test comparison case 4-4
[   45s] [PASSED] gst-launch with case 5
[   45s] [PASSED] golden test comparison case 5
[   45s] [PASSED] gst-launch with case 6
[   45s] [PASSED] Golden test comparison: 6
[   45s] [PASSED] gst-launch with case 6
[   45s] [PASSED] Golden test comparison: 7
[   45s] [PASSED] gst-launch with case 8
[   45s] [PASSED] gst-launch with case 9
[   45s] [PASSED] gst-launch with case 10
[   45s] [PASSED] gst-launch with case 11
[   45s] [PASSED] Golden test comparison: 11
[   45s] =================================================
[   45s] Testing: nnstreamer_decoder
[   45s] =================================================
[   45s] Test Case Generation Started
[   45s] [PASSED] gst-launch with case 1_gen_golden_data
[   45s] [PASSED] gst-launch with case 1
[   45s] [PASSED] golden test comparison case 1
[   45s] [PASSED] gst-launch with case 1-1_gen_golden_data
[   45s] [PASSED] gst-launch with case 1-1
[   45s] [PASSED] golden test comparison case 1-1
[   45s] [PASSED] gst-launch with case 1-2_gen_golden_data
[   45s] [PASSED] gst-launch with case 1-2
[   45s] [PASSED] golden test comparison case 1-2
[   45s] [PASSED] gst-launch with case 1-3_gen_golden_data
[   45s] [PASSED] gst-launch with case 1-3
[   45s] [PASSED] golden test comparison case 1-3
[   45s] [PASSED] gst-launch with case 2
[   45s] [PASSED] golden test comparison case 2
[   45s] =================================================
[   45s] Testing: nnstreamer_tensors
[   45s] =================================================
[   45s] Test Case Generation Started
[   45s] [PASSED] gst-launch with case 1
[   45s] [PASSED] golden test comparison case 1
[   45s] 
[   45s] 
[   45s] =================================================
[   45s] [PASSED] nnstreamer_converter (28 of 28 passed)
[   45s] [PASSED] nnstreamer_decoder_image_labeling (2 of 2 passed)
[   45s] [PASSED] transform_stand (3 of 3 passed)
[   45s] [PASSED] transform_dimchg (5 of 5 passed)
[   45s] [PASSED] nnstreamer_split (18 of 18 passed)
[   45s] [PASSED] nnstreamer_demux (37 of 37 passed)
[   45s] [PASSED] transform_arithmetic (23 of 23 passed)
[   45s] [PASSED] transform_typecast (15 of 15 passed)
[   45s] [PASSED] nnstreamer_filter_tensorflow_lite (2 of 2 passed)
[   45s] [PASSED] nnstreamer_merge (14 of 14 passed)
[   45s] [PASSED] nnstreamer_mux (14 of 14 passed)
[   45s] [PASSED] nnstreamer_filter_custom (22 of 22 passed)
[   45s] [PASSED] nnstreamer_decoder (14 of 14 passed)
[   45s] [PASSED] nnstreamer_tensors (2 of 2 passed)
[   45s] 
[   45s] 
[   45s] =================================================
[   45s] [PASSED] 199 (Total = 199)
[   45s] [PASSED] All Testcase Passed
[   45s] =================================================
```