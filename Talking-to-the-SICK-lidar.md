# Required packages

Make sure you have the `sick_tim` package 

    sudo apt install ros-indigo-sick-tim

# Network setup

Your computer needs to be able to send data to the Lidar at its IP address of `192.168.0.1`.

On linux, accomplish this by changing (or adding a profile to) your wired network settings with a static IP address of `192.168.0.2`. Your connection does _not_ need to be "shared to other computers" or hosting a DHCP server.

![](http://i.imgur.com/Qdpv7Ac.png)

# Connecting to the LIDAR
In a terminal (or using a launch file) connect to the LIDAR:

    rosrun sick_tim sick_tim551_2050001 _hostname:=192.168.0.1

# Notes
- The lidar will broadcast data in the `laser` tf frame. In order to visualize it in RViz, your fixed frame needs to be set to `laser` or you need a transform published between your `base_link` and `laser` frames.