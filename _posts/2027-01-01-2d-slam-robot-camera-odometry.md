---
layout: blog_post
title: "2D SLAM Robot, Part 4 — When the Camera Sees the Robot Standing Still"
categories: robotics slam ros2 computer-vision localization
date: 2027-01-01 15:46:56 -0500
math: true
---

[Part 1: The prototype]({% post_url 2026-06-09-2d-slam-robot-prototype %}) · [Part 2: Wheel odometry]({% post_url 2026-12-29-2d-slam-robot-wheel-odometry %}) · [Part 3: Gyro fusion]({% post_url 2026-12-31-2d-slam-robot-gyro-fusion %}) · **Part 4: Camera-assisted odometry**

The gyro gave my robot much better turns in Gazebo, but the filter could still drive almost a meter on paper while the chassis stayed put. At steady wheel spin, the wheel speed looked convincing, the gyro was quiet, and the accelerometer had little left to say. The camera gave me a way to compare all of that with the room around the robot. If the image stayed still while the wheels kept turning, I could test feeding the filter a forward speed of zero.

## Give the camera a room to look at

I built a 9 × 7 m workshop in Gazebo with a receiving bay, two openings through a partition, racks, and benches the robot can drive under. A script generates the world from the simpler test floor. At camera height, approaching a bench gives the tracker close edges that move quickly across the image. An open passage can leave mostly distant features that shift slowly. I kept the flat floor for the controlled friction experiments and used the workshop to check the detector during ordinary driving.

<figure>
  <video controls playsinline preload="none" width="1280" height="720" style="display: block; width: 100%; height: auto;" poster="{{ '/assets/img/2dslam/return/workshop-reversals-replay-poster.webp' | relative_url }}" aria-label="Gazebo workshop camera synchronized with baseline and camera-assisted poses during normal driving">
    <source src="{{ '/assets/img/2dslam/return/workshop-reversals-replay.mp4' | relative_url }}" type="video/mp4">
    <a href="{{ '/assets/img/2dslam/return/workshop-reversals-replay.mp4' | relative_url }}">Download the workshop drive replay</a>
  </video>
  <figcaption>A fresh workshop run at simulation speed. The robot drives forward, backs up, and turns in both directions. The two pose estimates stay close throughout. The camera never substituted zero speed on this run. <a href="{{ '/assets/img/2dslam/return/workshop-camera.png' | relative_url }}">View the camera at spawn.</a></figcaption>
</figure>

The simulated camera mount can move on its own, which makes a change in the image ambiguous. I fixed the yaw and pitch joints at the forward-facing pose for fusion. With the articulated mount enabled, the monitor can still report diagnostics and suspend its comparison while the mount moves. The default fixed-camera launch routes the EKF through the monitor's conditioned wheel topic. The original wheel estimate remains available for inspection.

## Measure image motion before interpreting it

I used OpenCV's Shi–Tomasi corner detector and pyramidal Lucas–Kanade optical flow to follow sparse points between grayscale frames about a quarter of a second apart. Each point is tracked forward and back, and it survives only if the return position is within 0.75 pixels of where it started. I also require at least 12 valid tracks in at least three cells of a 3 × 3 image grid. That keeps one cluster of corners from deciding the state of the entire image.

For a tracked point at pixel coordinates $$\mathbf{p}_i$$ in the earlier frame and $$\mathbf{p}'_i$$ in the current frame, its apparent speed is

$$
u_i = \frac{\lVert\mathbf{p}'_i-\mathbf{p}_i\rVert_2}{t_1-t_0}
\quad\text{in pixels per second}.
$$

The median of these speeds is the first test. At or above 4 px/s, the image counts as moving. At or below 1 px/s, it can count as stationary after a hold. The middle range is unknown. A slow approach toward distant features can land there, and the estimate keeps using the wheels. I evaluate wheel speed and gyro yaw rate over the same image interval because comparing an old camera frame with the latest wheel reading could manufacture a disagreement during a normal stop.

The threshold for changing the filter input is stricter than the diagnostic threshold. The 90th percentile of track speeds must stay at or below **0.40 px/s**, the wheel speed must indicate motion, and gyro yaw must stay quiet. I require that disagreement to hold for another 0.20 s after visual stationarity is established. On each eligible wheel update the monitor substitutes $$v_x = 0$$ with variance $$0.0004\,\mathrm{(m/s)^2}$$. The finite variance gives the filter room to weigh that measurement. The monitor resumes passing through wheel speed when the visual test becomes ambiguous or the gyro sees a turn. A freshness check also lets the constraint expire during missing frames.

## Run both filters on the same wheel spin

I ran two copies of the planar EKF on each trial. Both received the same gyro data and filter settings, and Gazebo supplied the axle pose used to score them. One copy received raw wheel velocities. The other received the conditioned velocities. In the zero-friction replay, the camera keeps seeing the same two boxes while the wheel icons spin. Follow the filter input under the image. After the monitor has enough evidence, it drops to zero while the baseline estimate keeps moving down the floor.

<figure>
  <video controls playsinline preload="none" width="1280" height="720" style="display: block; width: 100%; height: auto;" poster="{{ '/assets/img/2dslam/return/camera-wheel-spin-replay-poster.webp' | relative_url }}" aria-label="Same-run camera and wheel rotation beside baseline and camera-assisted odometry in the zero-grip test">
    <source src="{{ '/assets/img/2dslam/return/camera-wheel-spin-replay.mp4' | relative_url }}" type="video/mp4">
    <a href="{{ '/assets/img/2dslam/return/camera-wheel-spin-replay.mp4' | relative_url }}">Download the zero-grip comparison</a>
  </video>
  <figcaption>Fresh Gazebo run at simulation speed. The wheel icons replay the measured joint angles, and the left panel shows what forward speed the camera-assisted filter receives. At the end of this run, the baseline was 96.1 cm off and the camera-assisted estimate was 4.8 cm off.</figcaption>
</figure>

<figure>
  <img src="{{ '/assets/img/2dslam/return/camera-slip-trials.webp' | relative_url }}" width="1441" height="775" style="height: auto;" alt="In two wheel-spin runs the baseline estimate climbs to about 97 centimeters while the chassis stays near zero. The camera-assisted estimate ends near 34 centimeters in one run and 8 centimeters in the other." loading="lazy">
  <figcaption>Forward position from the two saved paired trials. The dotted markers show when the first zero-speed substitutions reached the camera-assisted filter. The benchmark scores error in both horizontal axes.</figcaption>
</figure>

In the original two zero-friction trials, the final XY errors fell from **96.7 cm to 34.0 cm** in the first run and from **96.4 cm to 7.7 cm** in the second. The first corrections began 0.44 and 0.52 seconds into the runs. Gaps in camera evidence let wheel speed through again and account for some of the remaining drift. A zero-speed update can curb new drift. It leaves the filter without a known position to return to after earlier motion has already been integrated.

I also ran a crawl, straight drive, pivot, and reversal sequence in the workshop, plus a low-traction straight and square and a test with the camera stream disabled. The monitor changed no wheel samples in those seven trials. The paired position RMSE differed by less than 0.02 cm. The low-traction square is an important boundary for this approach. The chassis can be moving and slipping at the same time, so detecting stationarity can only cover part of the translation problem.

For the physical robot, the first experiment is still a synchronized log with calibrated encoders, gyro, and a fixed camera. Slow driving and real lighting will show how often still scenes and slowly changing images get confused. An overhead reference would let me measure false stops and delay before trusting the constraint on hardware. To correct the robot's pose in a map, I'd then need observations tied to the room, such as AprilTags at surveyed locations. The camera experiment here gives me a narrower measurement to test first: when the wheels turn, can I tell whether the chassis is actually standing still?

---

[Previous: Gyro fusion]({% post_url 2026-12-31-2d-slam-robot-gyro-fusion %}) · [Back to the prototype]({% post_url 2026-06-09-2d-slam-robot-prototype %})
