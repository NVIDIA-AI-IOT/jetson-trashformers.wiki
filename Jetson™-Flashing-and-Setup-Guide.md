## JetPack Setup

```
NOTE: Ubuntu 16.04 LTS recommended on for host computer
```
* Download the latest version of Nvidia JetPack (Jetson SDK) [here](https://developer.nvidia.com/embedded/jetpack)
    * If needed, make a Nvidia developer account
* Move the **JetPack-L4T-XX-linux-x64.run** file into any directory and run, replacing the XX with the current version such as 3.1
```
bash ./JetPack-L4T-XX-linux-x64.run
```
* A window should appear with the JetPack installer
![jet1](https://github.com/NVIDIA-Jetson/jetson-trashformers/blob/master/images/jetpack1.png)

* After entering in the admin password, select the Jetson TX2
![jet2](https://github.com/NVIDIA-Jetson/jetson-trashformers/blob/master/images/jetpack2.png)

* Download the L4T OS and any other packages you want
![jet3](https://github.com/NVIDIA-Jetson/jetson-trashformers/blob/master/images/jetpack3.png)

* After download and installation of the files are complete, close JetPack
```
Do NOT finish flashing the target Jetson™ 
```
* Go this [this link](http://connecttech.com/product/orbitty-carrier-for-nvidia-jetson-tx2-tx1/) and download the L4T support package from Connect Tech
* 