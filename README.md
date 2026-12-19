# Drone and Bird Detection • Camera UI

A Raspberry Pi 5 and Hailo-8 camera application displays drone and bird detections in a live desktop interface.

<p align="center">
  <img src="docs/assets/cover.jpg" width="780" alt="Illustration of a camera module with a bird and a drone in the background">
  <br><sub>AI-generated cover illustration</sub>
</p>

## Field demonstration

![Two camera views and a picture-in-picture view of the physical setup](docs/assets/field.jpg)

*Frame from an earlier outdoor test of the dual-camera prototype. The inset shows the physical setup during the same recording.*

The two camera panels show the same scene at different fields of view. The interface displays detections beside the live images so an operator can compare what each camera sees.

## What the demo covers

| Configuration | Operator view |
| --- | --- |
| Single camera | One live image with class labels and a list of visible objects |
| Dual camera | Two simultaneous images with a shared status panel |

The recording documents interface behavior. It does not establish detection accuracy or sustained frame rate. The [thermal pan-tilt demonstration](https://github.com/guldasahmet/pan-tilt-demo) uses a separate platform.

---

[Ahmet Güldaş](https://github.com/guldasahmet) · Public demonstration only. Source code, model files and firmware remain private.
