# [tensor_converter](https://github.com/nnsuite/nnstreamer/blob/master/gst/tensor_converter/README.md)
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

# [tensor_filter](https://github.com/nnsuite/nnstreamer/blob/master/gst/tensor_filter/README.md)
### Input
1. other/tensor
2. other/tensors **(WIP)**
### Output
1. other/tensor
2. other/tensors **(WIP)**
### Property
- silent
    - TRUE (default): no debug print out.
    - FALSE: a lot of debug print out
- framework (mandatory)
    - Specify the subplugin.
    - As of 2018/09/15, "tensorflow-lite" and "custom" are supported.
- model (mandatory)
    - Specify the neural network model file. Usually, this is a filepath to the model file for the given framework.
    - "tensorflow-lite": the full path to the ```.tflite``` file.
    - "custom": the full path to the ```.so``` file.
- input (optional)
    - The tensor/tensors dimension for the input.
    - You may omit this and let the plugin determine in runtime.
    - If this is specified, it may act as "assert" so that you can ensure the dimensions of input tensors. Or, it may also act as a specifier if there is any ambiguity.
- inputtype (optional)
    - The element type(s) for the input tensor/tensors.
    - You may omit this and let the plugin determine in runtime.
    - If this is specified, it may act as "assert" so that you can ensure the dimensions of input tensors. Or, it may - output
    - The tensor/tensors dimension for the output.
    - You may omit this and let the plugin determine in runtime.
    - If this is specified, it may act as "assert" so that you can ensure the dimensions of output tensors. Or, it may also act as a specifier if there is any ambiguity.
- outputtype
    - The element type(s) for the output tensor/tensors.
    - You may omit this and let the plugin determine in runtime.
    - If this is specified, it may act as "assert" so that you can ensure the dimensions of output tensors. Or, it may - custom
    - If there is any additional properties to be supplied to the framework, you may specify such with ```custom``` property.
    - Note that the property value of ```custom``` is directly forwarded to the corresponding ```.so``` model.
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