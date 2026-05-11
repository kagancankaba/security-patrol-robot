# Security Patrol Robot

A URDF-based robot design for indoor security and patrol missions in structured environments such as university campuses, laboratories, and office corridors. Designed and simulated using ROS and RViz.

## Robot Design

- **Dimensions:** 50cm x 30cm x 15cm compact rectangular body
- **Drive System:** 4-wheel differential drive for sharp maneuvers in narrow spaces
- **Safety:** Front and rear passive bumper modules for sensor protection

## Sensor Architecture (Layered Mast Design)

| Level | Sensor | Purpose |
|-------|--------|---------|
| Bottom | LIDAR | Ground-level obstacle detection and navigation |
| Middle | RGB Camera (revolute joint) | Face recognition and suspicious object detection |
| Top | Thermal Camera | Fire and heat source detection |
| Top | Siren | Active alert system |

## URDF Structure

- Hierarchical parent-child link tree
- Mast chain: `base → mid_mast → top_mast`
- Revolute joint on RGB camera for 360° rotation without moving the body
- Separate visual and collision geometries for simulation performance

## Technologies

- URDF (Unified Robot Description Format)
- ROS
- RViz

## Files

- `my_robot.urdf` — Full robot description file
- `report.pdf` — Detailed design report with sensor architecture and kinematic chain

## Usage

```bash
roslaunch urdf_tutorial display.launch model:=my_robot.urdf
```