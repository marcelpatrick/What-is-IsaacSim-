# What-is-IsaacSim

IsaacSim is a 3d simulation tool that renders a virtual world and objects in a way that they behave precisely according to their real-world physical behaviour - including how actuators of various types physically behave in the real world (with their proper torque, limits etc) and how sensors capture sensing information in the real world (eg Depth camera: computes true geometric distance per pixel, Lidar: ray-casts against the physics geometry at the sensor's actual scan pattern and frequency, with configurable noise models etc)

IsaacSim is an amalgamation of many NVIDIA products/solutions to achieve the goal of simulating robots in a virtual world and virtually training them with Reinforcement Learning. It is a combination of: 

1. A 3D rendering engine: NVIDIA Omniverse - renders 3D environments, objects, scenes
2. A physics simulation engine: NVIDIA PhysX -  Determines how every object moves and interacts: rigid bodies, articulations, contacts, joints
3. Robotics libraries: a collection of NVIDIA's robotics extensions - URDF/MJCF importers, sensor models (RTX lidar, depth, IMU), actuator models, ROS/ROS2 bridge, Replicator (SDG) etc
4. A Reinforcement Learning library in python: IsaacLab - a collection of python template code to run Reinforcement Learning for robotics, manages rewards, policies etc. 

