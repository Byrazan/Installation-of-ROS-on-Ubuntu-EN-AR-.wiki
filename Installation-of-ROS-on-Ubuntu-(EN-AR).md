## Welcome to the Installation of ROS on Ubuntu (EN/AR) wiki!

### Today we will learn how to install Ubuntu by following the steps below: 

1- Make sure you install VirtualBox on your machine - ( https://www.virtualbox.org/wiki/Downloads ).<br><br>
2- Download Ubuntu ( https://ubuntu.com/download ): from the navigation bar click on downloads then select Ubuntu desktop 20.04 LTS and download it.<br><br>
3- Now you need to set up your VirtualBox and create your virtual machine: Open VirtualBox > click on the new button > choose a name for your virtual machine, make sure the type is Linux and the version (Ubuntu 64-bit), then hit continue.<br><br>
4- For the memory size its only recommends to keep it 1024 MB, personally I like to give it 4096 MB. The Rule here is never go over the half of your host machine's RAM (_so fore example, if you have a computer with 8 gigs you would do a max. of 4 MB for the memory size.. and the **green area is the area you should stay in** when deciding the memory size_).<br><br>
5- After that, creating the hard disk, choose the second option with is Create a virtual hard disk now.<br><br>
6- The hard disk file type should be : VDI (VirtualBox Disk Image).<br><br>
7- Nest, for the storage in physical hard disk : Dynamically allocated. <br><br>
8- In this step you're going to set up the storage for the machine to 35 GB **(it recommends 10 GB but its a quiet too small because Ubuntu requires at least 25 GB)**. <br><br>
9- After creating your virtual machine now go to VirtualBox and hit the green arrow to start.<br><br>
10- A window will appear, click on the small file on the right, then you wanna navigate where you stored your Ubuntu file, and hit open then start.<br><br>
11- It's going to take you straight into the set up process, and that might take couple of minutes.<br><br>
12- It will take you to a little welcome screen, make sure your preferred language is chosen correctly then click on install Ubuntu, and choose your keyboard language, then continue.<br><br>
13- For the updates and other software, choose the normal installation and for the other option select download updates while installing Ubuntu, it will save some times later.<br><br>
14- Then choose the installation type: Erase disk and install Ubuntu (don't get worried about the warning because its not using your host machine, it's using the virtual disk).. and then hit install now button.<br><br> 
15- A conformation window will pop-up, just hit continue.<br><br>
16- Choose your time zone, and create your computer account.<br><br>
17- It will take you into the installation process, it will take a little while to complete.<br><br>
18- After the installation is complete you need to restart the virtual machine.<br><br>
19- Again it will appear the error messages, don't worry about them, they go away in a second.<br><br>
20- Press on the enter key, and set up your disk top.. and then you're ready to go with Ubuntu!<br><br>

# Now, the following steps to install ROS Noetic Ninjemys on Ubuntu: 

1- Open your terminal on your virtual machine.<br><br>
2- write this command line to setup your sources.list:<br><br> 
`sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'`<br><br>
3- You need to enter your password you set for your virtual computer.<br><br>
4- Next you need to set up your keys using this command:<br><br>
`sudo apt-key adv --keyserver hkp://ha.pool.sks-keyservers.net:80 --recv-key C1CF6E31E6BADE8868B172B4F42ED6FBAB17C654`<br><br>
5- Before the installation you first need to make sure your Debian package index is up-to-date:<br><br>
`sudo apt update`<br><br>
6- Now you will install the desktop-full of ROS:<br><br>
`sudo apt install ros-noetic-desktop-full`<br><br>
After installation is completed type Y to continue.<br><br>
7- You need to setup your environment now:<br><br>
`source /opt/ros/noetic/setup.bash`<br><br>
8- `echo "source /opt/ros/noetic/setup.bash" >> ~/.bashrc`<br><br>
9- `source ~/.bashrc`<br><br>
10- `rosversion -d`<br><br>
11- `rosversion ros`<br><br>
12- `rosversion -d`<br><br>

# Managing Your Environment:

1- `printenv | grep ROS`<br><br>
2- `rosversion -h`<br><br>
3- To create a ROS workspace:<br><br>
   `mkdir -p ~/catkin_ws/src`<br>
   `cd ~/catkin_ws/`<br>
   `catkin_make`<br><br>
4- `source devel/setup.bash`<br><br>
5- To make sure your workspace is properly overlayed by the setup script, make sure ROS_PACKAGE_PATH environment variable includes the directory you're in:<br><br>
`echo $ROS_PACKAGE_PATH`
`/home/youruser/catkin_ws/src:/opt/ros/kinetic/share`<br><br>

### Congratulations! You're ready to go with ROS now!