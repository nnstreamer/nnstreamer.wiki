# Obsoleted Document. Need Updates.

# [tensor_converter](https://github.com/nnsuite/nnstreamer/blob/master/gst/tensor_converter/README.md)
### Input
One sink pad of
1. video/x-raw (RGB, BGRx, GRAY8)
    - It is recommended to have 4 x N for width.
2. audio/x-raw
3. text/x-raw **(WIP)**

### Output
One source pad of
1. other/tensor for video/x-raw
    - type = uint8
    - dimension = #colorbytes : width : height ( array[height][width][#colorbytes] ).
2. other/tensor for audio/x-raw
    - type = uint8/int8/uint16/int16 depending on incoming media stream
    - dimension = #channels : #frames-per-tensor ( array[#FPT][#Ch] ).
        - Frames-per-tensor (FPT) is the property value, whose default is 1.
        - FPT > 1 means that there will be multiple samples for each instance of tensor.
3. other/tensor for text/x-raw. **(WIP)**

### Properties
- silent
    - TRUE (default): no debug print out.
    - FALSE: a lot of debug print out
- frames-per-tensor
    - FPT value. The default value is 1.
    - It is possible to set it 2 or larger for video/x-raw as well. (Need to verify: @jaeyun-jung )

# [tensor_filter](https://github.com/nnsuite/nnstreamer/blob/master/gst/tensor_filter/README.md)
### Input
One sink pad of either
1. other/tensor
2. other/tensors **(WIP)**
### Output
One source pad of either
1. other/tensor
2. other/tensors **(WIP)**
### Properties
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

# [tensor_sink](https://github.com/nnsuite/nnstreamer/blob/master/gst/tensor_sink/README.md)
### Input
One sink pad either of
1. other/tensor
2. other/tensors
### Output
N/A
### Properties
- silent
    - TRUE (default): no debug print out.
    - FALSE: a lot of debug print out
- signal-rate
    - The number of new data signals per second. 0: unlimited. max 500. (Default value is 0.)
    - If signal-rate is larger than 0, tensor_sink will calculate the time to emit a signal with this value.
- emit-signal
    - The flag to emit the signals for new data, stream start, and eos. (TRUE/FALSE, default TRUE)

# [tensor_transform](https://github.com/nnsuite/nnstreamer/blob/master/gst/tensor_transform/README.md)
### Input
1 x other/tensor
### Output
1 x other/tensor
### Properties
- silent
    - TRUE (default): no debug print out.
    - FALSE: a lot of debug print out
- mode
    - The mode to operate.
        - dimchg: Change dimensions
        - typecast: Convert element types of a tensor
        - arithmetic: Apply arithmetic operations to the elements of a tensor
        - transpose: Transpose the dimensions of a tensor
- option
    - Additional operations for the operating mode.
    - For the following modes, "option" is supposed to have:
        - ```mode = dimchg```, How to change the dimension, which rank is going to be inserted to where.
            - E.g., ```mode=dimchg,option=0:2``` will do ```[H][W][C] ==> [C][H][W]```, which is equivalent to ```C:W:H ==> W:H:C```.
            - @jijoongmoon has reported that this is not reliable. He will later report with the failng cases.
        - ```mode = typecast```, The target type. ```uint8, int8, ...```
            - @hello-ahn If you need additional operations for type-casting, you may add additional options.
            - E.g., "option=float,normalize1bp" to do uint8/0 --> -1.0 / uint8/255 --> +1.0 / ...
        - ```mode = arithmetic```, The operators to be applied.
            - ```add:N```, ```mul:N```. N is the operand.
        - ```mode = transpose```, The dimension values for transpose
            - ```A:B:C:D``` (@jijoongmoon: please elaborate)
# [tensor_mux](https://github.com/nnsuite/nnstreamer/tree/master/gst/tensor_mux) (NO README)
### Input
Request pads (up to 16 for default GST configuration) of other/tensor
### Output
1 x other/tensors (The number of tensor in tensors is determined by the number of sink pads)
### Properties
- silent
    - TRUE (default): no debug print out.
    - FALSE: a lot of debug print out

# [tensor_demux](https://github.com/nnsuite/nnstreamer/tree/master/gst/tensor_demux) (NO README)
### Input
1 x other/tensors
### Output
Request pads (up to 16) of other/tensor. (The number of pads is determined by the number of tensor-s in tensors and tensorpick property)
### Properties
- silent
    - TRUE (default): no debug print out.
    - FALSE: a lot of debug print out
- tensorpick
    - Specify which tensor-s to be chosen and sent via source pads.
    - Users may specify the list of tensors with comma(,) separated string: e.g., "tensorpick=0,1,4"

# tensor_merge
**TBD**

# [tensor_split](https://github.com/nnsuite/nnstreamer/tree/master/gst/tensor_split) (NO README)
### Input
1 x other/tensor as always sink pad
### Output
Request source pads of other/tensor. The number of pads is determined by the tensorseg property.
### Properties
- silent
    - TRUE (default): no debug print out.
    - FALSE: a lot of debug print out
- tensorseg
    - Specifies how the given tensor is divided into multiple instances of tensor.
    - Its format is comma (,) separated dimensions. Note that other characters ("," ";" "/") are supported as a separator as well. Dimensions are colon (:) separated numbers. Thus, the values look like this: ```1:100:100:2,1:100:100:1```, which separated ```1:100:100:3``` into ```1:100:100:2```(src0) and ```1:100:100:3```(src1)

- tensorpick

# [tensor_aggregator](https://github.com/nnsuite/nnstreamer/blob/master/gst/tensor_aggregator/README.md)
### Input
1 x other/tensor
### Output
1 x other/tensor
### Properties
- silent
    - TRUE (default): no debug print out.
    - FALSE: a lot of debug print out
- frames-in
    - The number of frames in incoming buffer. (Default value is 1.)
- frames-out
    - The number of frames in outgoing buffer. (Default value is 1.)
- frames-flush
    - The number of frames to flush. (Default value is 0.)
    - If set 0 (default value), all outgoing frames will be flushed.
- frames-dim
    - The dimension index of frames in tensor.
    - tensor_aggregator will change the dimension of outgoing tensor with this value.
- concat
    - The flag to concatenate output buffer with the axis ```frames-dim```. (TRUE/FALSE, default TRUE)

# tensor_load
**TBD**

# tensor_save
**TBD**

# tensor_source
**TBD**

# tensor_ros_sink
**TBD**