# tensor_converter
### Input
1. video/x-raw (RGB, BGRx, GRAY8)
    - It is recommended to have 4 x N for width.
2. audio/x-raw
3. text/x-raw **(WIP)**

### Output
1. other/tensor for video/x-raw
    - type = uint8
    - dimension = #colorbytes : width : height ( array[height][width][#colorbytes] ).
2. other/tensor for audio/x-raw
    - type = uint8/int8/uint16/int16 depending on incoming media stream
    - dimension = #channels : #frame-per-bufer ( array[#FPB][#Ch] ).
        - Frame-per-buffer (FPB) is the property value, whose default is 1.
        - FPB > 1 means that there will be multiple samples for each instance of tensor.
3. other/tensor for text/x-raw. **(WIP)**

### Property
- silent
    - TRUE (default): no debug print out.
    - FALSE: a lot of debug print out
- frames-per-tensor
    - FPB value. The default value is 1.
    - It is possible to set it 2 or larger for video/x-raw as well. (Need to verify: @jaeyun-jung )

# tensor_filter

# tensor_sink

# tensor_transform

# tensor_mux

# tensor_demux
TBD

# tensor_merge

# tensor_split

# tensor_aggregator

# tensor_load
TBD

# tensor_save
TBD

# tensor_source
TBD

# tensor_ros_sink
TBD