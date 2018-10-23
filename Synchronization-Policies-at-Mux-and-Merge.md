* Related maintainers: @jijoongmoon @jaeyun-jung 

There are multiple synchronization policies for tensor_mux and tensor_merge.
Note that timestamping policies may be included.

== slowest (default)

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

== fastest
(Design WIP)

== ...