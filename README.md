# GapMap: Sparse Walkable-Gap Maps for Large-Scale Multi-Floor Planning of Legged Robots

**Project page: https://jiekaihuang.github.io/GapMap/**

![GapMap demo (5x speed)](assets/gapmap_demo.gif)

A DEEP Robotics Lite3 climbs and descends a storey of stairs with GapMap as its global planner
(inset: the GapMap and the planned route in RViz; shown at 5x speed). Full video with sound:
[project page](https://jiekaihuang.github.io/GapMap/) or [assets/gapmap_demo.mp4](assets/gapmap_demo.mp4).

GapMap is a sparse map that stores, for each column of the ground plane, only the free gaps a robot can stand in.
It is built directly from point clouds on the GPU, keeps stairs connected, and is updated online with a result
identical to a full rebuild.

- Paper: coming soon
- Code: will be released in this repository
