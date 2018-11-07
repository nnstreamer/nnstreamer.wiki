* Related maintainers: @jijoongmoon @jaeyun-jung 

There are multiple synchronization policies for tensor_mux and tensor_merge.
They are based on PTS ( presentation timestamp in nanoseconds (as a GstClockTime) ) and assume that every tensor buffer has PTS and can be accessed by GST_BUFFER_PTS(buf).

However, there is stream which does not have PTS such as application/octet-stream, then tensor_converter generate timestamp and set PTS. If framerate is given, then tensor_converter generate proper PTS with framerate. For the case without framerate, then it generates PTS with running time which is calculated as absolute-time - base-time.

Currently, three synchronization policies are implemented. 

# No Synchronization : Default

With "nosync" mode, it merge or mux tensors in an order of updated. 
Just merge/mux buffers from pads without concern of synchronization. First comes, first merge/mux.

For the case of merge/mux element which has three pads with different framerate (30/1, 20/1,10/1), it push merged or muxed buffer as below.

```
    *srcpad0        *srcpad1        *srcpad2
       0               0               0     
    33333333        50000000      1000000000 
    66666666       100000000      2000000000 
    99999999       150000000      3000000000 
   133333332       200000000      4000000000 
   166666666       250000000      5000000000 
   199999999       300000000      6000000000
   233333331       350000000      7000000000 
   266666666       400000000      8000000000 
   299999997       450000000      9000000000 
```

# Slowest

"Slowest" policy (sync_mode=slowest) synchronize tensors based on slowest timestamp among pads.

Finding slowest timestamp among pads and used as base timestamp. It drops buffers which is earlier than this base timestamp. However if the difference with timestamp of previous buffer is smaller than with current buffer, then previous buffer is used.
For the case of three pad with different framerates, It merged/muxed

```
    srcpad0         srcpad1         *srcpad2
       0               0               0     
    99999999       100000000      1000000000 
   199999999       200000000      2000000000
   299999997       300000000      3000000000 
```

As you can see, second and third buffers of srcpad0 are dropped. Because it is smaller than slowest pts (100000000). For the case of 99999999 PTS of srcpad0, it is taken even if it is also smaller than slowest pts. That is because difference with slowest pts ( 100000000 - 99999999 ) is smaller than of next buffer (133333333 - 100000000).

# BasePad
  
The other is "Base Pad" policy (sync_mode=basepad sync_option=pad#:duration). Base timestamp is decided with designated pad which is given by user with sync_option.

Sync_option consists of two variables and first denotes the base pad number and second is duration in nanoseconds ( as a GstClockTime ). In this policy, every buffer which has pts is within duration from base time stamp is merged/muxed. For the case of buffer with greater pts than base timestamp plus duration, previous buffer is going to used instead. 

Test case with "sync_mode=basepad sync_option=0:33333333" is below,

```
    *srcpad0        srcpad1         srcpad2
       0               0               0     
    33333333        50000000           0     
    66666666        50000000           0    
    99999999       100000000      1000000000 
   133333332       150000000      1000000000
   166666666       150000000      1000000000
   199999999       200000000      2000000000
   233333331       250000000      2000000000
   266666666       250000000      2000000000 
   299999997       300000000      3000000000
```

The base timestamp is 0, so that every buffer of srcpad0 is pushed to downstream.


