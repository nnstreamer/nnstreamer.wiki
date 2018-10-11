* Build Time of NNStreamer: Between x86_64 and armv7l
```bash
--------------------------------
* X86_64(64bit) Build time
invain@mymate:/work/taos/nnstreamer$ time gbs build -A x86_64 --clean
real    2m32.504s
user    1m52.728s
sys     0m10.844s



* armv7l(32bit) Build time
invain@mymate:/work/taos/nnstreamer$ time gbs build -A armv7l --clean
real    9m55.371s
user    9m7.936s
sys     0m14.652s
```
