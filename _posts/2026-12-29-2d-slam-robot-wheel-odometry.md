---
layout: blog_post
title: "2D SLAM Robot, Part 2 — A Square That Only Closed in Odometry"
categories: robotics slam ros2 simulation odometry
date: 2026-12-29
math: true
---

[Part 1: The prototype]({% post_url 2026-06-09-2d-slam-robot-prototype %}) · **Part 2: Wheel odometry** · [Part 3: Gyro fusion]({% post_url 2026-12-31-2d-slam-robot-gyro-fusion %}) · [Part 4: Camera-assisted odometry]({% post_url 2027-01-01-2d-slam-robot-camera-odometry %})

In the first version of my mapping robot, an ESP32 sent ultrasonic ranges and IMU readings to a laptop that drew the maze as I drove. Any range I placed on the map inherited the robot's position and heading error. A turn that looked plausible in the pose estimate could put an entire wall in the wrong place. When I picked the project back up, I wanted a way to measure those errors before judging a map by how it looked.

I started by recreating the chassis in FreeCAD, then built a Gazebo model and a repeatable odometry benchmark around it. My first useful result came from asking the robot to drive a square. Its wheel odometry drew almost exactly the loop I had requested. The chassis finished about a quarter of a meter from where it started.

## From a chassis assembly to a robot I could test

The mechanical CAD includes the two drive wheels, the rear swivel caster, and a new pan-and-tilt mount for a XIAO ESP32-S3 Sense camera. I split the mount into four printable parts. A bridge bolts to the deck and supports the yaw servo. The pitch saddle rides on the yaw horn and holds the second servo. A cradle and bezel hold the camera board, with space to strain-relieve the USB lead. The CAD provided a way to work through the assembly order and reach the fasteners. The servo travel, cable slack, and fit still needed a physical check.

<figure>
  <img src="{{ '/assets/img/2dslam/return/simulation-assembly.webp' | relative_url }}" width="1240" height="760" style="height: auto;" alt="Three-quarter view of the two drive wheels, rear caster, and raised two-axis camera assembly, rendered from the meshes used in Gazebo." loading="lazy">
  <figcaption>Render from the exported simulation meshes at their nominal joint positions. The orange assembly holds the pan-and-tilt camera.</figcaption>
</figure>

I kept a simplified FreeCAD assembly for simulation. An exporter converts millimeters to meters and maps CAD −Y to ROS forward and CAD +X to ROS left. I put `base_link` at the drive axle midpoint so the robot's reported position has a clear physical meaning. The exported meshes give each link its appearance. In the Xacro description I used boxes and cylinders for contact geometry, with estimated masses and inertias. The caster can swivel and roll, and the chassis settles to a small pitch on the floor. Those details matter to the experiment because the contact model determines what the chassis does when the wheels turn.

With ROS 2 Jazzy, I could drive the Gazebo robot through stamped velocity commands and see the simulated camera in RViz. The 640 × 480 RGB feed runs at 15 Hz in simulation time. The camera could also pan and tilt under a separate joint controller. I brought the original robot into the command workflow through a USB serial adapter. On the bench that adapter selects forward, reverse, or a pivot at a fixed PWM, and publishes ultrasonic range. The physical ESP32 still has no wheel counts to report. The odometry work below uses the simulated drivetrain.

## Make simulated encoders count

The drive controller already knew how to compute differential-drive odometry from joint positions. I added a Gazebo hardware plugin that puts a simulated encoder between each drive joint and that controller. At the provisional setting of 256 decoded counts per wheel revolution, the plugin rounds the **accumulated** angle to the nearest tick. Rounding each update's small angle change could lose slow motion entirely. Rounding the total lets fractional turns eventually cross a tick boundary. A setting of zero passes continuous Gazebo feedback through for comparison.

For signed wheel increments $$\Delta\theta_L$$ and $$\Delta\theta_R$$ in radians, the rolling model gives

$$
\Delta s_L = r\,\Delta\theta_L,\qquad
\Delta s_R = r\,\Delta\theta_R,\qquad
\Delta s = \frac{\Delta s_R+\Delta s_L}{2},\qquad
\Delta\psi = \frac{\Delta s_R-\Delta s_L}{b}.
$$

The CAD wheel radius $$r$$ is 34.46 mm and the separation $$b$$ is 132.38 mm. One tick amounts to $$2\pi r/256 \approx 0.846$$ mm of wheel travel. A one-tick difference between sides means about 0.366° of inferred heading. The controller integrates those forward and angular increments into `/odom`. The equations assume the wheel's rotation corresponds to travel along the floor. The switch to continuous feedback let me see how much of the error survived when the measurement itself had finer resolution.

## Compare the estimate with the axle

I ran 60 trials across straight drives, pivots, arcs, squares, and a sequence of reversals. Each maneuver ran twice at each of two encoder settings and three floor friction settings. The runner aligned the odometry to Gazebo's axle pose at the start and interpolated the reference to the odometry timestamps. I looked at heading, position error along the path, and position error at the end. The three friction values are simulator settings for a controlled comparison.

Try following the dark robot marker through each corner in the replay. On the stock floor the axle starts to cut across the square. On low grip it swings outside the wheel estimate. The orange estimate traces almost the same square in both cases.

<figure>
  <video controls playsinline preload="none" width="1280" height="720" style="display: block; width: 100%; height: auto;" poster="{{ '/assets/img/2dslam/return/wheel-floor-replay-poster.webp' | relative_url }}" aria-label="Animated top-down replay of the axle and wheel odometry on two floors">
    <source src="{{ '/assets/img/2dslam/return/wheel-floor-replay.mp4' | relative_url }}" type="video/mp4">
    <a href="{{ '/assets/img/2dslam/return/wheel-floor-replay.mp4' | relative_url }}">Download the square-drive replay</a>
  </video>
  <figcaption>Pose replay from two recorded Gazebo runs at 2× speed. The open dot marks the start. Follow the dark axle pose and the orange wheel estimate to see the two kinds of turn error. <a href="{{ '/assets/img/2dslam/return/wheel-only-squares.webp' | relative_url }}">View the complete paths as a still image.</a></figcaption>
</figure>

The slow stock-floor straight run stayed within 2 mm over about 0.96 m. On a stock-floor pivot, the wheels reported about 360° while the chassis turned about 408°. On the lowest-grip floor, the same command turned the chassis about 297°. Turning error switched sign across floors. Disabling quantization left the mean pivot errors almost unchanged, so finer counts could do little for this particular mismatch.

The square made the consequence easy to see. Each straight leg followed a turn, so a bad heading pointed the next leg in the wrong direction. Across the two stock-floor trials, the simulated axle ended 23–26 cm from its start while the wheel estimate finished within 2 cm. That left a concrete question for the next experiment. If wheel rotation gave a reasonable forward estimate on the stock floor, could the gyro supply the heading independently of those turns?

---

[Back to the prototype]({% post_url 2026-06-09-2d-slam-robot-prototype %}) · [Next: Gyro fusion]({% post_url 2026-12-31-2d-slam-robot-gyro-fusion %})
