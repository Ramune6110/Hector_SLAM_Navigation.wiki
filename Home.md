Welcome to the Hector-SLAM-Navigation wiki!

```
$ sudo chmod 666 /dev/ttyACM0
```
```
$ roslaunch rplidar_ros rplidar.launch
```
```
$ rosrun rosserial_python serial_node.py /dev/ttyACM0
```
```
$ roslaunch Hector-SLAM-Navigation move_base.launch
```