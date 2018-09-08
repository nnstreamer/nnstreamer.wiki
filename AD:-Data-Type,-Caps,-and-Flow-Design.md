# GStreamer data types (pad capabilities)

All NNStreamer's GStreamer data types as pad capabilities (```other/tensor*```) have the following common rules

1. In each buffer, there is only ONE frame. That is for each buffer, with the type of ```other/tensor```, there is only one instance of tensor for each buffer at any time. There cannot be multiple tensors in each buffer.
2. The data types do not hold data semantics. Filters should NOT try to determine data semantics (e.g., is it a video?) dynamically based solely on the dimensions, framerates, or element types of the data types. However, if a filter has additional information available including property values from pipeline developers or users, a filter may determine data semantics. For example, ```tensor_decoder``` transforms ```other/tensor``` stream into ```video/x-raw``` or ```video/text``` depending on the property values.


## other/tensor

(WIP. Need to verify specifics)

The GST pad capability has the following structure:
```
other/tensor
    framerate: %u/%u   # We are still unsure how to handle framerate w/ filters.
    rank: [1, 4]  # We are now discussing the fate of this. This may be removed with v0.0.2 release
    dim1: %u
    dim2: %u
    dim3: %u
    dim4: %u      # We support up to 4th dimensions only. Supporting higher arbitrary dimension is TBD item.
    type: { uint8, int8, uint16, int16, uint32, int32, uint64, int64, float32, float64 }
```

The buffer with offset 0 looks like the following with ```dim1=2, dim2=2, dim3=2, dim4=2```:

|      |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |
| ---- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| dim4 | 0 |||||||| 1 |
| dim3 | 0 |||| 1 |||| 0 |||| 1
| dim2 | 0 || 1 || 0 || 1 || 0 || 1 || 0 || 1 | 
| dim1 | 0 | 1 | 0 | 1 | 0 | 1 | 0 | 1 | 0 | 1 | 0 | 1 | 0 | 1 | 0 | 1 |
| offset/type=uint8 | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 |
| offset/type=uint16 | 0 | 2 | 4 | 6 | 8 | 10 | 12 | 14 | 16 | 18 | 20 | 22 | 24 | 26 | 28 | 30 |



## other/tensors
## other/tensorsave
# Rules of stream w/ other/tensor*
# Data semantics
# Frames per buffer


WIP.