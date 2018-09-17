1. Any standard gstreamer stream input must be supported by NNStreamer.
    - v0.0.1: video/x-raw
    - v0.0.2: audio/x-raw, text/x-raw
    - Note that media streams are supposed to be decided into x-raw format automatically.
2. Other than conventional multimedia inputs, we need to support common sensor inputs of AI-base devices: LIDAR and RADAR (for now).
    - LIDAR: Starts after v0.0.2. ```tensor_source mode=LIDAR option=Velodyne node=/dev/WHATEVER```.
    - RADAR: TBD
    - ```tensor_source``` is supposed to get non-gstreamer-compatible sensor inputs and provide other/tensor streams from them.
3. The data stream pipeline should support branching (same stream goes to multiple nodes) and merging (multiple stream goes to a single node).
    - v0.0.2: ```tensor_mux, tensor_demux, tensor_split```
    - after v0.0.2: ```tensor_merge```
4. Multiple neural network frameworks should be supported.
    A. Neural network models of heterogeneous frameworks should be able to coexist and cowork (one's output become the other's input) in a gstreamer pipeline.
        - v0.0.1: tensorflow-lite
        - after v0.0.2: tensorflow, caffe/caffe2, ...
    B. User's custom binaries (.so files) should be able to be treated as yet another neural network models assuming that it has implemented some APIs we have defined.
        - v0.0.1: tensor_filter:custom
5. The output can be retrieved by:
    A. memcpy-less shared memory operation at SINK element. (implemented as ```tensor_sink``` since v0.0.1)
    B. ROS Topic Publish (v0.0.3 target. probable as ```tensor_ros_sink```)
    C. GStreamer probing (v0.0.3+ target)
    D. gstreamer off-the-shelf sink plugins via tensor-to-media conversions (implemented as ```tensor_decoder```. Partially implemented at v0.0.1 and v0.0.3.)

    
If you want to suggest additional requirements or refine the requirements, please raise an issue.