---
layout: blog_post
title: "UniJumpingBot, Part 2 — Stopping Forward Drift on a Crowned Tire"
categories: robotics mechanism control simulation
date: 2026-12-30
math: true
---

I replaced UniJumpingBot’s two spaced treads with one rounded tire so I could eventually steer by leaning. Once I had the new rolling model balancing in MuJoCo, I found a smaller problem. With the speed command at zero, the robot would stay upright and keep creeping forward. Its balance controller was catching the lean, but the speed controller needed that creep to hold the angle where the robot could balance.

[Part 1]({% post_url 2026-12-28-unijumpingbot-first-roll-and-hop %}) · **Part 2** · [Part 3]({% post_url 2027-01-01-unijumpingbot-tighter-steering %}) · [Part 4]({% post_url 2027-01-01-unijumpingbot-waypoint-navigation %})

## Giving the wheel room to lean

The first rolling design had two rims on the same driven axle. Their spacing gave the robot a wide footprint. A small sideways torque from the internal reaction wheel could shift the load from one rim to the other while the chassis stayed nearly upright. A stronger pulse could put almost all the weight on one rim and produce a turn, but the heading response was sensitive to grip and the simulation timestep.

The new rolling wheel has a **crowned tread**. Its radius is largest in the middle and tapers toward both shoulders. As the robot leans sideways, the ground contact can move from the center toward a shoulder. I want to use that lean while rolling to change heading and eventually follow a curved path. The steering experiments gave different responses under different contact conditions, including turns in the opposite direction when I halved the physics timestep. Repeatable steering is still an open experiment.

<figure>
  <img src="{{ '/assets/img/unijumpingbot/crowned-rolling-wheel.webp' | relative_url }}" width="310" height="550" style="display: block; max-width: 100%; height: auto; margin: 0 auto;" alt="FreeCAD model of UniJumpingBot with one rounded tire centered in the rolling fork." loading="lazy">
  <figcaption>The revised rolling assembly in FreeCAD. The fork holds one tire with a curved profile across the tread.</figcaption>
</figure>

Changing the contact also meant retuning **roll**, the side-to-side tilt. The reaction wheel can tip the chassis by changing its own spin. On the crown, the old roll gains failed to recover from a small lean. I retuned the roll angle and rate gains together with the rotor-speed feedback. The new tuning lets the chassis lean so gravity can help bring the rotor speed back toward zero and free up room for the next correction. The slow forward drift showed up in **pitch**, the fore-and-aft tilt controlled by the drive wheel.

## Why zero speed called for a backward lean

In the upright rolling model, the center of mass sits a few millimeters ahead of the drive axle. Gravity therefore pulls the chassis forward. Near upright on level ground, I can think of the resting pose as the pitch angle that puts the center of mass vertically over the wheel support. If the center of mass is a distance $$d$$ ahead of the axle and a height $$h$$ above it at upright, the simplified balance angle is

$$
\begin{gathered}
d\cos\theta_{\mathrm{balance}} + h\sin\theta_{\mathrm{balance}} = 0 \\
\theta_{\mathrm{balance}} = \arctan\!\left(-\frac{d}{h}\right)
\end{gathered}
$$

Positive pitch means a forward lean, so the negative result gives a slight backward lean. That made zero speed and zero pitch two different targets.

The controller uses two nested loops. The outer loop compares the ramped speed target with an estimate from the chassis gyro and the drive encoder. The encoder measures rotation relative to the chassis. The drive joint’s positive axis points opposite the chassis pitch axis, so the estimate subtracts the encoder rate from the gyro’s pitch-axis rate. Near upright and with the tread rolling without slipping, multiplying by the wheel radius $$R$$ gives the estimated forward speed.

$$
\begin{aligned}
v_{\mathrm{est}} &= R(\omega_{\mathrm{pitch}} - \omega_{\mathrm{drive}}) \\
e_v &= v_{\mathrm{target}} - v_{\mathrm{est}}
\end{aligned}
$$

The old outer loop used **proportional (P)** feedback. Its lean request, before clipping, was $$\theta_{\mathrm{target}} = K_v e_v$$. At a stop, the request was zero whenever the estimated speed was zero. The loop could ask for a backward lean only while the wheel was creeping forward and producing a negative speed error. Turning up the proportional gain could make a smaller creep produce the needed lean. A nonzero lean request would still depend on a speed error.

## Adding a pitch trim that persists at a stop

I added **integral** action to the outer loop, making it proportional–integral (PI). The additional term, $$\theta_{\mathrm{trim}}$$, is a pitch offset learned from the accumulated signed speed error. Integrating speed error over time gives a distance. The integral gain $$K_i$$ converts that distance to an angle.

$$
\begin{aligned}
\theta_{\mathrm{trim}}(t) &= K_i \int_0^t e_v(s)\,\mathrm{d}s \\
\theta_{\mathrm{target}}
  &= \operatorname{clamp}(K_v e_v + \theta_{\mathrm{trim}},\ \pm\theta_{\max})
\end{aligned}
$$

In the implementation the trim starts at zero. Each tick uses the stored trim to set the lean target, then adds a small correction for the next tick. Here $$\Delta t$$ is one control interval and the clamp bounds the trim.

$$
\begin{aligned}
\theta_{\mathrm{trim}}[k+1]
  &= \operatorname{clamp}\bigl(\theta_{\mathrm{trim}}[k] + K_i \Delta t\,e_v[k], \\
  &\qquad \pm\theta_{\mathrm{trim,max}}\bigr)
\end{aligned}
$$

When the robot creeps forward at a stop, the negative error gradually builds a backward trim. As the speed error goes to zero, each new correction goes to zero and the stored trim holds the backward lean. The robot can move briefly while it learns that offset. The update also pauses if it would push a saturated lean or motor command farther into its limit. An error that pulls the command back from the limit can still update the trim. This is the controller’s **anti-windup** rule.

The inner loop still uses **proportional–derivative (PD)** pitch control. It applies drive torque based on the difference between requested and estimated pitch, with damping from the measured pitch rate.

$$
\tau_{\mathrm{drive}}
  = K_p(\theta_{\mathrm{target}} - \theta_{\mathrm{est}}) - K_d \omega_{\mathrm{pitch}}
$$

The outer loop learns where to balance and the inner loop acts on that request every tick. Putting the integral term in the speed loop makes persistent forward motion the error that adjusts the resting pitch.

## Checking what happened at a stop

<figure>
  <video controls playsinline preload="none" width="960" height="540" style="display: block; width: 100%; height: auto;" aria-label="Side-by-side simulation replay. The proportional speed controller creeps past its starting line while the proportional–integral speed controller stays near its line." poster="{{ '/assets/img/unijumpingbot/stop-drift-poster.webp' | relative_url }}">
    <source src="{{ '/assets/img/unijumpingbot/stop-drift-comparison.mp4' | relative_url }}" type="video/mp4">
    <a href="{{ '/assets/img/unijumpingbot/stop-drift-comparison.mp4' | relative_url }}">Download the stop comparison replay</a>
  </video>
  <figcaption>Reproduced MuJoCo runs with the same crowned-wheel model and sensor seed. Both receive a zero speed command from startup. The four-second replay begins after five seconds of settling, with an orange line marking each robot’s position at the start of the comparison.</figcaption>
</figure>

Over that window, the proportional speed loop crept forward about **12 cm**. With the PI loop, the robot stayed within **1 mm** of its starting position along the forward axis. I measured displacement from the simulator’s position. The controller itself still worked from the simulated IMU and encoders. I also added a regression check for settling at idle and after driving in either direction.

This test gave me a way to tell a balanced stop from a slow roll. The next steering question goes back to the contact patch. I want to see whether a small lean produces a repeatable heading change in both forward and reverse travel.

---

[Part 1]({% post_url 2026-12-28-unijumpingbot-first-roll-and-hop %}) · **Part 2** · [Part 3]({% post_url 2027-01-01-unijumpingbot-tighter-steering %}) · [Part 4]({% post_url 2027-01-01-unijumpingbot-waypoint-navigation %})
