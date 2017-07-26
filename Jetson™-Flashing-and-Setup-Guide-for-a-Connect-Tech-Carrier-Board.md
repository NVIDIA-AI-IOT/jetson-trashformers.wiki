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

* Enter in your admin password, and in the next window, select the Jetson TX2
![jet2](https://github.com/NVIDIA-Jetson/jetson-trashformers/blob/master/images/jetpack2.png)

* Select the L4T OS and any other packages you want
![jet3](https://github.com/NVIDIA-Jetson/jetson-trashformers/blob/master/images/jetpack3.png)

* After the download and installation are complete, close JetPack
```
Do NOT finish flashing the target Jetson™ 
```

## Connect Tech Support Package Setup
* Go this [this link](http://connecttech.com/product/orbitty-carrier-for-nvidia-jetson-tx2-tx1/) and download the L4T support package from Connect Tech
* Copy the CTI-L4T-V###.tgz package into <JetPack_install_dir>/64_TX2/Linux_for_Tegra_tx2/

* Extract the BSP:
```
tar -xzf CTI-L4T-V###.tgz
```
(replacing ### with your file name)

* Enter the CTI-L4T directory:
```
cd ./CTI-L4T
```

* Run the install script as root
```
sudo ./install.sh
```


## Flashing the Jetson™
* Boot the Jetson™ into recovery mode by holding down the Force Recovery button on the Orbitty board and then pressing either power or reset
    * You can check the status by typing **lsusb** in terminal and checking for a Nvidia device
* Flash from the <JetPack_install_dir>/64_TX2/Linux_for_Tegra_tx2/ directory:
```
sudo ./flash.sh orbitty mmcblk0p1
```
(Replacing "orbitty" with whichever Connect Tech carrier board you have)
* Wait for the process to finish and reboot