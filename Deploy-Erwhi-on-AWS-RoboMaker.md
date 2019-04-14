# 1. Create Erwhi robot in RoboMaker
1. Go to [RoboMaker console](console.aws.amazon.com/robomaker) and check that you are on **right region**
2. Click on **Robots** and then press on **Create robot**
3. Give a **name** (e.g. _erwhi-robot_), choose **X86_64** as architecture.
4. Choose **create new** as greengrass group and choose your **IAM role** (e.g. _erwhi-robomaker-greengrass_)
5. Press **Create**
6. Press on **Download** to save greengrass configurations and a file will be downloaded (e.g. _erwhi-robot-setup.zip_)
7. Click on **Download** referencing **x86_64 Amazon Linux**, a file called ***greengrass-linux-x86_64-***_version_***.tar.gz*** is downloaded

# 2. Setup your real Erwhi robot
1. Attach your **Erwhi robot unit** to a monitor, keyboard and mouse, then proceed.
2. Use a USB pendrive and connect to your Erwhi unit and **copy** files in **Downloads folder**.
***NOTE***: If you worked on a real Erwhi robot you would have got files in **Downloads folder** 
3. **Uncompress** files on Erwhi
4. Open a **terminal** and type:<br>
`sudo mv ~/Downloads/greengrass /`<br>
5. Copy files from folder _erwhi-robot-setup/certs_ into **/greengrass/certs**
6. Using terminal type:<br>
`cd /greengrass/certs`<br>
`sudo wget -O root.ca.pem https://www.amazontrust.com/repository/AmazonRootCA1.pem`<br>
last command download a file called **root.ca.pem**, you can check if this file is not empty typing:<br>
`cat root.ca.pem`
7. Create a gcc_user on Erwhi robot, so open **terminal**:<br>
`sudo adduser --system ggc_user`<br>
`sudo addgroup --system ggc_group`<br>
`sudo usermod -a -G dialout ggc_user`<br>
`sudo usermod -a -G leds ggc_user`<br>
`sudo usermod -a -G video ggc_user`<br>
and then **reboot**:<br>
`sudo reboot`<br>
8. Now create **udev rules**:<br>
`cd /etc/udev/rules.d`<br>
then:<br>
`sudo nano 50-myusb.rules`<br>
and write:
```
KERNEL=="ttyUSB[0-9]*",MODE="0666"
KERNEL=="ttyACM[0-9]*",MODE="0666"
```
**save** and **close** nano (_CTRL+X_ and _Y+ENTER_)
# 3. Start Greengrass
1. When your Erwhi robot is turned on, open **terminal**:<br>
`cd /greengrass/ggc/core`<br>
`sudo ./greengrassd start`<br>
***NOTE***: if an error occur you can use **greengrass checker**
2. Now you Erwhi robot is connected to AWS Greengrass.
# 4. Create a fleet
1. Go back on [AWS RoboMaker](console.aws.amazon.com/robomaker) also on another device and check if your **region** is right.
2. Click on **Fleets** and press on **Create fleet**
3. Give a name (e.g. _erwhi-fleet_) and press **Create**
4. Scroll down and press on **Register new**, check **erwhi-robot** and press **Register robot**
# 5. Create a robot application
1. Click on **Robot applications** and press **Create robot application**
2. Give a name (e.g. _erwhi-app_) and select **ROS** and **Kinetic**
3. Add **X86_64 source file** like in simulation application:<br>
`s3://bucket-source/erwhi.tar.gz`<br>
***NOTE***: change **bucket-source** with the name of your bucket.
4. Press **Create**
# 6. Deploy your application
1. Click on **Deployments** and press **Create deployment**
2. Select **erwhi-fleet** and **erwhi-app**
3. If you haven't got a version just **create new**
4. Type in **package name**:<br>
`erwhi_bringup`<br>
and in **launch file**:<br>
`bringup.launch`<br>
5. Press **Create**
# 7. Your application is deployed
* You will see **inProgress** status
* If you go in Robots and click on **erwhi** you will see percentage of deployment

