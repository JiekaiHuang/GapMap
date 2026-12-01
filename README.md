<h1 align="center">GapMap: Sparse Walkable-Gap Maps for Large-Scale Multi-Floor Planning of Legged Robots</h1>

<p align="center">
  <img src="assets/gapmap_demo.gif" alt="GapMap demo: a Lite3 quadruped climbs and descends stairs" width="720">
</p>

<p align="center">
  A DEEP Robotics Lite3 climbs and descends a storey of stairs with GapMap as its global planner
  (inset: the GapMap and the planned route in RViz; 5x speed).<br>
  <b><a href="assets/gapmap_demo.mp4">Full video with sound (mp4)</a></b>
</p>

## Abstract

Legged robots that climb stairs need global plans across the floors of large buildings, from prior maps that are
corrected online. Elevation maps hold a single layer; volumetric and slice-stack maps need memory that grows with the
volume of the scene; column-wise free spans, as in navigation meshes, are built from meshes or voxel grids and rebuilt
per tile. We present GapMap, a sparse map that stores, for each column of the ground plane, only the free gaps a robot
can stand in. It is built directly from point clouds with one radix sort on the GPU, grows with the number of free gaps
rather than the volume, and provably contains every valid cell of a slice-stack map. Traversability is evaluated on the
gaps, so stairs stay connected wherever slices would cut them; the resulting graph is searched exactly; and each scan
updates the map locally with a result identical to a full rebuild. On 21 maps, two of them buildings scanned by our
DEEP Robotics Lite3 quadruped, GapMap needs 4–13× less peak memory than a slice-stack map, builds a 40-million-point
site in 0.30 s, and, under the same search rule, solves 68 more queries; on the robot's Jetson Orin NX it builds a
36-million-point building scan in 0.26 s, updates the map at 4–8 Hz from live scans, guides the quadruped up and down a
storey of stairs in ten of ten closed-loop trials, and reroutes it around obstacles placed after mapping.
