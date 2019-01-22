###  NNStreamer in Training & Deploy Neural Network Model for Edge Device

NNStreamer can be base framework in the Cloud and Edge Configuration for neural network. 

Usually cloud system has heavy resources with intensive calculation for the training Neural Network Model for Edge Device. In other hand, limited resources are in edge device which includes light neural network model usually compressed with quantization or prunig, which means less accurate usually. It is quite natural that we need to find balance between accuracy and resources somehow. One of the good example is re-training quantized or prunned model to get better accuracy. Another way to improve accuracy is data. If you have more data, then that means more chance to improve but it is hard to collect data. Moreover, manual process is required to tag for each data to use training set.

This issues focus more on the second way rather than first. When we look in to the system little carefully, we can collect the data which distinguished true at the edge device easily by sending to the cloud server with tcpclient and tcpserver plugins. After that cloud server just handle right way to store or use it. Even though collected data could not be 100% guaranteed (because it is the output from less accurate neural network model), it could be used for re-taining in the cloud after better neural network model confirmed if it is really right one. By this way, we can collect more data as the time goes on and it really helps to generate better small neural network.

NNStreamer can manages the whole data stream of this kind of system and deploy new generated small neural network easily. The best of all, this kind of system works automatically including inference and training, only a few limited cases needs manual help.

The configuration is in the picture below.

<p align="center"><img src="https://raw.githubusercontent.com/jijoongmoon/pictures/master/Re-training.png" width=60%></p>

 If you have any ideas to improve or verify this concept, please leave messages.