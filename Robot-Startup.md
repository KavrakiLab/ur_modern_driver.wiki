Commands needed to start up the UR5 driver, the planning interface, and RViz on the actual robots 

roslaunch ur_modern_driver ur5_no_gripper_bringup.launch robot_ip:=192.168.0.19
roslaunch ur5_table_moveit_config ur5_table_moveit_planning_execution.launch
roslaunch ur5_moveit_config moveit_rviz.launch config:=true