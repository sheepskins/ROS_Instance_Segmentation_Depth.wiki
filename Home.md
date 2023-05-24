This repository contains a ROS wrapper for polar coordinate estimation of objects detected by Mask RCNN, a deep-learning model for object detection and instance segmentation.

## Requirements

[Pytorch Mask RCNN for ROS](https://github.com/sheepskins/Pytorch-Mask-Rcnn-Ros)

## Installation

1. Clone this repository into your catkin workspace:

```
cd ~/catkin_ws/src
git clone https://github.com/sheepskins/ROS_Instance_Segmentation_Depth.git
```

2. Build your catkin workspace:

```
cd ~/catkin_ws
catkin_make
```

## Usage

To use the Mask RCNN model within a ROS environment, simply launch the mask rcnn service and this depth detector

```
rosrun mask_rcnn_ros infer_service.py
rosrun Instance_Segmentation_Depth depth_of_objects.py
```

## Contributing

Contributions to this project are welcome! If you find any issues or have any suggestions, please feel free to open an issue or pull request.

## License

This project is licensed under the MIT License - see the [LICENSE.md](LICENSE.md) file for details.
