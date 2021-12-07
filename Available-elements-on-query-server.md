Multiple `tensor_query_client` can connect to the query server. The `query_serversrc` add a unique client ID (given by the query server) to the meta of the GstBuffer to distinguish clients. If there is an element that does not copy meta information, the `tensor_query_serversink` cannot send it to the client because it does not know which client receive the buffer.  
Not all elements have been tested because there are many elements in the gstreamer. If you find an element to modify or add, please modify it.

|   | Elements |
|---|---|
|__Available elements__| tensor_* elements, videoconvert, videoscale, tee, queue  |
|__Not Available elements__| compositor |