1. Stream data transmission performance (low latency, high throughput)
2. Minimized wasted processing in lightweight filters due to heavyweight filters.
    - E.g., ```SOURCE(60FPS) --> [ NN1 (latency=30ms) ] --> ... --> leaky queue --> [ NN2 (latency=300ms) ] --> ...```: In this case, NN1 should not be processing 33FPS as its result is going to be 3FPS anyway. It should be throttled down to 3FPS. If we need additional componetns (queue with small size and leaky-ness) to support such capabilities, we need to state it explicitly and add runtime warning messages so that app writers can implement correctly.





WIP. Many More Coming!