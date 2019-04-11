Check steps in this [wiki](https://github.com/gbr1/erwhi-hedgehog-ros/wiki/Setup-AWS-for-Erwhi-Simulation) page.<br>
If you have done all these steps you can proceed.<br>

# 1. Create a Development Environment
1. Go to [AWS RoboMaker](console.aws.amazon.com/robomaker).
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
# 3. Build Erwhi workspace
1. **update** ros dependencies typing:<br>
`rosdep update`<br>
2. **install all dependencies** required to build Erwhi workspace:<br>
`rosdep install --from-paths src --ignore-src -r -y`<br>
3. build:<br>
`cd ..`<br>
`colcon build`<br>
4. source environment:<br>
`source install/setup.sh`<br>

