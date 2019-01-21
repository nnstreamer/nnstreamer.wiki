1. Stream data transmission performance (low latency, high throughput)
2. Minimized wasted processing in lightweight filters due to heavyweight filters.
    - E.g., ```SOURCE(60FPS) --> [ NN1 (latency=30ms) ] --> ... --> leaky queue --> [ NN2 (latency=300ms) ] --> ...```: In this case, NN1 should not be processing 33FPS as its result is going to be 3FPS anyway. It should be throttled down to 3FPS. If we need additional componetns (queue with small size and leaky-ness) to support such capabilities, we need to state it explicitly and add runtime warning messages so that app writers can implement correctly.
3. There should be no frame/buffer memcpy in the following situations
    - ```tensor_*``` to ```tensor_*``` stream data transmission
    - ```queue``` to ```tensor_*``` and ```tensor_*``` to ```queue``` stream data transmission
    - ```ANY - tensor_converter - tensor_*``` stream with few exceptional cases where data format needs to be converted as well.
Element-to-Queue / Queue-to-element stream data transmission included. (yes.. queue is just yet another element..)
    - ```tee``` to ```tensor_*```s stream data transmission
        - if all ```tensor_*```s attached to ```tee``` do **NOT** execute in-place operations so that their sink pads are kept read-only.
        - TO DEVELOPERS: You need to carefully verify this!
    - ```tensor_*s - tensor_mux - tensor_*``` stream muxing
    - ```tensor_* - tensor_demux - tensor_s*``` stream demuxing
    - Note that ```tensor_*(s) - merge/split/aggregator - tensor_*(s)``` will inevitabily incur memcpys.
4. The easy-to-implement & high-efficiency characteristics of gstreamer applications should **NOT** be deteriorated by **nnstreamer**.
5. The code quality should be kept high enough to be
    - Upstreamable to gstreamer-plugins-good.
    - Readable to external contributors.
6. Independent sub-plugings, run-time attachable/detachable. Independently built.





If you want to suggest additional requirements or refine the requirements, please raise an issue.