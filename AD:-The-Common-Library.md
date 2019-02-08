# OBSOLETE. UPDATE REQUIRED


# Introduction

All common functions including tensor manipulating functions are supposed to be defined in ```/common/``` and declared in ```/include/```. If such functions are to be exported to third parties, the declaration should be in header files included in the development packages. Such header files (exported headers) can be referred in the standard deployment script (.spec) and the standard build and install scripts (CMakeLists.txt).

# ```tensor_typedef.h```

The type definitions for other/tensor* are located here. Applications and custom plugin developers are supposed to refer this.

# ```tensor_meta.h```

This is supposed to support multi-tensor concept. We need to clean up things around this. (After SPRINT 1811B. @jijoong-moon)

# ```tensor_common.h```

Most tensor manipulating functions are declared here.

# ```tensor_filter_custom.h```

The custom .so plugins for ```tensor_filter::custom``` are required to refer this header. The custom plugin developers **should** implement the function prototypes (vfuncs) declared in this header file.

# To be migrated

```tensor_filter_tensorflow_core.h``` and ```tensor_filter_tensorflwo_lite_core.h``` are to be moved to ```/gst/tensor_filter/``` because they are not supposed to be valid for plugins other than ```tensor_filter```.
