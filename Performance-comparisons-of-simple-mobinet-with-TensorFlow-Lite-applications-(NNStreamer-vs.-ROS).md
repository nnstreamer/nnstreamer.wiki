## 1. Application descriptions

- NNStreamer 
```
v4l2src [USB-CAM 1920x1080] -- videoconvert -- tee (optional) -- queue -- textoverlay -- fpsdisplaysink
                                                |                                                
                                                -- queue -- videoscale [224x224] -- videoconvert [RGB]-- tensor_converter -- tensor_filter [Mobinet w/ TF Lite] -- tensor_sink -> [APP Print Out]
```
- ROS
```
usb_cam_node [USB-CAM 1920x1080] (pub) -------- /usb_cam/image_raw ----------------------> (sub) viewer_node (optional)
                                   |                                                         ^
                                   |                                                         |
                                   |                                                         |
                                   |                                                       (pub) /tflite_mobinet_node_handle/mobinet_result                                                           
                                   |                                                         | 
                                 (pub) -------- /usb_cam/image_raw --------> (sub) tflite_mobinet_node
```

## 2. Performance comparisons:  FPS/CPU time during 10 minutes of running Mobinet 
#### 2-1. The case of simplified pipelines (w/o fpsdisplaysink or viewer_node)

- ROS
   - **2295** frames are processed
   - Average FPS: 3.83
   - CPU utilization: **about 22%**
![ros-based](https://user-images.githubusercontent.com/2772376/45871609-da659780-bdc8-11e8-9b55-c81902019283.png)
   - CPU time: (user + sys) / real = 1.02914368 
```bash
       real	10m0.336s
       user	10m6.086s
        sys     0m11.746s
```  
- NNStreamer 
    - In order to fairly compare with the ROS application, the pipeline described in "1. Application descriptions" is simplified for this experiments as follows:
```v4l2src [USB-CAM 1920x1080] -- videoconvert [RGB] -- videoscale [224x224] -- tensor_converter -- tensor_filter [Mobinet w/ TF Lite] -- tensor_sink -> [APP Print Out]```
   - **1996** frames are processed
   - Average FPS: 3.33
   - CPU utilization: **about 12%**
![nnstreamer-based](https://user-images.githubusercontent.com/2772376/45871593-cc177b80-bdc8-11e8-897c-32b53dba474c.png)
   - CPU time: (user + sys) / real = 0.936108482
```bash
       real	10m0.064s
       user	9m21.489s
        sys     0m0.236s
```

#### 2-2. The case of pipelines with fpsdisplaysink or viewer_node as described in "1. Application descriptions"

- ROS
   - **2253** frames are processed
   - Average FPS: 3.76 [Average FPS of viewer is 30.]
   - CPU utilization: **about 28%**
![ros-based_w_viewer](https://user-images.githubusercontent.com/2772376/45876653-2ec34400-bdd6-11e8-956a-252d87d22d5e.png)
   - CPU time of tflite with mobinet node: (user + sys) / real = 1.031172448
   ```bash
       real	10m0.402s
       user	10m8.613s
        sys        0m10.505s
   ```
   - CPU time of viewer node: (user + sys) / real = 0.301516363
   ```bash
       real	10m3.022s
       user	2m37.111s
        sys        0m24.710s
   ``` 
   - CPU time of USB cam node: (user + sys) / real = 0.444954372
   ```bash
       real	10m3.354s
       user        3m46.431s
        sys        0m42.034s
   ```
- NNStreamer 
   - **2103** frames are processed 
   - Average FPS: 3.51 [Average FPS of viewer is 21.05. (BUG? Refer #546)]
   - CPU utilization: **about 16%**
![nnstreamer-based_w_viewer](https://user-images.githubusercontent.com/2772376/45877677-a181ee80-bdd9-11e8-9e01-e19ee5b437e2.png)
   - CPU time: (user + sys) / real = 1.164242481
```bash
       real	10m0.064s
       user	11m30.961s
        sys     0m7.659s
```

## 3. Performance comparisons varying with plugin properties: FPS/CPU time during 10 minutes of running Mobinet
#### 3-1. The case when the QoS properties of tensor_filter and tensor_sink are set to false (with fpsdisplaysink)
- NNStreamer 
   - **2366** frames are processed 
   - Average FPS: 3.95 [Average FPS of viewer is (mostly) 0, 1.3X or 1.9X.]
   - CPU utilization: **about 14%**
![nnstreamer-based_qos](https://user-images.githubusercontent.com/2772376/46124004-76295480-c25c-11e8-9f20-abc7f2679d16.png)
   - CPU time: (user + sys) / real = 1.045303884
```bash
       real	10m0.081s
       user	10m27.011s
        sys     0m0.256s
```  

#### 3-2.  The case when the max-size-buffers property of queue (tensor_* line) is set to 1 (with fpsdisplaysink)
- NNStreamer 
   - **2101** frames are processed 
   - Average FPS: 3.51 [Average FPS of viewer is 10.51.]
   - CPU utilization: **about 14%**
![nnstreamer-based_q1](https://user-images.githubusercontent.com/2772376/46123498-e4204c80-c259-11e8-8951-df5260785a20.png)
   - CPU time: (user + sys) / real = 1.050551425
```bash
       real	10m0.082s
       user	10m27.073s
        sys     0m3.344s
``` 

#### 3-3. The case when the QoS properties of tensor_filter/tensor_sink are set to false and the max-size-buffers property of queue (tensor_* line) is set to 1 (with fpsdisplaysink)
- NNStreamer 
   - **2315** frames are processed 
   - Average FPS: 3.87 [Average FPS of viewer is (mostly) 0 or 1.93.]
   - CPU utilization: **about 13%**
![nnstreamer-based_qos](https://user-images.githubusercontent.com/2772376/46120584-4cb3fd00-c24b-11e8-837e-3c2ab23c5516.png)
   - CPU time: (user + sys) / real = 1.033723668
```bash
       real	10m0.083s
       user	10m20.084s
        sys     0m0.236s
```  