---
title: "CI-MPC for Dexterous In-Hand Manipulation"
date: 2026-12-11
weight: 1
draft: false
author: ["Larry Hui", "Zihao Zhou", "Aashay Shah"]
tags: ["robotics", "manipulation", "contact-implicit MPC", "DDP", "trajectory optimization", "Drake", "dexterous hands", "Allegro", "finger gaiting", "operational space control", "MEAM 5170"]
description: "MEAM 5170 final project: when does contact-implicit MPC discover new, distant contacts? A re-implementation of CI-MPC with box-DDP on smoothed quasi-dynamic contact, on an Allegro and a Tesollo DG-3F-M hand, executed in Drake physics with five low-level controllers."
summary: "Does contact-implicit MPC discover new contacts and finger gaits, or only adjust the ones it has? We re-implemented CI-MPC (box-DDP on smoothed quasi-dynamic contact) on two robot hands, executed the plans in Drake physics with five low-level controllers, and ran fourteen experiments. Discovery is local, set by a 25 mm detection cutoff, and the planned forces transfer to physics while the planned motions don't."
showToc: true
math: true
disableAnchoredHeadings: false
editPost:
  URL: "https://github.com/larryhui7/CI-MPC-for-Dexterous-In-Hand-Manipulation"
  Text: "View Code on GitHub"
  appendFilePath: false
cover:
  video: "videos/allegro_free_zero_init_hand.mp4"
  image: "images/allegro_free_zero_init_hand.jpg"
  alt: "An Allegro hand rotating a free sphere held only by its fingers, oblique and top views"
  relative: true
  responsiveImages: false
---

<style>
.cm-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 14px; margin: 1.2em 0; }
.cm-grid figure { margin: 0; }
.cm-grid video, .cm-video { width: 100%; border-radius: 6px; display: block; }
.cm-cap { font-size: 0.85em; color: var(--secondary); margin-top: 6px; line-height: 1.45; }
.cm-cap b { color: var(--primary); }
.cm-figcap { text-align: center; font-style: italic; color: var(--secondary); font-size: 0.9em; margin-top: -0.6em; }
.cm-links { text-align: center; margin: 1.5em 0; }
.cm-links a { display: inline-block; margin: 4px 6px; padding: 8px 18px; border-radius: 6px; background: #8b1a1a; color: #fff !important; font-weight: 600; text-decoration: none; box-shadow: none !important; }
.post-content th .katex { text-transform: none; }
@media (max-width: 700px) { .cm-grid { grid-template-columns: 1fr; } }
</style>

<div class="cm-links">
  <a href="https://larryhui7.github.io/cimpc-in-hand/">Full project website</a>
  <a href="https://github.com/larryhui7/CI-MPC-for-Dexterous-In-Hand-Manipulation">Code</a>
  <a href="cimpc_poster.pdf">Poster (PDF)</a>
  <a href="cimpc_slides.pdf">Slides (PDF)</a>
</div>

<video class="cm-video" autoplay muted loop playsinline controls preload="auto" poster="images/allegro_free_zero_init_hand.jpg"><source src="videos/allegro_free_zero_init_hand.mp4" type="video/mp4"></video>
<p class="cm-figcap" style="margin-top:8px;">An Allegro hand rotates a free 6-DOF sphere, held against gravity by the fingers alone, using only the planner (left: oblique view, right: top view). The fingers start 10 mm from the ball and every solve starts from zero controls. Dots mark fingertips within 3 mm of the ball.</p>

## Overview

For our MEAM 5170 (Control and Optimization with Applications to Robotics) final project at Penn, Zihao Zhou, Aashay Shah and I studied **contact-implicit model predictive control** (CI-MPC) for in-hand manipulation, following Jiang et al. [1].

To turn an object far in the hand, a robot has to **finger gait**: decide which fingers touch, where and when. Searching over those contact sequences is combinatorial. CI-MPC avoids the search by *smoothing* contact, so that a gradient-based optimizer can make and break contacts on its own. The catch is that in exact contact, a finger that isn't touching the object has zero gradient. Smoothing gives it one, but only by letting the finger push across a gap, which a real hand can't do.

So our question was: **does CI-MPC discover new, distant contacts and finger gaits, or does it only adjust the contacts it already has?** We re-implemented the planner on two hands, a 3-finger Tesollo DG-3F-M and a 4-finger Allegro, added a second-order Drake [4] physics plant with five low-level controllers, and ran fourteen experiments. This page is a short summary. Every experiment, all 115 videos and the full derivations are on the [project website](https://larryhui7.github.io/cimpc-in-hand/).

![The two hands: a Tesollo DG-3F-M turning a valve, and an Allegro rotating a sphere](images/hands.png)
<p class="cm-figcap">Left: Tesollo DG-3F-M (3 fingers × 4 joints) turning a valve. Right: Allegro (4 × 4) rotating a sphere.</p>

**Short answer.** Discovery is local, but the limit is an explicit, tunable cutoff (the simulator's 25 mm contact-detection tolerance). It isn't a property of DDP or of the smoothing weight $\kappa$. Inside that radius, smoothing couples a finger to the object almost fully. Outside it, there is no gradient at all. On a hinge, the planner produces real finger gaits. On a free sphere under gravity, it holds and rotates the ball in physics, but by rolling and sliding the fingertips rather than by gaiting.

## Method

![CI-MPC block diagram: DDP planner on smoothed contact dynamics, and the contact controller](images/block_diagram.png)
<p class="cm-figcap">CI-MPC of Jiang et al. [1], redrawn with their equation numbers. Top: the 10 Hz planner. Bottom: the 100 Hz controller that turns the plan into joint torques.</p>

**Task.** The hand rotates a 4 cm-radius sphere about the vertical axis at a commanded $\omega_{\mathrm{ref}} = 0.79$ rad/s (362° in 8 s). The sphere either sits on a damped vertical hinge or is free in 6 DOF, held against gravity by the fingers alone (there the commanded speed is 0.29 rad/s).

### Smoothed quasi-dynamic contact

Following Pang et al. [2], inertia is neglected. Each step ($h = 0.1$ s) commands the joints to $q_a + u$, and the motion $v$ solves a convex program (CQDC) that keeps each contact $i$, with gap $\phi_i$, inside its friction cone. Smoothing replaces the contact constraints with a log barrier of weight $1/\kappa$:

$$
v^\star = \arg\min_v \ \tfrac12 v^\top Q v + b(u)^\top v - \frac{1}{\kappa}\sum_i \log \psi_i(v;\phi_i).
$$

Every contact then pushes, even across a gap, with force

$$
\lambda_i = \frac{1}{\kappa\,\psi_i(v^\star;\phi_i)} > 0 \quad\Longrightarrow\quad \frac{\partial f_\kappa}{\partial u} \neq 0 \ \text{ before contact.}
$$

As $\kappa \to \infty$ this becomes exact contact. This is how CI-MPC gets a gradient toward contacts it doesn't have yet. For a fingertip at rest at gap $\varphi$, the force works out to about $F \approx 2\mu/(\kappa\varphi)$. At $\kappa = 100$ and $\mu = 1$ that is 20 N at 1 mm, 4 N at 5 mm and 2 N at 10 mm, so four fingers hovering a few millimetres off a 1 kg ball can hold it up.

**Detection cutoff.** The simulator (qsim [5]) only includes finger–object pairs closer than its `contact_detection_tolerance`, 25 mm by default. Beyond that, the barrier and its gradient are exactly zero. This one hyperparameter turned out to set the discovery radius.

### High level: CI-MPC with box-DDP (10 Hz)

Every 0.1 s the planner optimizes the next $N = 10$ steps (1 s) of finger motion with control-limited box-DDP [3] on the smoothed dynamics $x_{k+1} = f_\kappa(x_k, u_k)$, where $q_o$ is the object and $q_a$ the hand:

$$
\min_{U}\ \sum_k \underbrace{\lVert q_{o,k}-q_{o,k}^{\mathrm{ref}}\rVert^2_{W_o}}_{C_o:\ \text{track object}} +
\underbrace{\lVert q_{a,k}-q_a^{\mathrm{nom}}\rVert^2_{W_r}}_{C_r:\ \text{homing}} +
\underbrace{\lVert u_k\rVert^2_{R}}_{C_u:\ \text{effort}}
\quad \text{s.t.}\ \ \lvert u_k\rvert \le u_{\max},\ \ q_a + u_k \in [q^{\mathrm{lo}}, q^{\mathrm{hi}}].
$$

The backward pass on the linearized $f_\kappa$ gives a feedforward $k_k$ and feedback gain $K_k$ for the rollout

$$
u_k = \bar u_k + k_k + K_k\,(x_k - \bar x_k).
$$

Box-DDP gets $k_k$ from a small box-constrained QP at each stage, instead of $k = -Q_{uu}^{-1}Q_u$, and zeroes the feedback on clamped controls. We added the joint-limit term to the box (Jiang et al. have no joint limits). MPC applies $u_0$, shifts the plan as the next warm start, and re-solves. Defaults: $\kappa = 100$, $u_{\max} = 0.05$ rad, zero initial controls.

### Low level: turning plans into torques (100 Hz)

The quasi-dynamic model treats each joint as a spring of stiffness $K_p$ pulled toward its command. At the end of a step the hand is in static balance, so

$$
K_p\,(q_a + u - q_a^{+}) = \sum_i J_i^\top F_i
\quad\Longrightarrow\quad
q_a^{+} = \underbrace{q_a + u}_{\text{command}} - K_p^{-1}\sum_i J_i^\top F_i .
$$

The planned joint state $\bar\xi = q_a^+$ is where the finger ends up *after* the object pushes back, not where it was commanded. A plain PD on $\bar\xi$ has zero error once the fingertip gets there, so it applies no contact force. Every controller that works has to put the missing $J^\top \bar F$ back in some form. We compared five:

| Controller | Torque command | Uses measured force? | Source |
|---|---|---|---|
| PD | joint PD on the planned joints $\bar\xi$, no force term | no | [1] "w/o ctrl" |
| FF+torque | PD on $\bar\xi$ plus $J^\top \bar F$ as a torque | no | [1] |
| FF+pos | PD to $\bar\xi + K_r^{-1}J^\top \bar F$ (force as a joint offset) | no | [1] |
| Contact ctrl. | LQ tracking of $\bar\xi$ and $\bar F$ picks $\xi_d$, then the torque law below | yes | [1] |
| OSC | fingertip impedance plus $J^\top \bar F$, posture in the null space | no | ours |

The paper's **contact controller** models each contact as a spring, $\dot F_e = K_c J \dot\xi$. With the quasi-static finger balance $K_r(\xi_d - \xi) = J^\top F_e$, the state $\tilde x = [\xi;\ \xi_d;\ F_e]$ becomes linear in the input $\tilde u = \dot\xi_d$:

$$
\dot F_e = \underbrace{\left(I + K_c J K_r^{-1} J^\top\right)^{-1} K_c J}_{S_F}\ \dot\xi_d,
\qquad
\dot{\tilde x} = A\tilde x + \begin{bmatrix} I \\ I \\ S_F \end{bmatrix}\tilde u .
$$

Every 10 ms it solves the LQ tracking problem over a 0.1 s horizon (a single least-squares solve, about 2.5 ms),

$$
\min_{\tilde u_0,\dots,\tilde u_{H-1}} \sum_{j=1}^{H} \lVert\xi_j - \bar\xi_j\rVert^2_{W_\xi} + \lVert F_{e,j} - \bar F\rVert^2_{W_F} + \lVert\tilde u_{j-1} - \dot{\bar\xi}\rVert^2_{W_u},
$$

and applies

$$
\tau = \tau_g + K_r(\xi_d - \xi) + D_r(\dot\xi_d - \dot\xi) + J^\top \bar F_e .
$$

If the measured force is below the plan, the $W_F$ term drives $\xi_d$ further into the object, which is the integral-like action that FF+pos lacks. Our **operational-space controller** gives each finger a critically damped spring to its planned contact point, with $\Lambda_i = (J_i M_i^{-1} J_i^\top)^{-1}$ the fingertip's task-space inertia:

$$
\tau_i = J_i^\top\left[\Lambda_i\left(\omega^2 e_i + 2\omega\,\dot e_i\right) + \bar F_i\right] + N_i^\top \tau_{0,i}.
$$

### Implementation

Everything is in Python on Drake 1.58 [4] and qsim [5], which we patched to build on Drake 1.58. qsim's C++ core evaluates the smoothed CQDC step and its derivatives $f$, $f_x$, $f_u$. The box-DDP, the costs, the five low-level controllers, the Drake plant and the experiment harness are our own. The gradients are checked against central finite differences, every experiment uses fixed seeds, and closed-loop runs are repeated to confirm identical results. The physics plant runs at 1 kHz with compliant point contact (Hunt–Crossley, $3\times10^4$ N/m) and shares the planner's geometry. It is a simulator, not hardware.

## Results

### Rotating a sphere on a hinge, and a free sphere

<div class="cm-grid">
<figure>
<video controls muted loop playsinline preload="metadata"><source src="videos/allegro_sphere_rotz_physics.mp4" type="video/mp4"></video>
<div class="cm-cap"><b>Hinge, Drake physics, contact controller.</b> Allegro rotates the sphere 360° (99% of the commanded rotation) with 14 real finger releases across all four fingers.</div>
</figure>
<figure>
<video controls muted loop playsinline preload="metadata"><source src="videos/allegro_sphere_free_physics.mp4" type="video/mp4"></video>
<div class="cm-cap"><b>Free 1 kg sphere, Drake physics, contact controller.</b> Rotation 132° at 0.29 rad/s (99% of commanded), at most 3 mm of drift, and 0 real releases: the ball turns by rolling and sliding under the fingertips.</div>
</figure>
</div>

Each video shows an oblique and a top view, with timelines of the object's yaw, the fingertip gaps and the measured contact forces. These two runs sum up the project: on the hinge the planner finds a real gait, and on the free sphere it holds the ball but never lets go of it.

### The planner on other objects

The same planner, with no changes besides the object model, also turns a spoked valve, a rod standing upright or lying across the palm, and a sphere resting on a pedestal. These runs execute each plan in the planner's own smoothed model, not in Drake physics. Turning them in physics is harder: on the hinge, Drake reaches 58% of the commanded rotation for the DG-3F-M's valve and 92% for its vertical rod, and the free valve drops within 0.1 s.

<div class="cm-grid">
<figure>
<video controls muted loop playsinline preload="metadata"><source src="videos/planner_dg3fm_valve_rotz.mp4" type="video/mp4"></video>
<div class="cm-cap"><b>Valve on a hinge, DG-3F-M.</b> 362° (100%), mean solve 3.6 s per step.</div>
</figure>
<figure>
<video controls muted loop playsinline preload="metadata"><source src="videos/planner_allegro_sphere_supported.mp4" type="video/mp4"></video>
<div class="cm-cap"><b>Sphere resting on a pedestal, Allegro.</b> 166° (100%), mean solve 0.7 s.</div>
</figure>
<figure>
<video controls muted loop playsinline preload="metadata"><source src="videos/planner_dg3fm_rod_rotz_vertical.mp4" type="video/mp4"></video>
<div class="cm-cap"><b>Vertical rod on a hinge, DG-3F-M.</b> 362° (100%), mean solve 4.4 s.</div>
</figure>
<figure>
<video controls muted loop playsinline preload="metadata"><source src="videos/planner_allegro_rod_rotz_horizontal.mp4" type="video/mp4"></video>
<div class="cm-cap"><b>Horizontal rod on a hinge, Allegro.</b> 362° (100%), mean solve 3.4 s.</div>
</figure>
<figure>
<video controls muted loop playsinline preload="metadata"><source src="videos/planner_allegro_rod_free_vertical.mp4" type="video/mp4"></video>
<div class="cm-cap"><b>Free vertical rod, Allegro.</b> Held by the fingers alone: 133° (100%) with 1 mm of drift, mean solve 7.7 s.</div>
</figure>
<figure>
<video controls muted loop playsinline preload="metadata"><source src="videos/planner_allegro_valve_free.mp4" type="video/mp4"></video>
<div class="cm-cap"><b>Free valve, Allegro.</b> 179° (98%) with 14 mm of drift, mean solve 4.3 s.</div>
</figure>
</div>

### 1. Discovery reaches exactly as far as the 25 mm cutoff

We opened the fingers 1–40 mm from the object at $\kappa = 30$ to 1000, with the open pose as the homing reference so the cost couldn't pull the fingers in.

![Planner gradient vs finger-object gap, and closed-loop success vs initial gap](images/discovery.png)
<p class="cm-figcap">(a) Planner gradient vs finger–object gap: no gradient past the cutoff for any κ. (b) Closed-loop success vs initial gap. A 100 mm cutoff extends discovery, at 6.1 s per step instead of 0.27 s.</p>

- Success is **100% from 1 to 20 mm and 0% from 25 mm on, for every $\kappa$** from 30 to 1000. The detection tolerance sets the radius: 50 and 100 mm tolerances succeed out to 40 mm.
- We predicted $\partial\theta/\partial u \propto 1/(\kappa\phi^2)$, and that was wrong. For $\kappa \le 100$ the sensitivity stays near 1 rad/rad out to 10–20 mm, then drops to exactly zero at the cutoff.
- With homing to the grasp instead (the paper's setup), discovery succeeds at every distance. The cost does the discovering, not the contact model.
- The radius costs compute linearly: solve time grows about 0.02 ms per contact pair per step, so a 100 mm tolerance is 22× slower than the default.

<div class="cm-grid">
<figure>
<video controls muted loop playsinline preload="metadata"><source src="videos/dg3fm_gap15mm.mp4" type="video/mp4"></video>
<div class="cm-cap"><b>Fingers start 15 mm away.</b> DG-3F-M, planning model: they find the sphere and rotate it 100%.</div>
</figure>
<figure>
<video controls muted loop playsinline preload="metadata"><source src="videos/dg3fm_gap30mm.mp4" type="video/mp4"></video>
<div class="cm-cap"><b>Fingers start 30 mm away</b>, past the cutoff: no gradient, no contact, 0% rotation.</div>
</figure>
</div>

### 2. Finger gaiting is planned, and the homing cost drives it

On the hinge, the baseline rotates 362° in 8 s with 0.02° mean error. The gait is genuinely planned: a single 8 s plan already contains 3–4 lift-offs per finger, and every release and re-contact in MPC was predicted by an earlier plan. But it comes from the cost. During a return stroke, a finger lifted 7–14 mm still drags the object backwards through the smoothed model, and lifting off is how the optimizer limits that drag while the homing cost pulls the finger back toward its nominal pose. With $W_r = 0$ there are no re-grasps at all, and more homing gives more of them.

There is a catch. In the planning model these lift-offs are not real releases: the lifted finger still pushes with at least 4.4 N across the gap, and no homing weight up to 300× the default changes that. Real releases do appear when the same plans run without smoothing (the exact plant), and in Drake on the hinge (the videos above), where the cost has no use for a finger that isn't pushing.

![Re-grasps per finger vs the homing weight](images/homing.png)
<p class="cm-figcap">Lift-offs per finger (gap above 3 mm, force not checked) in a 362° rotation vs the homing weight W<sub>r</sub> (DG-3F-M, planning model).</p>

<div class="cm-grid">
<figure>
<video controls muted loop playsinline preload="metadata"><source src="videos/dg3fm_baseline.mp4" type="video/mp4"></video>
<div class="cm-cap"><b>Baseline</b> (κ = 100, N = 10): 362° (100%) with 0.02° mean tracking error.</div>
</figure>
<figure>
<video controls muted loop playsinline preload="metadata"><source src="videos/dg3fm_no_homing.mp4" type="video/mp4"></video>
<div class="cm-cap"><b>No homing cost</b> (W<sub>r</sub> = 0): no re-grasps, and rotation stalls at 81% when the fingers reach their joint limits.</div>
</figure>
</div>

### 3. In physics, planned forces transfer and planned motions don't

| Plant | Controller | Rotation |
|---|---|---|
| Planning model | none (plan executed directly) | 362° (100%) |
| Exact CQDC ($\kappa \to \infty$) | none (plan executed directly) | 363° (100%) |
| Drake physics | PD on planned joints | 0° |
| Drake physics | contact controller, closed loop | 363° (100%) |
| Drake physics | contact controller, open-loop replay | 356° (98%) |

Tracking the planned joints alone fails completely: the fingertips hover where the smoothed model let them push from a distance, and never touch. Fed forward, the planned forces give 92.5% agreement on contact mode between plan and physics (median 83 N planned vs 93 N measured). The plan is a good *force* plan even though smoothing biases its kinematics.

<div class="cm-grid">
<figure>
<video controls muted loop playsinline preload="metadata"><source src="videos/dg3fm_physics_pd.mp4" type="video/mp4"></video>
<div class="cm-cap"><b>PD on the planned joints.</b> The fingers hover and never touch: 0% rotation.</div>
</figure>
<figure>
<video controls muted loop playsinline preload="metadata"><source src="videos/dg3fm_physics_contact.mp4" type="video/mp4"></video>
<div class="cm-cap"><b>Paper's contact controller.</b> Feeding the planned forces forward closes the gap: real contact, real gait, 100% rotation.</div>
</figure>
</div>

The low-level controller matters as much as the planner, depending on the hand. On the DG-3F-M, 49 of 51 gain settings work. On the Allegro, with its longer and more compliant fingers, only 10 of 51 do, and FF+pos never gets past 44%.

![Rotation achieved in Drake physics by controller and hand](images/controllers.png)
<p class="cm-figcap">Rotation achieved in Drake physics on the hinge. PD on the planned joints fails; the Allegro needs its own gains.</p>

Under nominal conditions the contact controller has no edge over OSC. Its advantage shows up under model mismatch: with friction $\mu = 0.2$ in the plant while the planner assumes 1.0, it still reaches 96% where FF+pos reaches 59%, and it tolerates planner delay much better. It is more fragile to geometry and contact-stiffness errors, though, because its force tracking pushes the fingertips into the object until the planner's model sees a penetrating state and can't solve.

![Robustness to planner delay and friction error](images/robustness.png)
<p class="cm-figcap">DG-3F-M in Drake physics on the hinge: force feedback tolerates planner delay and friction error.</p>

<div class="cm-grid">
<figure>
<video controls muted loop playsinline preload="metadata"><source src="videos/dg3fm_mu0.2_contact.mp4" type="video/mp4"></video>
<div class="cm-cap"><b>μ = 0.2, contact controller:</b> 96% rotation.</div>
</figure>
<figure>
<video controls muted loop playsinline preload="metadata"><source src="videos/dg3fm_mu0.2_ff_pos.mp4" type="video/mp4"></video>
<div class="cm-cap"><b>μ = 0.2, FF+pos:</b> 59% rotation.</div>
</figure>
</div>

### 4. Why finger gaiting doesn't survive physics on a free sphere

The free sphere first looked like it gaited in the planning model. With a stricter definition of a release (gap above 3 mm **and** planned force below 0.5 N, for at least 0.1 s), it doesn't: every finger's planned force stays above 4.8 N at all times, and during the planned 3–7 mm lift-offs the fingers still push with a median 6–20 N. That is the smoothed force across a gap:

| Gap | $\kappa = 50$ | $\kappa = 100$ | $\kappa = 500$ | $\kappa = 1000$ | $\kappa = 5000$ |
|---|---|---|---|---|---|
| 1 mm | 19.9 N | 12.8 N | 4.3 N | 2.6 N | 0.74 N |
| 10 mm | 6.1 N | 3.1 N | 0.61 N | 0.30 N | 0.06 N |
| 20 mm | 2.1 N | 1.0 N | 0.20 N | 0.10 N | 0.02 N |

A real fingertip only pushes while it is pressed in (about 0.33 mm per 10 N in our plant). So every controller that delivers the planned force keeps the finger on the ball, and the planned lift-offs turn into slides along it.

![The plan pushes across 3-7 mm gaps, so the real fingers never leave the ball](images/why_no_gait.png)
<p class="cm-figcap">(a) Planned force per finger-step vs gap, with the smoothed-contact force for a finger at rest (κ = 100 solid, κ = 3000 dashed). (b) One Drake run: the plan opens gaps while still pushing, and the measured gap never opens. (c) Planned vs measured gaps, all fingers, the four controllers that hold the ball.</p>

<div class="cm-grid">
<figure>
<video controls muted loop playsinline preload="metadata"><source src="videos/dg3fm_free_tol100mm_timing.mp4" type="video/mp4"></video>
<div class="cm-cap"><b>Force at a distance, taken to the limit.</b> Planning model with a 100 mm tolerance, fingers 30 mm away: the free sphere is held and rotated with 100% of the torque coming from fingers more than 3 mm off it.</div>
</figure>
<figure>
<video controls muted loop playsinline preload="metadata"><source src="videos/allegro_free_physics_osc_kappa3000_gait.mp4" type="video/mp4"></video>
<div class="cm-cap"><b>Less smoothing, κ = 3000, OSC in Drake.</b> The plan now really releases fingers (3 releases), but the ball drops at 6.2 s: the remaining fingers have to catch a ball that is already moving.</div>
</figure>
</div>

Less smoothing ($\kappa \ge 3000$) does produce real releases, but the quasi-dynamic plan has no inertia. It assumes the other fingers pick up the load within one 0.1 s step, while in Drake an unsupported ball falls 49 mm in that time. Every run that gaits repeatedly drops the ball, usually 0.1–0.2 s after a release starts. The same gravity limit sets the discovery radius on a free object: in physics the Allegro only catches the ball from 2–3 mm, not 25 mm.

### 5. Less smoothing shrinks the physical basin

Over 3,750 trials on the free sphere, we measured which initial offsets, tilts, openings and velocities converge to a fixed pose, at $\kappa$ from 50 to 5000 in all three plants.

![Basin of convergence success fraction vs planner kappa, in three plants](images/basin_fractions.png)
<p class="cm-figcap">Success fraction vs planner κ (Wilson 95% CI). Red: Drake physics. Blue: exact CQDC. Grey: smoothed planning model.</p>

Less smoothing never enlarges the physical basin. For tilt it falls from 32% to 4%, and for initial velocity from 100% to 32%. Neither quasi-dynamic plant predicts this: both succeed on 83–100% of starts at every $\kappa$.

### 6. Experiment 14B: closed-loop rotation in Drake vs κ

Experiment 14 asks how $\kappa$ changes the optimization itself. Part B runs the full free-rotation task closed loop in Drake: the Allegro rotates the free 1 kg sphere at 0.29 rad/s for 8 s, starting with the tips 1 mm off the ball. Only the planner's $\kappa$ changes. The horizon, cost weights, solver tolerances and the contact controller's gains (tuned at $\kappa = 100$) stay fixed, and each MPC step warm-starts from the shifted previous plan with a 20-iteration budget. Each $\kappa$ ran 3 times. The trajectories were identical across repeats, so the repeats only measure timing.

| $\kappa$ | Outcome | Mean yaw error in the hand | Warm solve, median [p10–p90] | Solves at the 20-iteration limit | ms / iteration |
|---|---|---|---|---|---|
| 50 | held 8 s, 99% | 1.66° | 449 ms [287–693] | 33% | 28 |
| 100 | held 8 s, 99% | 1.06° | 539 ms [355–885] | 48% | 28 |
| 500 | held 8 s, 100% | 0.54° | 623 ms [474–745] | 56% | 32 |
| 1000 | held 8 s, 99% | 0.57° | 679 ms [461–1048] | 68% | 36 |
| 2000 | **fell at 5.0 s** | 0.97° | 755 ms [615–997] | 80% | 38 |
| 5000 | **fell at 1.9 s** (spun +23° first) | 2.80° | 909 ms [695–1290] | 95% | 46 |

![Experiment 14B: solve time, iterations, termination, yaw and ball height vs kappa in closed loop](images/kappa_closed.png)
<p class="cm-figcap">(a) Solve time of every warm-started solve while the ball is in the hand, over 3 repeats (×: first, cold solve). (b) Iterations per solve. (c) Why each solve stopped. (d) Yaw error and (e) ball height, repeat 0. (f) Warm-started solves from the same three mid-rotation states.</p>

- **Less smoothing makes every solve slower and less finished.** Each iteration gets more expensive (28 → 46 ms), and the share of solves cut off at the iteration budget rises from 33% to 95%. At $\kappa = 5000$ no warm-started solve converges, and the planner fails outright once per repeat.
- **Physically, $\kappa \le 1000$ holds and tracks, best at 500–1000** (0.5–0.6° mean yaw error). $\kappa \ge 2000$ loses the ball with the gains tuned at $\kappa = 100$, matching the basin study above.
- **A lower planner cost doesn't mean better manipulation.** In part A (the same first solve for every $\kappa$), every plan reaches about 0.03 in its own model. Re-scored in exact contact, the ranking reverses: the $\kappa = 5000$ plan scores best (0.077) and the $\kappa = 50$ plan worst (4.06). Yet in Drake, $\kappa = 5000$ drops the ball and $\kappa = 50$ holds it. The objective measures agreement with a model, not physical success.
- **The planning model can't tell them apart.** Run with the planning model as the plant, every $\kappa$ rotates at least 99.6% with at most 2.5 mm of drift.

<div class="cm-grid">
<figure>
<video controls muted loop playsinline preload="metadata"><source src="videos/allegro_kappa500.mp4" type="video/mp4"></video>
<div class="cm-cap"><b>κ = 500:</b> held for 8 s with the smallest tracking error (0.54°).</div>
</figure>
<figure>
<video controls muted loop playsinline preload="metadata"><source src="videos/allegro_kappa5000.mp4" type="video/mp4"></video>
<div class="cm-cap"><b>κ = 5000:</b> the ball spins +23° at 1.8 s and falls at 1.9 s. 95% of solves hit the iteration limit.</div>
</figure>
</div>

No $\kappa$ runs in real time: the median solve is 4.5–9× the 100 ms control step. Contact-model evaluations take about 94% of the solve time (measured on the hinge, where our Python DDP needs 275 ms per step). The paper reports about 20 Hz with Crocoddyl in C++.

## Lessons and next steps

- **Discovery is local, but tunably so.** DDP gets no gradient beyond the detection tolerance, and $\kappa$ doesn't change that radius. Inside it the smoothed model couples a finger to the object almost fully. "Local, but widenable at linear compute cost" describes the method better than "local adjustment only".
- **Gaiting is planned, and shaped by the cost.** Long single plans contain it and every transition is anticipated. Without the homing cost there are no re-grasps.
- **Execute the plan's forces, not its joint angles.** What transfers to physics is the planned force profile plus a low-level loop that tracks it.
- **On a free object, smoothing removes the reason to let go.** The open problem isn't discovering a gait. It's holding an unconstrained object while a finger is off it.

Next, we would try a learned gait prior (for example a CPG) that proposes contacts beyond 25 mm for CI-MPC to refine locally, plan with gravity and inertia so a handoff keeps the ball held, and penalize force at a distance so the plan only pushes in real contact.

## References

1. Y. Jiang, M. Yu, X. Zhu, M. Tomizuka, X. Li. Contact-implicit model predictive control for dexterous in-hand manipulation: a long-horizon and robust approach. *IROS*, 2024. [doi:10.1109/IROS58592.2024.10801751](https://doi.org/10.1109/IROS58592.2024.10801751)
2. T. Pang, H. J. T. Suh, L. Yang, R. Tedrake. Global planning for contact-rich manipulation via local smoothing of quasi-dynamic contact models. *IEEE T-RO*, 39(6):4691–4711, 2023. [doi:10.1109/TRO.2023.3300230](https://doi.org/10.1109/TRO.2023.3300230)
3. Y. Tassa, N. Mansard, E. Todorov. Control-limited differential dynamic programming. *ICRA*, 2014, pp. 1168–1175. [doi:10.1109/ICRA.2014.6907001](https://doi.org/10.1109/ICRA.2014.6907001)
4. R. Tedrake and the Drake team. Drake: model-based design and verification for robotics. [drake.mit.edu](https://drake.mit.edu), 2019.
5. T. Pang. quasistatic_simulator (qsim), commit c917755. [github.com/pangtao22/quasistatic_simulator](https://github.com/pangtao22/quasistatic_simulator), 2023.
