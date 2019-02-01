```
$ gst-launch-1.0 v4l2src name=cam_src ! videoconvert ! video/x-raw,width=640,height=480,format=RGB,framerate=30/1 ! tee name=t ! queue leaky=2 ! tensor_converter ! tensor_filter framework="tensorflow-lite" model="imagenet.tflite" ! tensor_dec mode="labeling" resource="labels.txt" ! txt. t. ! queue ! textoverlay name=txt ! autovideosink
```
The imagenet result (label) is shown over the live-stream video of the default camera.
```
[CAM] --> [VIDEOCONVERT] --> [TEE] +-> [QUEUE leaky] --> [tensor_converter] --> [tensor_filter (imagenet)] --> [tensor_decoder (labeling)] --> [TEXTOVERLAY] --> [AUTOVIDEOSINK]
                                   |                                                                                                                ^
                                   |                                                                                                                |
                                   +--> [QUEUE] ----------------------------------------------------------------------------------------------------+
```


Note that many video-sink elements depend on the software platforms (UI stacks and OS) for their correct behaviors.
Test with different video sink elements to find the suitable element for your environment.