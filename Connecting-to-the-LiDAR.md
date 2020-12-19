Changing the ROS variables:
1) Run `roswtf` to troubleshoot what is going on 
2) If the IP address of the computer is not properly set change the variables with: `export ROS2_HOSTNAME=''`
3) Running `roslaunch ouster_ros ouster.launch sensor_hostname:=os-992029000729.local udp_dest:=192.168.1.25 metadata:=os-992029000729.json lidar_mode:=1024x20 viz:=true` in ~/myworkspace runs 

Running ROS
Follow: https://github.com/ouster-lidar/ouster_example#building-on-linux-macos
