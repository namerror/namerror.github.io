---
layout: blog_post
title: "UniJumpingBot, Part 3 — Making a Wide Turn Tighter"
categories: robotics control simulation
date: 2027-01-01 15:23:26 -0500
math: true
---

Once UniJumpingBot could balance on its crowned tire and stop creeping forward, I wanted it to turn left and right while rolling. I got there in two steps. First I found a steering command that could keep building a turn. Then I changed when the robot slowed down and sped back up. On the same simulated tire, that brought the effective turn radius from about two and a half meters to about one meter or less in the nominal trials.

[Part 1]({% post_url 2026-12-28-unijumpingbot-first-roll-and-hop %}) · [Part 2]({% post_url 2026-12-30-unijumpingbot-crowned-wheel-and-forward-drift %}) · **Part 3** · [Part 4]({% post_url 2027-01-01-unijumpingbot-waypoint-navigation %})

## Making a turn that holds after release

The reaction wheel normally keeps the chassis upright. Changing its spin applies a sideways roll torque to the chassis, moving the crowned tread's ground contact toward a shoulder. While the tire rolls, the lean and the ground contact can change the robot's heading. My early tests showed how sensitive that motion was. Some turns went the other way when I halved the physics timestep. On the current model, a single torque kick could turn the chassis a few degrees, and the recovery could take back part of that turn. Asking for a sustained lean could push the rotor to its speed limit.

Repeated kicks gave me a way to accumulate the heading change that survived each recovery. I kept that pulse train as a comparison and made **yaw-rate feedback** the default. A left or right command asks for a rate of change in chassis heading. The controller compares that request with a filtered estimate from the IMU gyro, corrected for chassis tilt. It adds a bounded steering torque to the existing roll-balance torque.

$$
\tau_{\mathrm{steer}}
= \operatorname{clamp}\!\left(
K_\psi(\dot\psi_{\mathrm{target}}-\widehat{\dot\psi}),
\ \pm\tau_{\max}
\right)
$$

Here $$K_\psi$$ sets how strongly the controller responds to yaw-rate error. The roll loop still works to bring the chassis upright. If the added steering torque would spin the rotor faster near its limit, the controller fades it out to leave room for balance corrections. It also gates steering on speed and tilt. The robot turns through a series of small leans and recoveries, so I judged the maneuver by the heading it kept after release. In the nominal five-second tests, the default controller retained about **17–19°** across left and right turns in forward and reverse.

## Slowing down at the right time

A useful way to think about the path is to take $$s$$ as distance traveled and $$\chi$$ as the direction the axle is moving. For a circular arc, the radius is

$$
R = \frac{1}{|\mathrm{d}\chi/\mathrm{d}s|}
  = \frac{|v|}{|\dot\chi|}.
$$

The controller measures chassis yaw, while this equation describes the direction of the axle's path. I used the axle trace to estimate radius. I split it into two halves of equal length and compared their directions, which gave me one radius for the whole maneuver even as the axle wobbled through individual leans and recoveries.

My first attempt slowed the robot and asked it to turn on the same tick, then sent it straight back to cruise at release. In the forward trials, most of the heading change disappeared during recovery. I split the maneuver into three stages. The robot ramps toward **0.06 m/s**, waits briefly before steering, then holds the slower speed for a moment after steering ends so the chassis and rotor can settle before cruise resumes.

<figure>
  <img src="{{ '/assets/img/unijumpingbot/tight-turn-axle-path.webp' | relative_url }}" width="1200" height="525" style="height: auto;" alt="Two wheel-axle paths on the same scale. The staged tight turn covers roughly a third of the distance of the cruise turn during the same five-second left command." loading="lazy">
  <figcaption>Reproduced MuJoCo trials with the stock crown and the same five-second forward-left command. Both paths start at the open dot. The colored dots mark where the axle was when steering was released. After two more seconds of rolling, both trials had kept about 17° of heading change.</figcaption>
</figure>

Across the four nominal turns on the stock tire, the staged profile brought the effective radius from **2.50–2.72 m** to **0.67–1.03 m**. The axle traveled about **33 cm** during the command, down from about a meter. Narrowing the crown in the model barely changed the radius, while increasing resistance to twisting at the contact patch could almost wipe out the turn. I kept the stock tire in the model and took the contact result as something to measure on a real tread and floor.

## A tighter turn still takes time

The tight-turn mode lets the robot bend its path in less space. It still takes several seconds to change heading, and a steering request at rest barely turns the chassis. I'm considering adding a powered **yaw joint** between the rolling fork and the guide. It would let me aim the wheel relative to the chassis and test whether I can turn faster without slowing to a crawl. I'd want to see how much fork rotation actually changes the path at the contact patch, and how the joint could lock for jumping.

The slow turn gives me a starting point for navigation. A route can ask for arcs the robot has shown it can follow and leave room for it to keep rolling through them.

[Steering controller and trial notes](https://github.com/namerror/UniJumpingBot/blob/6c83fdc82b020c18640ab7035b74c41528a1de1b/docs/CONTROL.md#rolling--temporary-corner-speed-limit-currently-used)

---

[Part 1]({% post_url 2026-12-28-unijumpingbot-first-roll-and-hop %}) · [Part 2]({% post_url 2026-12-30-unijumpingbot-crowned-wheel-and-forward-drift %}) · **Part 3** · [Part 4]({% post_url 2027-01-01-unijumpingbot-waypoint-navigation %})
