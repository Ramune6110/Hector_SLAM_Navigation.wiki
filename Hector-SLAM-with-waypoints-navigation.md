# 実行手順(rvizでodomを保存)

```
$ roslaunch 2D_Navigation_Stack ck9_gazebo.launch
```
```
$ roslaunch 2D_Navigation_Stack ck9_navigate.launch
```
```
$ rosrun waypoints_navigation save_odometry
```

# 実行手順(実世界)

```
$ roslaunch rplidar_ros rplidar.launch
```
```
$ rosrun rosserial_python serial_node.py /dev/ttyACM0
```
```
$ roslaunch Hector-SLAM-Navigation move_base.launch
```
```
$ roslaunch waypoints_navigation waypoints_publish.launch
```