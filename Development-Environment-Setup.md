This page describes how the Jetson Nano was set up for developing code for the Athelas system (at least the code that runs on the Jetson). Once the Jetson is setup, you can power it up and log onto it to run the system or update the code.

# Flash SD Card
Follow the [Getting Started Guide](https://developer.nvidia.com/embedded/learn/get-started-jetson-nano-devkit) to flash SD card and boot the Jetson Nano. Install JetPack version 4.3.

# Install trt_pose

1. Install [OpenCV](https://github.com/opencv/opencv) version 3.4.11. It only works if you build from source.
2. Install the [JetCam](https://github.com/athelas-NEU/jetcam) module
3. Clone [trt_pose](https://github.com/NVIDIA-AI-IOT/trt_pose) and follow the install directions.

# Install and Setup ROS
Follow [these instruction](http://wiki.ros.org/melodic/Installation/Ubuntu) to install ROS Desktop install on the Jetson Nano.

Install dependencies.
```
pip3 install empy
pip3 install catkin_pkg
pip3 install rospkg
```

Clone ROS workspace.
```
git clone --recurse-submodules https://github.com/athelas-NEU/athelas_ws.git
cd athelas_ws
catkin_make -DPYTHON_EXECUTABLE=/usr/bin/python3
source devel/setup.bash
```

# Web Dashboard
Install dependencies
```
sudo apt-get install ros-melodic-rosbridge-suite ros-melodic-web-video-server nginx
```

Clone repo
```
git clone https://github.com/athelas-NEU/web_dashboard.git
```

Follow [setup instructions](https://github.com/athelas-NEU/web_dashboard#setup)