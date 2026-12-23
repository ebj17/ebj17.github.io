---
layout: post
order: 1.1                     # sits right after the thesis on the home page

# ── TITLE & DESCRIPTION ──────────────────────────────────────────────────────
title: Safe Reinforcement Learning for Underwater Navigation   # h1 shown at the top of the page
description: Summer research internship at Shanghai Jiao Tong University, in Prof. Jianping He's IWIN-FINS lab. Developed a two-tier control system for an underwater vehicle driven by eight thrusters. A Soft Actor-Critic (SAC) controller handles the thrusters, and a navigation policy with higher-order Control Barrier Function (HOCBF) safety constraints steers the vehicle around obstacles. The full stack was developed and validated in a Unity-based underwater simulator, using perception-based sensing as the path toward real-world deployment.
# ↑ paragraph shown under "Project Overview"

# ── SKILLS ───────────────────────────────────────────────────────────────────
skills:                        # pill tags shown under "Skills Used" — add or remove lines
  - Reinforcement Learning
  - Safe RL
  - Control Barrier Functions
  - Soft Actor-Critic (SAC)
  - PPO
  - Reward Design
  - Python
  - PyTorch
  - Unity
  - ML-Agents
  - ONNX
  - Underwater Robotics

# ── IMAGES ───────────────────────────────────────────────────────────────────
main-image: /preview.jpg       # banner image at the top of the page (crop ratio 3:1)
images_in_column: 3            # how many gallery images appear in the right column (0 = no image column, boxes side by side)
image_captions:                # caption per gallery image in order
  - "The lab's underwater vehicle next to the test tank."
  - "Obstacle scene in the Unity-based simulator."
  - "Presenting the low-level SAC controller at the lab."

# ── SPEC BOXES ───────────────────────────────────────────────────────────────
objectives:                    # yellow box — what you set out to do
  - Make learned underwater navigation safer and more reliable in complex marine environments.
  - Train a low-level controller that turns a target point into commands for eight thrusters.
  - Build obstacle and boundary avoidance into the navigation policy with higher-order Control Barrier Functions.
  - Rely on onboard perception rather than a known map, as a step toward the real vehicle.

outcomes:                      # green box — key results and achievements
  - "Trained a SAC controller that reaches and holds a target point using eight continuous thruster commands."
  - "Trained a camera-based navigation policy with an HOCBF safety term in its reward, and ran both tiers together in the Unity simulator."
  - "Compared three safety levels in a 2D simulation study over 100 episodes. An HOCBF safety filter reached 100% success with no collisions, against 86% success and 14% collisions with a soft penalty, and 53% and 43% with no safety term."
  - "Showed that the filter fails when it ignores a 1 m/s water current, and that estimating the current online with a small safety margin brings collisions back to zero."

technical:                     # red box — technologies, methods, and implementation details
  - "Low level: SAC in PyTorch, with a 16-dimensional body-frame observation and 8 thruster commands."
  - "High level: PPO with Unity ML-Agents. The input is an 84x84 camera image, the relative goal position and the body velocity. The output is a 3D waypoint for the low-level controller."
  - "Curriculum: the number of obstacles increases as the policy improves."
  - "Safety filter: thrust sets acceleration while clearance depends on position, so the barrier has relative degree two. A small quadratic program finds the action closest to the policy's that satisfies the constraints."
  - "Deployment: both policies are exported to ONNX and run inside Unity."

limitations:                   # blue box — known constraints and future directions
  - All results are from simulation. The policies have not been tested on the real vehicle.
  - The Unity navigator learns safety through its reward, while the hard safety filter was evaluated in the 2D study. Running the filter on the Unity navigator is the natural next step.
  - With a 1 m/s current the vehicle stays safe, but reaches the goal in only about 40% of episodes, since the policy was trained without current.
  - "Next steps: retrain with the filter and water currents in the loop, and connect the stack to the vehicle through ROS2."

# ── GALLERY ──────────────────────────────────────────────────────────────────
# Drop any image named gallery-1.jpg, gallery-2.jpg, gallery-3.jpg etc. into
# this project folder — they appear automatically in order, no edits needed here.
---

## Safety Study

The same navigation task was trained with no safety term, with a soft penalty for getting close to obstacles, and with the HOCBF filter. The filter changes the action of the policy as little as possible while keeping the vehicle clear of every obstacle.

<div class="figure-row">
<figure style="--r: 1.70"><img src="/_projects/safe-rl-underwater-navigation/safety-levels.png" alt="Success and collision rate for the three safety levels"><figcaption>Success and collision rate for the three safety levels, over 100 episodes each.</figcaption></figure>
<figure style="--r: 1.83"><img src="/_projects/safe-rl-underwater-navigation/water-current.png" alt="Collision rate in a water current"><figcaption>Collision rate in a 1 m/s water current, depending on what the filter knows about it.</figcaption></figure>
</div>

## Summer in Shanghai

Beyond the technical work, I learned a lot from my lab mates about research methodology, collaboration, and working in a different culture. I also got to explore Shanghai and the surrounding regions.

<div class="figure-row">
<figure style="--r: 0.75"><img src="/_projects/safe-rl-underwater-navigation/test-tank.jpg" alt="Underwater vehicle in the test tank"><figcaption>The vehicle in the test tank.</figcaption></figure>
<figure style="--r: 1.33"><img src="/_projects/safe-rl-underwater-navigation/lab.jpg" alt="At the IWIN-FINS lab"><figcaption>At the IWIN-FINS lab.</figcaption></figure>
</div>
<div class="figure-row">
<figure style="--r: 1.77"><img src="/_projects/safe-rl-underwater-navigation/campus.jpg" alt="Lake with stone sculptures"><figcaption>By the lake.</figcaption></figure>
<figure style="--r: 1.69"><img src="/_projects/safe-rl-underwater-navigation/shanghai.jpg" alt="Shanghai skyline at night"><figcaption>The Shanghai skyline at night.</figcaption></figure>
</div>

Thanks to Pengjie Fang for his guidance throughout the project, to the TAs who supported us, and to my colleague [Neil Martin](https://www.linkedin.com/in/neilburtmartin/) for the collaboration.
