
# OBSOLETE! REWRITE REQUIRED!


Header for other/tensorsave
When it is stripped and decoded, it may become "other/tensor" or "other/tensors".

The other/tensorsave file format may be used to store in-the-middle data of a stream with nnstreamer
or as a debugging data (for golden test for example).
```
Header-0: The first 20 bytes, global header
=============================================================================================================
|    8 bytes               |   4 bytes         |    4 bytes                  | 4 bytes                      |
| The type header          | Protocol Version  | Number of tensors per frame | Frame size in bytes          |
|           "TENSORST"     |    (uint32) 1     |  (uint32) 1~16 (N)          | (uint32) 1 ~ MAXUINT (S)     |
|                          |                   | (v.1 supports up to 16)     | Counting data only (no meta) |
=============================================================================================================
|    20 bytes. RESERVED in v1.                                                                              |
=====================================================================================================================
| Header-1: Following Header-1, Description of Tensor-1 of each frame (40 bytes)                                    |
| 4 bytes                           | 4 bytes              | 4 bytes | 4 bytes | 4 bytes | 4 bytes | 16 bytes       |
| Element Type (enum)               | RANK (uint32)        | Dim-1   | Dime-2  | Dim-3   | Dim-4   | Name in string |
| "tensor_type" in tensor_typedef.h | v.1 supports 1 to 4. |         |         |         |         |                |
=====================================================================================================================
| ...                                                                                                               |
=====================================================================================================================
| Header-N                                                                                                          |
=====================================================================================================================
Data of frame-1, tensor-1 starts at the offset of (40 + 40 x N).
Data of frame-1, tensor-i starts at the offset of (40 + 40 x N + Sum(x=1..i-1)(tensor_element_size[tensor-type of Tx] x dim1-of-Tx x dim2-of-Tx x dim3-of-Tx x dim4-of-Tx)).
...
Data of frame-F, tensor-1 starts at the offset of (40 + 40 x N + S x (F - 1))
...
Assert (S = Sum(x=1..N)(tensor_element_size[tensor-type of Tx] x dim1-of-Tx x dim2-of-Tx x dim3-of-Tx x dim4-of-Tx))
```
