Today we will learn how to install Ubuntu by following the steps below:
1- Make sure you install VirtualBox on your machine - ( https://www.virtualbox.org/wiki/Downloads ).

2- Download Ubuntu ( https://ubuntu.com/download ): from the navigation bar click on downloads then select Ubuntu desktop 20.04 LTS and download it.

3- Now you need to set up your VirtualBox and create your virtual machine: Open VirtualBox > click on the new button > choose a name for your virtual machine, make sure the type is Linux and the version (Ubuntu 64-bit), then hit continue.

4- For the memory size its only recommends to keep it 1024 MB, personally I like to give it 4096 MB. The Rule here is never go over the half of your host machine's RAM (so fore example, if you have a computer with 8 gigs you would do a max. of 4 MB for the memory size.. and the green area is the area you should stay in when deciding the memory size).

5- After that, creating the hard disk, choose the second option with is Create a virtual hard disk now.

6- The hard disk file type should be : VDI (VirtualBox Disk Image).

7- Nest, for the storage in physical hard disk : Dynamically allocated.

8- In this step you're going to set up the storage for the machine to 35 GB (it recommends 10 GB but its a quiet too small because Ubuntu requires at least 25 GB).

9- After creating your virtual machine now go to VirtualBox and hit the green arrow to start.

10- A window will appear, click on the small file on the right, then you wanna navigate where you stored your Ubuntu file, and hit open then start.

11- It's going to take you straight into the set up process, and that might take couple of minutes.

12- It will take you to a little welcome screen, make sure your preferred language is chosen correctly then click on install Ubuntu, and choose your keyboard language, then continue.

13- For the updates and other software, choose the normal installation and for the other option select download updates while installing Ubuntu, it will save some times later.

14- Then choose the installation type: Erase disk and install Ubuntu (don't get worried about the warning because its not using your host machine, it's using the virtual disk).. and then hit install now button.

15- A conformation window will pop-up, just hit continue.

16- Choose your time zone, and create your computer account.

17- It will take you into the installation process, it will take a little while to complete.

18- After the installation is complete you need to restart the virtual machine.

19- Again it will appear the error messages, don't worry about them, they go away in a second.

20- Press on the enter key, and set up your disk top.. and then you're ready to go with Ubuntu!


Now, the following steps to install ROS Noetic Ninjemys on Ubuntu:
1- Open your terminal on your virtual machine.

2- write this command line to setup your sources.list:

sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'

3- You need to enter your password you set for your virtual computer.

4- Next you need to set up your keys using this command:

sudo apt-key adv --keyserver hkp://ha.pool.sks-keyservers.net:80 --recv-key C1CF6E31E6BADE8868B172B4F42ED6FBAB17C654

5- Before the installation you first need to make sure your Debian package index is up-to-date:

sudo apt update

6- Now you will install the desktop-full of ROS:

sudo apt install ros-noetic-desktop-full

After installation is completed type Y to continue.

7- You need to setup your environment now:

source /opt/ros/noetic/setup.bash

8- echo "source /opt/ros/noetic/setup.bash" >> ~/.bashrc

9- source ~/.bashrc

10- rosversion -d

11- rosversion ros

12- rosversion -d


Managing Your Environment:
1- printenv | grep ROS

2- rosversion -h

3- To create a ROS workspace:

mkdir -p ~/catkin_ws/src
cd ~/catkin_ws/
catkin_make

4- source devel/setup.bash

5- To make sure your workspace is properly overlayed by the setup script, make sure ROS_PACKAGE_PATH environment variable includes the directory you're in:

echo $ROS_PACKAGE_PATH /home/youruser/catkin_ws/src:/opt/ros/kinetic/share


Congratulations! You're ready to go with ROS now!