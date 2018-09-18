1. Start a roscore 
```
roscore
```
2. Start rviz with configuration file found in this repo
```
rviz -d ~/catkin_ws/src/aeplanner/aeplanner.rviz 
```
3. Start the simulation
```
roslaunch simulation simulation.launch
```
4. Start exploration launch file
```
roslaunch rpl_exploration exploration.launch
```
