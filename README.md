# GapMap: Sparse Walkable-Gap Maps for Large-Scale Multi-Floor Planning of Legged Robots

**Project page: https://jiekaihuang.github.io/GapMap/**

[![GapMap demo video](assets/poster.jpg)](https://jiekaihuang.github.io/GapMap/)

A DEEP Robotics Lite3 climbs and descends a storey of stairs with GapMap as its global planner
(inset: the GapMap and the planned route in RViz). Click the image to watch the video on the project page,
or download it here: [assets/gapmap_demo.mp4](assets/gapmap_demo.mp4).

GapMap is a sparse map that stores, for each column of the ground plane, only the free gaps a robot can stand in.
It is built directly from point clouds on the GPU, keeps stairs connected, and is updated online with a result
identical to a full rebuild.

- Paper: coming soon
- Code: will be released in this repository
