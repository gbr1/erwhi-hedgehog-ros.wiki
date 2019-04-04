This wiki page shows you how to install Ros Kinetic Kame and all required packages to get Erwhi robot working.
<br>
## 1. Install Ubuntu 16.04 LTS on your Up Squared
## 2. Install kernel ppa and extra for your Up Squared
## 3. Install linux headers
Open a terminal and type:<br>
`sudo apt-get install linux-headers-4.15.0-37-generic` <br>
`sudo ln -s /usr/src/linux-headers-4.15.0-37-generic/ /lib/modules/4.15.0-37-generic/build` <br>
## 4. Install librealsense2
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
`cd ~/`<br>
`sudo nano .bashrc`<br>
nano editor will open in terminal.<br>
At the end of file type or paste (shift+ctrl+v): <br>
`source ~/catkin_ws/devel/setup.bash`<br>
close nano saving modifications (ctrl+x and -> y -> enter) <br>
Close your terminal to be these modifications effective.
## 7. Clone repositories
Open terminal and just type:<br>
`cd ~/catkin_ws/src`<br>
`git clone https://github.com/gbr1/erwhi-hedgehog-ros.git`<br>
`git clone https://github.com/gbr1/sengi_ros.git`<br>
`git clone https://github.com/gbr1/bosch_imu_driver.git`<br>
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