---
layout: blog_post
title: "2D SLAM Robot, Part 3 — Letting the Gyro Measure the Turn"
categories: robotics slam ros2 localization ekf
date: 2026-12-31
math: true
---

[Part 1: The prototype]({% post_url 2026-06-09-2d-slam-robot-prototype %}) · [Part 2: Wheel odometry]({% post_url 2026-12-29-2d-slam-robot-wheel-odometry %}) · **Part 3: Gyro fusion** · [Part 4: Camera-assisted odometry]({% post_url 2027-01-01-2d-slam-robot-camera-odometry %})

My wheel-only square failed mainly at the corners. The same wheel model that worked well on a slow straight could miss an entire pivot by tens of degrees. The error even changed sign on a lower-grip floor. I kept the wheel-based estimate of forward speed and gave the job of measuring the turn to a simulated MPU6050 gyro. Then I compared both estimates against the same Gazebo motion.

## Split forward motion from rotation

I placed the simulated IMU at the axle midpoint with its axes aligned to `base_link`. It publishes at 100 Hz in simulation time with Gaussian noise on the acceleration and angular velocity channels. For localization I configured the planar Extended Kalman Filter (EKF) from ROS's `robot_localization` package. The wheel input supplies forward velocity and a soft zero lateral velocity. The gyro supplies yaw rate, the angular velocity about the robot's vertical axis. The filter uses those velocity measurements to estimate a running pose.

A simplified view of the motion being estimated is

$$
\dot{x}=v_x\cos\psi-v_y\sin\psi,\qquad
\dot{y}=v_x\sin\psi+v_y\cos\psi,\qquad
\dot{\psi}=\omega_z.
$$

Here $$v_x$$ and $$v_y$$ are velocities in the robot's frame, and $$x$$ and $$y$$ are positions in the odometry frame. This explains why a better heading can improve the XY estimate without changing how I measure forward speed. The filter projects that speed along a better direction. Since the gyro supplies a rate, heading can still drift as small rate errors accumulate.

I left wheel pose and wheel yaw rate out of the EKF input. The wheel pose would bring back the heading error I was trying to isolate. The lateral measurement expresses the expectation that the robot usually rolls forward or backward, with finite uncertainty so the filter can account for model error. I used standard deviations of 0.01 m/s for wheel forward speed, 0.02 m/s for the lateral constraint, and 0.01 rad/s for gyro yaw rate. The forward figure covers the scale of encoder quantization over the 80 ms speed window. The gyro figure is more conservative than the injected 0.003 rad/s white noise. These are tuning values for this model.

I shortened the wheel velocity rolling mean from ten samples to four and published a speed estimate at each 50 Hz controller update. That reduces lag and gives the filter evenly timed samples. The wheel estimate is still published on `/odom` for comparison. I turned off its transform broadcaster so the EKF is the single publisher of `odom → base_link`, and it publishes the fused estimate at 50 Hz on `/odometry/filtered`. Gazebo's world pose stays on the evaluation side of the experiment.

## Compare against the same motion

The first corner is where the two estimates start to split. Watch the camera turn while the orange wheel estimate draws a tidy right angle. The blue gyro-fused estimate carries the larger turn into the next straight leg and follows the simulated axle.

<figure>
  <video controls playsinline preload="none" width="1280" height="720" style="display: block; width: 100%; height: auto;" poster="{{ '/assets/img/2dslam/return/gyro-square-replay-poster.webp' | relative_url }}" aria-label="Synchronized Gazebo camera and top-down paths for wheel-only and gyro-fused odometry">
    <source src="{{ '/assets/img/2dslam/return/gyro-square-replay.mp4' | relative_url }}" type="video/mp4">
    <a href="{{ '/assets/img/2dslam/return/gyro-square-replay.mp4' | relative_url }}">Download the gyro-fusion square replay</a>
  </video>
  <figcaption>Onboard camera and pose traces from a fresh workshop run at 1.75× speed. The dark trace in both panels is the same Gazebo axle path. The wheel-only estimate finished 24.3 cm from the reference. The fused estimate finished 0.7 cm away.</figcaption>
</figure>

In the original benchmark, the magnitude of final yaw error fell from **47.43° to 0.47°** in the stock-floor pivot. The final XY error stayed about the same because the axle barely translated during the pivot. On the stock-floor square, the final XY error fell from **23.86 cm to 0.39 cm**. On the low-grip square, heading improved as well, but the final position was still off by **4.20 cm**. The stock straight slightly favored the raw wheels, with XY RMSE of 0.09 cm versus 0.27 cm for the fused estimate. That run was already easy for the wheel model.

<figure>
  <img src="{{ '/assets/img/2dslam/return/gyro-paired-errors.webp' | relative_url }}" width="1441" height="744" style="height: auto;" alt="Paired measurements show lower final yaw error in both pivots and lower final position error in both squares with gyro fusion." loading="lazy">
  <figcaption>Absolute endpoint errors from the tuned IMU benchmark. Each pair of bars compares raw wheel odometry and fused odometry from the same run. The pivot and square panels use different units.</figcaption>
</figure>

## A warning about slip has a short memory

I also wrote a diagnostic node to see when the two sensors disagreed. It shifts the timestamps of the averaged wheel speeds back 40 ms to the center of the averaging window. Over a shared 0.35 s window it compares the mean wheel yaw rate to the mean gyro yaw rate. For longitudinal slip it compares the change in wheel speed with the change indicated by the accelerometer:

$$
e_v = \big[v_{\mathrm{wheel}}(t_1)-v_{\mathrm{wheel}}(t_0)\big]
- \int_{t_0}^{t_1}\!\big(a_x(t)-a_{x,0}\big)\,\mathrm{d}t.
$$

The baseline $$a_{x,0}$$ comes from the robot at rest and includes the effect of its resting pitch on the forward accelerometer axis. A change of pitch can still produce a warning on its own. The node flags a forward residual of at least 0.08 m/s or a yaw-rate mismatch of at least 0.07 rad/s as possible slip on `/diagnostics`.

To see what this check could miss, I ran two straight commands with floor friction set to zero. The wheels spun and the chassis stayed effectively still. The diagnostic warned when wheel speed rose and again when it fell. Once the wheels were spinning steadily, both the wheel speed *change* and the chassis acceleration were near zero, so the warning cleared. The filter still received a positive forward speed and accumulated about **0.97 m** of false travel.

That gave the camera a specific job. During sustained wheel spin, I needed a way to observe that the chassis was still, even after the acceleration transient had passed.

---

[Previous: Wheel odometry]({% post_url 2026-12-29-2d-slam-robot-wheel-odometry %}) · [Next: Camera-assisted odometry]({% post_url 2027-01-01-2d-slam-robot-camera-odometry %})
