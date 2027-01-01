---
layout: blog_post
title: "UniJumpingBot, Part 1 — A Unicycle That Hops"
categories: robotics mechanism control simulation
date: 2026-12-28
math: true
---

Could a robot balance on a single driven wheel on flat ground, then use that same wheel assembly as a foot for a jump? The long-term goal is to roll between obstacles and hop when a step interrupts the route. I started with two smaller experiments on level ground. One model balances and drives forward and backward. The other starts on a planted foot and makes a vertical hop.

**Part 1** · [Part 2]({% post_url 2026-12-30-unijumpingbot-crowned-wheel-and-forward-drift %}) · [Part 3]({% post_url 2027-01-01-unijumpingbot-tighter-steering %}) · [Part 4]({% post_url 2027-01-01-unijumpingbot-waypoint-navigation %})

Building both models changed how I think about control. For rolling, I had to work backward from the motion I wanted to the torque a motor could apply and the signals the robot could measure. For jumping, I had to work out how much of that job the spring, stop, and damper could do on their own.

## One wheel assembly, two jobs

The wheel assembly has two parallel rims on a shared drive axis. Both turn together. In the rolling pose, the axle is horizontal and the rims run on their treads. In the jumping pose, the axle is vertical and the lower rim lies flat against the floor. The same assembly that carries the robot while rolling gives it a wider footprint for loading the spring.

<figure>
  <img src="{{ '/assets/img/unijumpingbot/cad-concepts.webp' | relative_url }}" width="1440" height="1224" style="height: auto;" alt="Two FreeCAD concepts at the same scale. The rolling robot stands on two upright rims. The jumping robot sits on a flat lower rim with its spring compressed." loading="lazy">
  <figcaption>FreeCAD comparison at the same scale. The guide is locked for rolling on the left and the spring is compressed for launch on the right.</figcaption>
</figure>

Both concepts use a chassis that slides along a central guide. A ride-height lock fixes that guide during rolling, so spring motion stays out of the balance problem. In the jump pose the guide can slide, and a separate latch holds the spring compressed until release. I chose a straight guide because each millimeter of spring compression gives a millimeter of launch stroke. It also puts the thrust line near the center of the chassis, where it has less leverage to tip the robot.

This design is not final, and the transformation between rolling and jumping hasn't been designed yet. The two poses live in separate FreeCAD assemblies. The rolling model holds the axle in a fork, and the jumping model holds it upright on a short pedestal. One idea for rotating the wheel assembly 90° is to route the axle support around one side of the wheel, like a single-sided bicycle fork. That could free up space for the plates to swing. The next drawing would need to show that they clear the chassis through the full rotation and that the lock has a direct path for launch and landing loads.

## Asking the robot to lean

Balancing and accelerating use the same motor. If the chassis tips forward at a stop, the wheel rolls forward to catch it. To accelerate from upright, the wheel initially moves back to start a forward lean. Then it comes forward under the chassis. That brief movement in the opposite direction helped me understand why a speed request should first become a lean target.

I used **cascaded feedback**. The outer loop turns speed error into a bounded pitch target. The inner proportional–derivative (PD) loop turns pitch error into motor torque and uses the measured pitch rate to damp the motion.

$$
\begin{aligned}
e_v &= v_{\mathrm{target}} - v_{\mathrm{est}} \\
\theta_{\mathrm{target}}
  &= \operatorname{clamp}(K_v e_v,\ \pm\theta_{\max}) \\
\tau_{\mathrm{drive}}
  &= K_p(\theta_{\mathrm{target}} - \theta_{\mathrm{est}})
     - K_d \omega_{\mathrm{pitch}}
\end{aligned}
$$

Here $$e_v$$ is the speed error, $$\theta_{\max}$$ is the pitch limit, and $$\omega_{\mathrm{pitch}}$$ is the measured pitch rate. The gains $$K_v$$, $$K_p$$, and $$K_d$$ set the response to speed error, pitch error, and pitch rate, respectively.

Using the gyro rate for the damping term also means a change in target pitch produces no sudden jump through that term. I ramp the speed request before it enters the outer loop, which gives the balance loop a more gradual change to follow.

Side-to-side balance has a different constraint. An internal **reaction wheel** applies torque to the chassis by changing its own spin. I used PD feedback on roll and added a term that nudges the rotor speed back toward zero. Catching the current lean and keeping enough rotor speed in reserve for the next correction are both part of the job. A persistent sideways disturbance can still drive the rotor to its speed limit. Thinking through that case made it clear why I'd want to center the chassis mass before tuning the controller around an offset.

## Using the signals a robot can measure

The first rolling controller read attitude and shaft speeds directly from MuJoCo. That let me check the feedback laws before introducing sensor estimates. I then replaced those inputs with a simulated IMU and encoders. The controller now has to infer the quantities it feeds back.

A **complementary filter** uses the gyroscope to follow quick changes in orientation and the accelerometer to bring the estimated up direction back toward gravity over time. Gyro bias can accumulate, and acceleration from driving can pull the apparent up direction away from vertical. Working through that tradeoff helped me see why I want the accelerometer to correct the estimate gradually.

The drive encoder measures shaft rotation relative to the chassis. To estimate forward speed near upright, I combine that rate with the chassis pitch rate and assume the tread is rolling without slipping. The encoder estimates speed by counting ticks over a short window. A longer window makes the estimate less jumpy near standstill and adds lag when the wheel changes speed. Those are choices about what the feedback loop gets to see and how soon it sees it.

<figure>
  <video controls playsinline preload="none" width="960" height="540" style="display: block; width: 100%; height: auto;" aria-label="MuJoCo simulation of the unicycle recovering from a lean, rolling forward, pausing, and reversing" poster="{{ '/assets/img/unijumpingbot/rolling-poster.webp' | relative_url }}">
    <source src="{{ '/assets/img/unijumpingbot/rolling-balance.mp4' | relative_url }}" type="video/mp4">
    <a href="{{ '/assets/img/unijumpingbot/rolling-balance.mp4' | relative_url }}">Download the simulated rolling run</a>
  </video>
  <figcaption>MuJoCo replay at real speed. The robot catches its initial lean, drives forward, slows, and reverses.</figcaption>
</figure>

![Rolling telemetry showing that sideways lean settles quickly while pitch continues to oscillate and forward speed overshoots the request.]({{ '/assets/img/unijumpingbot/rolling-response.png' | relative_url }})

*Telemetry from the same scenario. The dashed speed trace is the raw request, which the controller ramps internally. The solid speed trace and both tilt traces come from the simulator and are used to evaluate the run.*

The replay shows that the model can recover and change direction. The plot shows how speed and tilt responded to each command. Roll settled quickly, while pitch kept oscillating and forward speed overshot the request. Staying upright and tracking a speed well are separate outcomes. The two treads also give the model some lateral support, so this run leaves me with a question about how much roll correction the reaction wheel would need with a narrower contact.

## Getting the foot off the floor

The first hop is an **open-loop release**. The simulator starts at the instant the latch would open, with the spring compressed and the foot planted. As the spring extends, it pushes the chassis up and the foot down. That push against the floor gives the whole robot its upward impulse. Near the end of the stroke, a compliant travel stop picks up the foot. The chassis has to lift itself through the stroke and then bring the foot up to speed. That pickup is one reason the spring needs to store more energy than the robot carries into flight.

<figure>
  <video controls playsinline preload="none" width="960" height="540" style="display: block; width: 100%; height: auto;" aria-label="Slow-motion MuJoCo simulation of the spring extending, lifting the flat foot, and compressing after touchdown" poster="{{ '/assets/img/unijumpingbot/jump-apex.webp' | relative_url }}">
    <source src="{{ '/assets/img/unijumpingbot/vertical-hop.mp4' | relative_url }}" type="video/mp4">
    <a href="{{ '/assets/img/unijumpingbot/vertical-hop.mp4' | relative_url }}">Download the simulated hop</a>
  </video>
  <figcaption>Reproduced MuJoCo run at one-third speed. The spring extends against the planted plate, the travel stop lifts the plate into flight, and the guide compresses again after touchdown.</figcaption>
</figure>

Launch and landing call for different responses along the same guide. I modeled a damper that adds resistance when the guide compresses. That lets the spring extend with light damping on launch and dissipates more energy as the chassis keeps moving downward after the foot touches. The damper responds to the slide's direction of motion throughout the hop. The simulation records touchdown to measure the flight, and the damping law works without that event as an input.

Watching the centered model leave the floor and land showed me the sequence I wanted from the mechanism. Changing the simulation timestep shifted the hop height, which made me cautious about using the model to size parts for impact. I'd want to measure spring force, guide friction, and the response of the travel stop, then see how the landing changes when the plate touches down on an edge.

## What I want to learn next

The next challenge is the handoff between these two behaviors. Before releasing the spring, the robot needs a planted foot and a stable launch pose. After landing, it needs to return to a pose the rolling controller can recover from. Clearing a step will also take forward motion and room for the plate and chassis to pass the edge. The two experiments give me a way to think about that handoff in terms of what the mechanism can do, what the sensors can tell me, and when the balance controller can take over.

---

**Part 1** · [Part 2]({% post_url 2026-12-30-unijumpingbot-crowned-wheel-and-forward-drift %}) · [Part 3]({% post_url 2027-01-01-unijumpingbot-tighter-steering %}) · [Part 4]({% post_url 2027-01-01-unijumpingbot-waypoint-navigation %})
