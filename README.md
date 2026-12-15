# robot_localization_with_autonav

milestone1 
- Update to MVP / stretch goals (and why):
my mvp is to hardcode some form of auto navigation I think I could accomplish this in time
my stretch goal is to build a frontier finding algorithm this will require research and more time

my goals for Milestone 2 are:
look at feedback on robot localization and get the robot localization to display in rviz

in an ubuntu terminal run the following commands:
cd ~/ros2_ws
colcon build --packages-select robot_localization_with_autonav
source install/setup.bash

then run the following to load the map

ros2 launch robot_localization_with_autonav test_pf.py \
  map_yaml:=~/ros2_ws/src/robot_localization_with_autonav/maps/mac_1st_floor_final.yaml \
  use_sim_time:=true

in another terminal run rviz
  rviz2 -d ~/ros2_ws/src/robot_localization_with_autonav/rviz/turtlebot_bag_files.rviz

finally run this
ros2 bag info ~/ros2_ws/src/robot_localization_with_autonav/bags/macfirst_floor_take_1