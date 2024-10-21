# Stages of the Project
## Stage 1: Generating 3D Gaussian Splats from sparse point cloud 
1. Deploying YOLOV11 on the Laptop GPU. (Done)
2. Drone Simulation using Gazebo with camera and IMU in the environment like this: https://github.com/clearpathrobotics/cpr_gazebo.
3. Deploying [OKVIS2](https://github.com/smartroboticslab/okvis2) on the simulated drone.
4. Calibration of the cameras and IMU on robomaster tt.
5. Deploying [OKVIS2](https://github.com/smartroboticslab/okvis2) on the robomaster tt.
6. Using the sparse point cloud from OKVIS2 to create 3D Gaussian splat of an indoor scene, eventually also generate larger scenes.

## Stage 2: Trajectory planning using diffusion policy for approaching the target object in the 3DGS map.
1. Train the diffusion model with Unity simulation.
2. Deploying YOLO to detect object and project the center point of target object on 3DGS map, the camera position can be obtained from ORB-SLAM3
3. Let the robomaster tt learn to approach target object. There might be the issue of ambiguity.
 

