This wiki page shows you how to install Ros Kinetic Kame and all required packages to get Erwhi robot working.

## 1. Install Ubuntu 16.04 LTS on your Up Squared
On your pc downlaod: <br>
[http://releases.ubuntu.com/16.04/ubuntu-16.04.5-desktop-amd64.iso](http://releases.ubuntu.com/16.04/ubuntu-16.04.5-desktop-amd64.iso) <br>
Then using [etcher.io](https://etcher.io) flash a usb pendrive.<br>
Connect your bootable usb pendrive to Erwhi UP Squared and turn on your UP.<br>
***Note:*** _During installation use " **erwhi** " as user name and " **erwhi-robot** " as pc name to use all_ tutorials in copy and paste way.
## 2. Install kernel ppa and extra for your Up Squared
### 2.1 Add up repository
Open terminal and type:<br>
`sudo add-apt-repository ppa:ubilinux/up`
### 2.2 Remove kernel
`sudo apt update`<br>
`sudo apt-get autoremove --purge 'linux-.*generic'`<br>
when asked "abort removing kernel" switch to ***NO*** and remove kernel.<br>
### 2.3 Install Up kernel
`sudo apt-get install linux-image-generic-hwe-16.04-upboard`<br>
### 2.4 Install updates
***NOTE***: _don't upgrade to Ubuntu 18.04_<br>
`sudo apt dist-upgrade -y`<br>
and reboot:<br>
`sudo reboot`
### 2.5 Check your kernel
Open terminal and type:<br>
`uname -a`<br>
You should see:<br>
_Linux upsquared-UP-APL01 4.15.0-37-generic #40~upboard03-Ubuntu SMP Wed Dec 12 16:21:24 UTC 2018 x86_64 x86_64 x86_64 GNU/Linux_
### 2.6 Install extras
`sudo apt install upboard-extras` <br>
then: <br>
`sudo usermod -a -G gpio erwhi` <br>
`sudo usermod -a -G leds erwhi` <br>
`sudo usermod -a -G spi erwhi` <br>
`sudo usermod -a -G i2c erwhi` <br>
`sudo usermod -a -G dialout erwhi` <br>
`sudo reboot`<br>
***NOTE:*** _If you called your "user" differently please change erwhi with your user name in previous commands._
## 3. Install linux headers
Open a terminal and type:<br>
`sudo apt-get install linux-headers-4.15.0-37-generic` <br>
`sudo ln -s /usr/src/linux-headers-4.15.0-37-generic/ /lib/modules/4.15.0-37-generic/build` <br>
## 4. Install librealsense2
In your terminal type: <br>
`sudo apt-key adv --keyserver keys.gnupg.net --recv-key C8B3A55A6F3EFCDE || sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-key C8B3A55A6F3EFCDE` <br>
`sudo add-apt-repository "deb http://realsense-hw-public.s3.amazonaws.com/Debian/apt-repo xenial main" -u` <br>
So you added Intel Realsense repository.<br>
Now install this packages: <br>
`sudo apt-get install librealsense2-dkms` <br>
`sudo apt-get install librealsense2-utils` <br>
`sudo apt-get install librealsense2-dev` <br>
`sudo apt-get install librealsense2-dbg` <br>
To test your installation type:<br>
`modinfo uvcvideo | grep "version:"`<br>
in results **realsense** word should appear.<br>
By typing `realsense-viewer`, realsense environmnent will be opened and you can check if your D435 works correctly. <br>
## 5. Install ROS Kinetic Kame
### 5.1 Configure your Ubuntu repositories
Configure your Ubuntu repositories to allow ***restricted***, ***universe***, and ***multiverse***. <br>
On a fresh Ubuntu installation these accesses are already allowed.
### 5.2 Setup your sources.list
In terminal type:<br>
`sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'`
### 5.3 Set up your keys
Now type:<br>
`sudo apt-key adv --keyserver hkp://ha.pool.sks-keyservers.net:80 --recv-key 421C365BD9FF1F717815A3895523BAEEB01FA116`
### 5.4 Install
Type:<br>
`sudo apt-get update`<br>
`sudo apt-get install ros-kinetic-desktop-full`<br>
If you want to see all installed ROS packages, just type:<br>
`apt-cache search ros-kinetic`
### 5.5 Initialize rosdep
Type:<br>
`sudo rosdep init` <br>
then:<br>
`rosdep update`<br>
### 5.6 Setup environment
Now we should source Ros setup in bashrc file:<br>
`echo "source /opt/ros/kinetic/setup.bash" >> ~/.bashrc` <br>
`source ~/.bashrc` <br>
When you open a new terminal after closing the one you are using, ROS environment will be setup. <br>
If you want to setup also your actual terminal window:<br>
`source /opt/ros/kinetic/setup.bash`
### 5.7 Dependencies for building packages
Install typing:
`sudo apt install python-rosinstall python-rosinstall-generator python-wstool build-essential`
## 6. Create a workspace
Open a new terminal and type: <br>
`mkdir -p ~/catkin_ws/src` <br>
`cd ~/catkin_ws/` <br>
`catkin_make`<br>
Your workspace is ***catkin_ws*** and you must put all source files in ***~/catwin_ws/src*** <br>
Now you should add to ***.bashrc*** your development folder: <br>
`echo "source ~/catkin_ws/devel/setup.bash" >> ~/.bashrc`<br>
`source ~/.bashrc`<br>
Close your terminal to be these modifications effective.
## 7. Clone repositories
Open terminal and just type:<br>
`cd ~/catkin_ws/src`<br>
Clone Erwhi packages:<br>
`git clone https://github.com/gbr1/erwhi-hedgehog-ros.git`<br>
Clone Sengi packages:<br>
`git clone https://github.com/gbr1/sengi_ros.git`<br>
Clone Imu packages:<br>
`git clone https://github.com/gbr1/bosch_imu_driver.git`<br>
Clone Intel Realsense packages:<br>
`git clone https://github.com/intel-ros/realsense.git` <br>
## 8. Make and install
Now:<br>
`cd ..`<br>
install all ros dependencies: <br>
`rosdep install --from-paths src --ignore-src -r -y` <br>
make Erwhi packages: <br>
`catkin_make -DCATKIN_ENABLE_TESTING=False -DCMAKE_BUILD_TYPE=Release` <br>
install Erwhi packages: <br>
`catkin install`
## 9. Test
Type:<br>
`roslaunch erwhi_bringup bringup.launch` <br>
If everything works your setup is finished.