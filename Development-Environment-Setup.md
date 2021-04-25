This page describes how to develop code for the Athelas system (at least the code that runs on the Jetson)

# Flash SD Card
Follow the [Getting Started Guide](https://developer.nvidia.com/embedded/learn/get-started-jetson-nano-devkit) to flash SD card and boot device. Install JetPack version 4.3.

# Install trt_pose

1. Install [OpenCV](https://github.com/opencv/opencv) version 3.4.11. It only works if you build from source.
2. Install the [JetCam](https://github.com/NVIDIA-AI-IOT/jetcam) module
3. Clone [trt_pose](https://github.com/NVIDIA-AI-IOT/trt_pose) and follow the install directions.