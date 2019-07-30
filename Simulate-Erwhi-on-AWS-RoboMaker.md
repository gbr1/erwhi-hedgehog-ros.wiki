Check steps in this [wiki](https://github.com/gbr1/erwhi-hedgehog-ros/wiki/Setup-AWS-for-Erwhi-Simulation) page.<br>
If you have done all these steps you can proceed.<br>

# 1. Create a Development Environment
1. Go to [AWS RoboMaker](https://console.aws.amazon.com/robomaker).
2. Check if your **region** is correct.
3. Click on "**Development environments**"
4. Click on **Create environment**
5. Give a **name** to the environment (e.g. _erwhi-env_)
6. Choose an **instance type**, default is m4.large
7. Select **VPC** and **Subnets**
8. Press on **Create**

# 2. Setup your environment
1. Click on your environment (e.g. _erwhi-env_) and then press to **Open environment**, Cloud9 will open
2. We need to create a **ROS workspace** so in terminal tab type:<br>
`mkdir -p erwhi_ws/src`<br>
3. Now we need to **install dependencies for Intel Realsense D435 ROS package**.  Follow [this](https://github.com/IntelRealSense/librealsense/blob/master/doc/distribution_linux.md#installing-the-packages) guide referencing Ubuntu 16.04 and install all packages.
# 3. Clone repositories
1. In terminal tab type:<br>
`cd erwhi_ws/src`<br>
2. Now type:<br>
`git clone https://github.com/gbr1/erwhi-hedgehog-ros.git`<br>
`git clone https://github.com/gbr1/sengi_ros.git`<br>
`git clone https://github.com/gbr1/bosch_imu_driver.git`<br>
`git clone https://github.com/intel-ros/realsense.git`<br>
# 4. Build Erwhi workspace
1. **update** ros dependencies typing:<br>
`cd ..`<br>
`rosdep update`<br>
2. **install all dependencies** required to build Erwhi workspace:<br>
`rosdep install --from-paths src --ignore-src -r -y`<br>
3. build:<br>
`colcon build`<br>
4. source environment:<br>
`source install/setup.sh`<br>
# 5. Bundle and copy to S3
1. Type:<br>
`colcon bundle`<br>
`aws s3 cp bundle/output.tar s3://bucket-source/erwhi.tar`<br>
***NOTE***: edit bucket-source with your bucket name
# 6. Create a simulation application
1. Go back to [RoboMaker dashboard](console.aws.amazon.com/robomaker)
2. Click on **Simulation application** and press on **Create simulation application**
3. Give a name (e.g. _erwhi-sim_)
4. Go to **sources** and add your source path, it should be something like:<br>
`s3://bucket-source/erwhi.tar`<br>
***NOTE***: edit bucket-source with your bucket name
5. Press on **Create**
# 7. Create a Simulation Job
1. Click on **Simulation Job** and then press on **Create simulation job**
2. Choose how many **time** your simulation needs (e.g. _15minutes_)
3. Choose a **robomaker role** (e.g. _erwhi-robomaker_)
4. Add a path for logs and bags, it should be something like:<br>
`s3://bucket-output`<br>
***NOTE***: edit bucket-output with your bucket name
5. Press on **Next**
6. Select **None** for robot application and confirm by pressing **Next**
7. Choose **erwhi-sim** application
8. In **launch package name**, type:
`erwhi_gazebo`<br>
and in **launch file**:
`erwhi_gazebo.launch`<br>
9. Press **Next**
10. **Review** your simulation job, then press **Create**
11. Wait for green **running** label
# 8. Play with Erwhi in Gazebo
You can use same [tutorial](https://github.com/gbr1/erwhi-hedgehog-ros/wiki/Erwhi-and-Gazebo) for standard Gazebo or simply:
* open **gazebo** with a double-click
![aws_gazebo_screenshot](https://user-images.githubusercontent.com/9216366/55979208-ed22b980-5c91-11e9-8cd4-c21092933211.png)
* open **rviz** with a double-click
* in rviz add **RobotModel** and **MapCloud**
* using **2D Nav Goal** Erwhi will reach a position
![aws_rviz_screenshot](https://user-images.githubusercontent.com/9216366/55979277-13485980-5c92-11e9-9bb4-bab9c0f08d85.png)
* to run autonomous navigation open **terminal** with a double-click and type:<br>
`roslaunch erwhi_navigation explore.launch`<br>

