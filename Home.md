# Introduction
Using SIMD architecture for 3D Occupancy Grid Map Building for autonomous mobile robots
![Simulated Environment vs. Complete Map](https://github.com/TharushiDeSilva/GPU_3DMap/blob/essentials/images/map_complete.png?raw=true)

Building 3D occupancy maps with minimum latency using GPU to process 3D point clouds. 

# Technologies
* ROS Kinetic 
* CUDA 
* C++ 
* RGB-D Camera
* Octrees as Morton Codes (Z-curves)

# System Features 
* Multi-resolutional octree representation of environment 
* Representation of probabilistic occupancy of spatial voxels
* Representation of free, occupied, and unknown nodes 
* Fast update of dynamic objects 
* Two map modes for use of humans and use of autonomous robots 

# System Data Flow
![System data flow](https://github.com/TharushiDeSilva/GPU_3DMap/blob/essentials/images/data_flow_diagram.png?raw=true)

# Special Features 
## Free Scan mask 
I have tested the system on Quanser Qbots with Microsoft Kinect 360, which has the operational range between 0.8 m - 3.5 m. The certainty of point cloud reading beyond this range gradually gets reduced. Hence the point cloud is filtered before inserting into the octree. For ray casting within the given certainty range, I have introduced a free scan mask. This acts as an alternative set of end points for scans which does not end up on surfaces within the given range. 
![Free scan mask for Microsoft Kinect ](https://github.com/TharushiDeSilva/GPU_3DMap/blob/essentials/images/free_scan-mask.png?raw=true)
I obtained the free scan mask by placing the RGB-D camera approximately 3 m in front of a wall. There were no empty scans observed in this setting. 

## Morton Codes instead of OctreeNode Objects 
A traditional OctreeNode is instantiated with eight recursive pointers to its children. This leads to performance issues in parallel programming. (Why do we worry about handling memory hazards when we can use Morton Codes?) 
![Octree as M-code](https://github.com/TharushiDeSilva/GPU_3DMap/blob/essentials/images/octree_tree_diagram.png?raw=true)
The above image shows a parent octree node, which is divided into eight children, and assigned a 3-bit code. It also shows an example of how to obtain Morton code of a 3D point. 

## Octree voxels stored in Hash table 
Since I used Morton code as octreeNode, I have the voxel hierarchy stored in itself. So, 64-bit morton code is used as hash key. The values are 32-bit codes containing RGB-O values. (O - occupancy) 

# Performance Results 

## Time to update the octree when traditional octrees are used vs. Morton codes are used
![](https://github.com/TharushiDeSilva/GPU_3DMap/blob/essentials/images/time_chart-octree-vs-mcode.png?raw=true)

## Time to Register Scans in the buffer Compared with [OctoMap](https://github.com/OctoMap)
![](https://github.com/TharushiDeSilva/GPU_3DMap/blob/essentials/images/map-build-times-octomap-vs-GPU.png?raw=true)

## Sample maps of different resolutions 
![](https://github.com/TharushiDeSilva/GPU_3DMap/blob/essentials/images/resolutional-maps.png?raw=true)
map resolutions: (a) 5 cm (b) 4 cm (c) 2 cm (d) 1 cm

## Dynamic Object Recognition compared with OctoMap
![](https://github.com/TharushiDeSilva/GPU_3DMap/blob/essentials/images/dynamic_maps.png?raw=true)

# How to Use 
## Install and Build 
1. Clone the repository to ROS installed system 
2. Go to project root 

`sudo rosdep install -y --from-paths src --ignore-src --rosdistro kinetic `

`catkin_make_isolated`

## Run
1. Run turtlebot from Gazebo  

`roslaunch testworld_gazebo testworld.launch `

`roslaunch testworld_gazebo drive_turtlebot.launch `

    or 

Use any robot platform (hw/gazebo) equipped with RGBD sensor which publishes to the ROS topics /camera/depth_registered/points, and /odom  
    (find the equivalent topics and remap)

2. Execute the map building with traditional Octrees 

* Maps for Humans: 
 
`rosrun map_builder multires_static_node`

* Maps for Robots: 
        
`rosrun map_builder multires_raycast_node`
    (You can evaluate the process with or without CUDA. Refer to CMakeLists.txt for how to)

3. Execute the map building with Morton Code based Octrees

* Maps for Humans: 
        
`rosrun map_builder final_static_node`

* Maps for Robots: 
        
`rosrun map_builder final_dynamic_node`
    (You can evaluate the process with or without CUDA. Refer to CMakeLists.txt for how to)
