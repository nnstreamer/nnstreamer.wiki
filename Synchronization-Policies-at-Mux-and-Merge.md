* Related maintainers: @jijoongmoon @jaeyun-jung 

There are multiple synchronization policies for tensor_mux and tensor_merge.
This synchronization policies are based on PTS ( presentation timestamp in nanoseconds (as a GstClockTime) ). It assume that every tensor buffer has PTS and can be accessed by GST_BUFFER_PTS(buf). However, there is stream which does not have PTS such as application/octet-stream, then tensor_converter generate timestamp and set PTS.

Currently, three synchronization policies are implemented. 

# No Synchronization ( sync_mode=nosync ) : Default
With "nosync" mode, it merge or mux tensors in an order of updated. 
Just merge/mux buffers from pads without concern of synchronization. First comes, first merge/mux.
When merge/mux element has three pads with different framerate (30/1, 20/1,10/1), it push merged or muxed buffer as below.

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




Default is "no synchronization" which is merge or mux tensors in an order of updated in pad. "Slowest" policy synchronize tensors based on slowest timestamp among pads. Mux/Merge automatically choose slowest time stamp and dropped buffers which is earlier than slowest. However if the difference with timestamp of previous buffer is smaller than with current buffer, then previous buffer is used.
The other is "Base Pad" policy decide base time stamp with specific pad which is given by user with sync_option. Sync_option consists of two variable and first denotes the base pad number and second is duration in nanoseconds ( as a GstClockTime ). In this policy, time stamp of specified pad by user is used as base time stamp and every buffer which has pts which is within duration from base time stamp. If certain pts of buffer is greater than base time stamp plus duration, then previous buffer is going to used instead. 

# No Synchronization (default)

```
          src_0              src_1                 src_2
(Synch) 000000000          000000000             000000000 : merged
(Drop)   33333333
(Drop)   66666666           50000000
(Synch)  99999999          100000000             100000000 : merged
(Drop)  133333333
(Drop)  166666666          150000000
(Synch) 199999999          200000000             200000000 : merged
(Drop)  233333333
(Drop)  266666666          250000000
(Synch) 299999999          300000000             300000000 : merged
    ....
```


* Timestamp policy: (TBD) @jijoongmon: please write.

# fastest
(Design WIP)

# ...