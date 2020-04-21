# Underworlds3

## I. Introduction

In the previous version of Underworlds, the perception pipeline was separated from higher level reasoning, after experimenting with the original version it became clear that higher level reasoning need strong interaction with the perception layer to not loose information in the abstraction.

Uwds3 is a framework to design perception pipelines with high level reasoning capabilities like physical reasoning, perspective taking, human beliefs estimation, social signal processing or language models for human-robot interaction.

### The scene graph & the timeline

Uwds3 represented the environment by a set of entities called scene nodes that can be either a camera, meshes(or primitive shapes) or an abstract entity that do not have consistency, like the environment frame.

The timeline is in the same way a set of events or relations that give an extra layer of knowledge on top of this scene graph. Each event can be spatially located in the scene allowing the robot to look at this point for example.

### The simulator and the beliefs base

One on the particularity of Uwds3 is that the [real-time simulation](https://pybullet.org/wordpress/) is one of the core of the software. It allow the robot to have physical sense of his body at run-time but also to correct physical inconsistency during tabletop scenario by applying gravity and reasoning about collisions which allow the robot to infer the behavior of not visible objects.

Other particularity is the presence of a tensor based triplet store that store beliefs about agents for long term reasoning, while the timeline store only recent events. The formulation of this beliefs base allow to compute a divergence metric during a collaboration between the robot and a person to trigger repair actions.

More information in the [dedicated section](https://github.com/LAAS-HRI/uwds3/wiki/SimulatorBeliefs).

### Camera pinhole model

In underworlds, the pinhole camera model is a key component as it is used to project into a plane the 3D scene. If you are not familiar with this concept [read this opencv lesson](https://docs.opencv.org/2.4/modules/calib3d/doc/camera_calibration_and_3d_reconstruction.html). The scene nodes, represent at the same time the 3D entity in the scene and the 2d bounding box represented by the camera that observe it. For example, one scene node can have multiple and distinct representation depending on how many camera is looking at it.

## II. Base types

### Vector

Uwds3 have it's own vector library that additionally implement for each one a stable version by using a linear kalman model in order to tradeoff accuracy and stability, two important parameters when dealing with physical simulation.

- [ScalarStable](https://github.com/LAAS-HRI/uwds3/wiki/ScalarStable)
- [Vector2D](https://github.com/LAAS-HRI/uwds3/wiki/Vector2D)
- [Vector2DStable](https://github.com/LAAS-HRI/uwds3/wiki/Vector2DStable)
- [Vector3D](https://github.com/LAAS-HRI/uwds3/wiki/Vector3D)
- [Vector3DStable](https://github.com/LAAS-HRI/uwds3/wiki/Vector3DStable)
- [Vector6D](https://github.com/LAAS-HRI/uwds3/wiki/Vector6D)
- [Vector6DStable](https://github.com/LAAS-HRI/uwds3/wiki/Vector6DStable)

### SceneNode

- [SceneNode]()

### Shape

Each node that compose the scene graph can have multiple shapes associated

- [Box](https://github.com/LAAS-HRI/uwds3/wiki/Box)
- [Cylinder](https://github.com/LAAS-HRI/uwds3/wiki/Cylinder)
- [Sphere](https://github.com/LAAS-HRI/uwds3/wiki/Sphere)
- [Mesh](https://github.com/LAAS-HRI/uwds3/wiki/Mesh)

### Camera

Each node can have one camera associated, note that `face` nodes get automatically a human camera.

- [Camera](https://github.com/LAAS-HRI/uwds3/wiki/Camera)
- [HumanCamera](https://github.com/LAAS-HRI/uwds3/wiki/HumanCamera)

### BoundingBox

The boundingbox represent an aligned bounding box in a 2D image plane

- [BoundingBox](https://github.com/LAAS-HRI/uwds3/wiki/BoundingBox)

### Detection

The detection represent the output of a detector it is composed by a bounding box and a mask

- [Detection](https://github.com/LAAS-HRI/uwds3/wiki/Detection)

### Features

The features are abstract representation used by machine learning and neural networks.
More information in the [FAQ features section](https://github.com/LAAS-HRI/uwds3/wiki/FAQFeatures)

- [Features](https://github.com/LAAS-HRI/uwds3/wiki/Features)

### FacialLandmarks

The facial landmarks extracted thanks to `dlib` are represented by a feature that have additional methods to extract roi of the face (eyes, mouth etc.)

- [FacialLandmarks](https://github.com/LAAS-HRI/uwds3/wiki/FacialLandmarks)

### TemporalSituation

- [TemporalSituation](https://github.com/LAAS-HRI/uwds3/wiki/TemporalSituation)

## III. Reasoning

### Assignment

### Detection

### Estimation

### Grounding

### Knowledge

### Monitoring

### Recognition

### Sampling

### Simulation

### Tracking
