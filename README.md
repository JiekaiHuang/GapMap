<h1 align="center">GapMap: Sparse Walkable-Gap Maps for Large-Scale Multi-Floor Planning of Legged Robots</h1>

## Multi-floor navigation on stairs

A DEEP Robotics Lite3 climbs and descends a storey of stairs with GapMap as its global planner
(inset: the GapMap and the planned route in RViz; 4x speed).

<table>
  <tr>
    <td align="center"><img src="assets/stairs_ascent.gif" alt="Ascent" width="400"><br>Ascent</td>
    <td align="center"><img src="assets/stairs_descent.gif" alt="Descent" width="400"><br>Descent</td>
  </tr>
</table>

<p><b><a href="assets/gapmap_demo.mp4">Full video with sound (mp4)</a></b></p>

## Obstacles placed after mapping

In a room mapped while empty, a suitcase and a box are placed on the route. GapMap inserts them from live scans,
replans, and leads the robot between them to the goal (two arrangements; 2x speed).

<table>
  <tr>
    <td align="center"><img src="assets/obstacles_1.gif" alt="Arrangement 1" width="400"><br>Arrangement 1</td>
    <td align="center"><img src="assets/obstacles_2.gif" alt="Arrangement 2" width="400"><br>Arrangement 2</td>
  </tr>
</table>
