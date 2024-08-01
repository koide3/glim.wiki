## Installation errors

### Ubuntu 20.04

####  CMake 3.22 or higher is required.

Install cmake 3.22 or later by following: https://apt.kitware.com/  
See also [Dockerfile](https://github.com/koide3/gtsam_points/blob/81859820272fdf2a9904ddd45e25b98687c3b9e8/docker/ubuntu/Dockerfile.focal.cuda#L14)

#### Eigen-related errors

Use Eigen with commit ID = `1fd5ce1` that is compatible with both CUDA and system Eigen.  
See also [Dockerfile](https://github.com/koide3/gtsam_points/blob/81859820272fdf2a9904ddd45e25b98687c3b9e8/docker/ubuntu/Dockerfile.focal.cuda#L14)

## Run-time errors

### CUDA driver version is insufficient for CUDA runtime version

1. Check the compute capability your GPU is supporting : https://arnon.dk/matching-sm-architectures-arch-and-gencode-for-various-nvidia-cards/
2. Check `CMAKE_CUDA_ARCHITECTURES` printed during cmake.
3. Override `CMAKE_CUDA_ARCHITECTURES` if necessary (e.g., `cmake .. -DBUILD_WITH_CUDA=ON -DCMAKE_CUDA_ARCHITECTURES=87`)


### failed to load (modulename) module or (modulename).so

This error indicates that the shared library of the module is not visible to the current environment.

1. Run `sudo ldconfig`
2. Reload ROS-related paths : ```source ros2_ws/install/setup.bash```.
3. `echo $LD_LIBRARY_PATH` and see if the library paths of related packages are contained (e.g., `/home/user/ros2_ws/install/glim/lib`). If not, re-install ROS and all packages from scratch.

### [offline_viewer] Map open dialog does not appear

Install dialog manager (`sudo apt install zenity` or `sudo apt install kdialog`).  
See [this issue](https://github.com/koide3/glim/issues/36#issuecomment-2244348365)

## Estimation issues

### IMU-related issues

If you face troubles, which may be related to IMU (e.g., estimation gets degraded when the LiDAR rotates), try the [imu_validator](https://github.com/koide3/glim_ext/tree/master/modules/odometry/imu_validator) module to see if the LiDAR-IMU transformation is properly calibrated.

This module plots the linear acceleration vector in the world frame (which should be around [0, 0, +g] regardless of the LiDAR pose) and the angular velocity estimated by LiDAR and IMU (they should be similar and synchronized).

Note: To enable this extension module, you need to build [glim_ext](https://github.com/koide3/glim_ext) along with GLIM and add ```"libimu_validator.so"``` to [```"glim_ros/extension_modules"```](https://github.com/koide3/glim/blob/36cccb3851100f8d351874f81720dbe577b0cc81/config/config_ros.json#L11) in [```config_ros.json```](https://github.com/koide3/glim/blob/master/config/config_ros.json). The validation GUI will appear on the standard viewer of GLIM.


[![azure](https://img.youtube.com/vi/tsOJHTObuqY/0.jpg)](https://www.youtube.com/watch?v=tsOJHTObuqY)

You can also check if IMU velocity and bias are properly estimated by clicking the Status button in the standard viewer. If the bias values are too large (> 0.5) or too frequently changed, the IMU may not be well synchronized and calibrated with the LiDAR.

![frontend](https://koide3.github.io/glim/assets/frontend_status.png)


### The created map is tilted

Because the initial upward direction (gravity direction) of the map frame is estimated through a loose-coupling-based LiDAR-IMU fusion that may fail in dynamic motion. Try to keep the sensor at rest for the first a few seconds.

Note: You can manually provide an initial gravity-aligned sensor pose by specifying ```odometry_estimation/init_T_world_imu``` in ```config_odometry_*.json``` to skip the initial state estimation.

## Other issues

### How to disable the viewer

Remove `libstandard_viewer.so` in `config_ros.json`. Then, GLIM will launch without GUI.


