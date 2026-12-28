---
layout: blog_post
title: "UniJumpingBot — A Unicycle That Hops"
categories: robotics mechanism control simulation
date: 2026-12-28
---

Could a robot balance on a single driven wheel on flat ground, then use that same wheel assembly as a foot for a jump? The long-term goal is to roll between obstacles and hop when a step interrupts the route. I started with two smaller experiments on level ground. One model balances and drives forward and backward. The other starts on a planted foot and makes a vertical hop.

## One wheel assembly, two jobs

The wheel assembly has two parallel rims on a shared drive axis. Both turn together. In the rolling pose, the axle is horizontal and the rims run on their treads. In the jumping pose, the axle is vertical and the lower rim lies flat against the floor. The same assembly that carries the robot while rolling gives it a wider footprint for loading the spring.

<figure>
  <img src="{{ '/assets/img/unijumpingbot/cad-concepts.webp' | relative_url }}" width="1440" height="1224" style="height: auto;" alt="Two FreeCAD concepts at the same scale. The rolling robot stands on two upright rims. The jumping robot sits on a flat lower rim with its spring compressed." loading="lazy">
  <figcaption>FreeCAD comparison at the same scale. The rolling guide is extended and locked on the left. The jumping guide is compressed by 30 mm on the right.</figcaption>
</figure>

Both concepts use a chassis that slides along a central guide. A ride-height lock fixes that guide during rolling, so spring motion stays out of the balance problem. In the jump pose the guide can slide, and a separate latch holds the spring compressed until release. I chose a straight guide because each millimeter of spring compression gives a millimeter of launch stroke. It also puts the thrust line near the center of the chassis, where it has less leverage to tip the robot.

This design is not final, and the transformation between rolling and jumping hasn't been designed yet. The two poses live in separate FreeCAD assemblies. The rolling model holds the axle in a fork, and the jumping model holds it upright on a short pedestal. One idea for rotating the wheel assembly 90° is to route the axle support around one side of the wheel, like a single-sided bicycle fork. That could free up space for the plates to swing. The next drawing would need to show that they clear the chassis through the full rotation and that the lock has a direct path for launch and landing loads.

## Catching two kinds of lean

Balancing fore and aft is a matter of moving the ground contact back under the chassis. If the chassis pitches forward, the drive wheel can roll forward to catch it. To accelerate on purpose, the controller first asks for a small forward lean, then drives under the chassis. The speed error sets the target pitch, and a proportional–derivative controller uses pitch error and pitch rate to set drive torque.

Side-to-side lean needs a different actuator. An internal reaction wheel spins about a front-to-back axis. Accelerating that rotor applies an opposite torque to the chassis. The roll controller uses the lean angle and rate to decide how hard to push, with an extra term that biases the rotor toward zero speed so it has room for the next correction. A persistent lean can still use up that room.

The first controller read chassis attitude and rates directly from MuJoCo. The current version takes simulated gyroscope and accelerometer samples with noise and bias. A complementary filter follows the gyro for quick rotations and uses the accelerometer to correct the estimated up direction over time. Acceleration from driving can also tilt that apparent up direction. Both rotating assemblies get simulated encoders. Counting ticks over a 10 ms window gives the controller a shaft-speed estimate that moves in discrete steps, especially at low speed.

<figure>
  <video controls playsinline preload="none" width="960" height="540" style="display: block; width: 100%; height: auto;" aria-label="MuJoCo simulation of the unicycle recovering from a lean, rolling forward, pausing, and reversing" poster="{{ '/assets/img/unijumpingbot/rolling-poster.webp' | relative_url }}">
    <source src="{{ '/assets/img/unijumpingbot/rolling-balance.mp4' | relative_url }}" type="video/mp4">
    <a href="{{ '/assets/img/unijumpingbot/rolling-balance.mp4' | relative_url }}">Download the simulated rolling run</a>
  </video>
  <figcaption>Seven-second MuJoCo replay at real speed. The robot catches its initial lean, drives forward, pauses, then reverses. The fixed camera and floor tiles make it easier to see how far it moves.</figcaption>
</figure>

![Two time plots from a seven-second rolling run. Speed tracks forward and reverse requests with some overshoot. Roll falls quickly from seven degrees, and pitch changes with the direction of motion.]({{ '/assets/img/unijumpingbot/rolling-response.png' | relative_url }})

*Telemetry from the same scenario. The dashed speed trace is the raw request, which the controller ramps internally. The solid speed trace and both tilt traces come from the simulator and are used to evaluate the run.*

I started the model at **7° of roll and 3° of pitch**, held the speed request at zero for a second, then asked for **+0.20 m/s**, a stop, **−0.20 m/s**, and a final stop. It moved **0.408 m forward** and **0.307 m backward** during the two motion windows. Peak sideways drift was **29 mm**, and the larger of the two tilt angles at the end was **1.1°** in magnitude. The reaction wheel peaked at **196 rad/s**. The plot shows where the controller still needs work. Roll settled near zero, while pitch continued to oscillate and the model ran above the forward speed request for much of that window. The two treads provide some lateral support, and the controller has no heading loop, so I read this as a first straight-line balance check for this particular geometry.

## Getting the foot off the floor

I sized the first hop around a **1 kg** model, a **30 mm** spring stroke, and a target rise of **100 mm** after takeoff. Multiplying mass by gravity and target height gives about **0.98 J** of kinetic energy at takeoff. The spring needs more than that. While the foot is still on the floor, the chassis rises and accelerates on its own. At the end of the stroke, a compliant stop picks up the foot. The chassis slows as it brings the foot up to speed, which costs energy. That simple pickup model put the spring budget around **1.4 J**, corresponding to about **3.1 N/mm** at 30 mm compression.

<figure>
  <video controls playsinline preload="none" width="960" height="540" style="display: block; width: 100%; height: auto;" aria-label="Slow-motion MuJoCo simulation of the spring extending, lifting the flat foot, and compressing after touchdown" poster="{{ '/assets/img/unijumpingbot/jump-apex.webp' | relative_url }}">
    <source src="{{ '/assets/img/unijumpingbot/vertical-hop.mp4' | relative_url }}" type="video/mp4">
    <a href="{{ '/assets/img/unijumpingbot/vertical-hop.mp4' | relative_url }}">Download the simulated hop</a>
  </video>
  <figcaption>Reproduced MuJoCo run at one-third speed. The spring extends against the planted plate, the travel stop lifts the plate into flight, and the guide compresses again after touchdown.</figcaption>
</figure>

The simulation starts with the spring compressed at the instant of release. The winch and latch are represented by that starting state. A damper applies extra resistance when the slide compresses, so the model can dissipate energy after touchdown while keeping launch extension lightly damped. At a **0.5 ms** physics step, the robot left the floor at **1.27 m/s**, stayed airborne for **0.262 s**, and its center of mass rose **82 mm** above its takeoff height. Halving the timestep raised the result to **86 mm**. With estimated masses and a simplified foot contact, those figures give me a first sense of scale. I’ll need hardware measurements to size parts around landing loads.

## What I want to learn next

The rolling question is how much balance authority is left once the mass distribution, motor limits, and tread grip come from real parts. For the hop, I want to measure spring force and guide friction, then see how a small mass offset changes the launch and whether the plate lands on an edge. The centered hop gives me a baseline for those comparisons.

A vertical hop can answer those questions on a flat floor. Clearing a step will also take a forward impulse and enough room for the plate and chassis to pass the edge. The design I’m working toward has to do all of that after switching poses and then get back onto its rolling treads.
