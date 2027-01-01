---
layout: blog_post
title: "UniJumpingBot, Part 4 — Rolling Around a Box to a Waypoint"
categories: robotics navigation control simulation
date: 2027-01-01 15:57:41 -0500
math: true
---

With the arrow keys, I could slow UniJumpingBot down, steer around a corner, and straighten out. For the first navigation prototype, I put a box directly between the robot and an XY goal. I wanted to see whether it could find a route around the box and then reach the goal using the same speed and steering commands I had been giving it by hand.

[Part 1]({% post_url 2026-12-28-unijumpingbot-first-roll-and-hop %}) · [Part 2]({% post_url 2026-12-30-unijumpingbot-crowned-wheel-and-forward-drift %}) · [Part 3]({% post_url 2027-01-01-unijumpingbot-tighter-steering %}) · **Part 4**

## Planning for a robot that needs room to turn

A route on a grid can make a right-angle corner at a single cell. My robot needs to roll through an arc to make that heading change. The steering experiments gave me a usable starting point. At the slow corner speed, the widest nominal tight turn measured about a meter in radius. I gave the planner a **1.25 m minimum radius** so the tracking controller would have some room to correct its line.

The local map is a rectangle with rectangular obstacles. The same obstacle coordinates put a solid box on the MuJoCo floor. The planner uses **Hybrid A\*** to search from poses that include both the axle's position and its direction of travel. From each pose it tries a short straight segment or an arc to either side. The segments stay continuous, while position and heading are grouped into bins to keep the search manageable. Each arc is checked along its length, with clearance around the axle for the width of the robot, its lean, and tracking error.

The search can choose forward or reverse from the start and keeps that direction for the route. A short final arc can connect directly to the waypoint with the arrival heading left free. This was a useful constraint to make explicit. When I ask the robot to arrive at a point, I can let it choose the angle that gives it room to get there.

## Following a point that moves along the route

The planner runs once before motion. The tracker then uses **pure pursuit**. It finds the axle's progress along the route and picks a target **35 cm ahead** along that route, or the goal itself when it gets close. Imagine a circle tangent to the current direction of travel that passes through the target. If the target is a straight-line distance $$d_L$$ away at a signed angle $$\alpha_L$$ from the travel heading, that circle has curvature

$$
\kappa = \frac{2\sin\alpha_L}{d_L}.
$$

A point straight ahead asks for zero curvature. A point off to the side asks for a bend toward it. In code I put a floor on the distance in the denominator near the goal. The tracker scales and clips the curvature into the same left–right request used by teleop and asks for **0.06 m/s** in the chosen travel direction. In reverse, it measures the bearing from the direction the robot is backing up. The balance controller still handles pitch, roll, and steering from the simulated IMU and encoders. The navigation layer updates its requests from the axle position and chassis yaw supplied by MuJoCo.

<figure>
  <video controls playsinline preload="none" width="960" height="540" style="display: block; width: 100%; height: auto;" aria-label="MuJoCo replay of UniJumpingBot following blue route markers around a red box and braking inside the green goal area" poster="{{ '/assets/img/unijumpingbot/waypoint-detour-poster.webp' | relative_url }}">
    <source src="{{ '/assets/img/unijumpingbot/waypoint-detour.mp4' | relative_url }}" type="video/mp4">
    <a href="{{ '/assets/img/unijumpingbot/waypoint-detour.mp4' | relative_url }}">Download the simulated waypoint run</a>
  </video>
  <figcaption>Reproduced MuJoCo run at five times real speed. The blue dots mark the planned axle path and the green disk marks the arrival tolerance. The robot takes about 52 seconds of simulation time to drive around the box, brake, and settle.</figcaption>
</figure>

## Arrival means braking and settling

Getting close to the goal triggers braking. I score arrival after giving the balance loop time to settle, then check both how far the axle is from the goal and whether it has stayed slow. The box detour reached the waypoint in **all five tested IMU seeds**, stopping about **6–7 cm** from the requested point. I also tried a reverse approach and checked that goals inside an obstacle or across a wall that sealed off the map were rejected before motion. During a run, clearance and path-deviation checks can request a stop if the axle strays too far.

This prototype gave me a way to carry a steering experiment into the planner. The measured turn sets the arcs I can ask for, and the tracking run shows how much room I need to follow them. For a hardware version, I'd need to estimate the robot's pose in the map frame and measure its steering range on the real tread and floor. For now, the map is supplied up front, the pose comes from the simulator, and the run handles one waypoint at a time.

[Navigation implementation and validation notes](https://github.com/namerror/UniJumpingBot/blob/439d7641ee2085e2e52f43e0e8164671028d2213/docs/NAVIGATION.md)

---

[Part 1]({% post_url 2026-12-28-unijumpingbot-first-roll-and-hop %}) · [Part 2]({% post_url 2026-12-30-unijumpingbot-crowned-wheel-and-forward-drift %}) · [Part 3]({% post_url 2027-01-01-unijumpingbot-tighter-steering %}) · **Part 4**
