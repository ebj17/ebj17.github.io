---
layout: post
order: 1.5                     # sits between order 1 and order 2 on the home page

# ── TITLE & DESCRIPTION ──────────────────────────────────────────────────────
title: 3D Tracking of a Mobile Robot with Stereo Vision and Kalman Filtering   # h1 shown at the top of the page
description: Tracked a Husky A200 mobile robot in 2D and 3D from a calibrated stereo camera pair, as a five-person final project in Perception for Autonomous Systems at DTU. The pipeline combines stereo rectification, background subtraction, block-matching disparity, and constant-velocity Kalman filters. I was responsible for the loop sequence, where the robot drives a full lap and its distance to the camera changes from about 5 m to 16 m.
# ↑ paragraph shown under "Project Overview"

# ── SKILLS ───────────────────────────────────────────────────────────────────
skills:                        # pill tags shown under "Skills Used" — add or remove lines
  - Python
  - OpenCV
  - NumPy
  - Stereo Vision
  - Kalman Filter
  - State Estimation
  - Object Tracking
  - Background Subtraction
  - 3D Reconstruction

# ── IMAGES ───────────────────────────────────────────────────────────────────
main-image: /preview.png       # banner image at the top of the page (crop ratio 3:1)
images_in_column: 4            # optional: how many gallery images appear in the right column (rest flow below)
images_below_per_row: 1        # optional: columns in the below grid (default 2)
image_scales:                  # optional: width per gallery image in order (100% = fill container)
  - 100%                       # gallery-1: detections and masks
  - 65%                        # gallery-2: top-down trajectory
  - 100%                       # gallery-3: uncertainty during the simulated occlusion
  - 100%                       # gallery-4: 3D map of the scene and trajectory
  - 100%                       # gallery-5: template matching comparison

# ── SPEC BOXES ───────────────────────────────────────────────────────────────
objectives:                    # yellow box — what you set out to do
  - Detect and track a mobile robot in 2D and 3D from rectified stereo image pairs, across four sequences with different motion and visibility.
  - Handle the loop sequence, where the robot rotates and its apparent size changes strongly with distance.
  - Keep a position estimate with a growing uncertainty when no measurement is available.

outcomes:                      # green box — key results and achievements
  - "Loop sequence: detected the robot and recovered a 3D position in 646 of 650 frames, at depths from 4.8 m to 16.3 m."
  - "Simulated occlusion: hid 30 consecutive frames from the filter. The prediction was 147 mm from the hidden stereo measurements on average, and 370 mm at the end of the gap."
  - "Compared the detector against template matching on five test frames. The template only matched in the frame it was cut from, and was 287 to 655 px off in the other four."
  - Built an empty-scene background for both cameras from a temporal median, since the robot is visible in almost every frame.

technical:                     # red box — technologies, methods, and implementation details
  - "Detection: per-pixel median background over 50 frames, thresholded difference, morphological opening and closing, and the largest connected component."
  - "3D position: StereoBM disparity (96 px range, 15 px block), median disparity inside the robot mask, and reprojection with the calibrated Q matrix (f = 628 px, baseline = 119 mm)."
  - "Tracking: separate constant-velocity Kalman filters in 2D (pixels) and 3D (millimetres)."
  - "Measurement noise: the depth standard deviation grows with the square of the distance, so measurements from the far side of the loop are trusted less."
  - "Scale-aware thresholds: the required number of valid disparity pixels follows the size of the detected robot instead of being fixed."

limitations:                   # blue box — known constraints and future directions
  - There is no ground truth trajectory, so the occlusion error is measured against stereo measurements and not the true robot position.
  - The constant-velocity model continues in a straight line while the robot turns, so the error grows quickly when measurements are missing in a bend.
  - At long range the disparity is only a few pixels, which makes the depth measurements visibly quantised.
  - The camera looks slightly downwards and the 3D map is not corrected for this, so heights drift with distance.
  - Background subtraction requires a static camera and assumes the robot is the largest moving object.
  - "Next steps: a turn-rate motion model and a learned detector that does not depend on a static background."

# ── GALLERY ──────────────────────────────────────────────────────────────────
# Drop any image named gallery-1.jpg, gallery-2.jpg, gallery-3.jpg etc. into
# this project folder — they appear automatically in order, no edits needed here.
---

## From Stereo Images to 3D

<div style="display: flex; flex-wrap: wrap; gap: 2%; row-gap: 20px; margin: 1em 0;">
<figure style="width: 100%; margin: 0;"><img src="/_projects/stereo-robot-tracking/rectified-pair.png" alt="Rectified stereo pair. Matching points lie on the same image row." style="width: 100%;"><figcaption style="font-size: 14px;">Rectified stereo pair. Matching points lie on the same image row.</figcaption></figure>
<figure style="width: 100%; margin: 0;"><img src="/_projects/stereo-robot-tracking/disparity.png" alt="Left image and StereoBM disparity. Closer surfaces have a larger disparity." style="width: 100%;"><figcaption style="font-size: 14px;">Left image and StereoBM disparity. Closer surfaces have a larger disparity.</figcaption></figure>
<figure style="width: 55%; margin: 0;"><img src="/_projects/stereo-robot-tracking/background-model.png" alt="Empty scene from the median of 50 frames." style="width: 100%;"><figcaption style="font-size: 14px;">Empty scene from the median of 50 frames.</figcaption></figure>
<figure style="width: 40%; margin: 0;"><img src="/_projects/stereo-robot-tracking/pointcloud-topdown.png" alt="Top-down view of the reconstructed scene." style="width: 100%;"><figcaption style="font-size: 14px;">Top-down view of the reconstructed scene.</figcaption></figure>
</div>

## Tracking the Loop

<div style="display: flex; flex-wrap: wrap; gap: 2%; row-gap: 20px; margin: 1em 0;">
<figure style="width: 62%; margin: 0;"><img src="/_projects/stereo-robot-tracking/tracking-over-time.png" alt="Sideways position and depth for every frame, measured and filtered." style="width: 100%;"><figcaption style="font-size: 14px;">Sideways position and depth for every frame, measured and filtered.</figcaption></figure>
<figure style="width: 34%; margin: 0;"><img src="/_projects/stereo-robot-tracking/occlusion-topdown.png" alt="Simulated occlusion. The prediction (blue) continues straight while the robot turns." style="width: 100%;"><figcaption style="font-size: 14px;">Simulated occlusion. The prediction (blue) continues straight while the robot turns.</figcaption></figure>
</div>

## Tracking Behind an Obstacle

In another sequence the robot drives behind a wall and is hidden for 51 frames. The filter predicts its position until it reappears. This sequence, its video and its figures were made by my teammate Hania.

<video src="/_projects/stereo-robot-tracking/sequence2-occlusion.mp4" controls playsinline preload="metadata" style="width: 100%; border-radius: 8px;"></video>

<div style="display: flex; flex-wrap: wrap; gap: 2%; row-gap: 20px; margin: 1em 0;">
<figure style="width: 58%; margin: 0;"><img src="/_projects/stereo-robot-tracking/sequence2-tracking.png" alt="Position through the occlusion (blue area), with the uncertainty growing until the robot reappears." style="width: 100%;"><figcaption style="font-size: 14px;">Position through the occlusion (blue area), with the uncertainty growing until the robot reappears.</figcaption></figure>
<figure style="width: 38%; margin: 0;"><img src="/_projects/stereo-robot-tracking/sequence2-map.png" alt="3D map of the obstacle and the trajectory." style="width: 100%;"><figcaption style="font-size: 14px;">3D map of the obstacle and the trajectory.</figcaption></figure>
</div>

## Team and Code

Calibration by Tim, sequence 1 by Jana, sequence 2 by Hania, sequence 3 by Caio, and sequence 4 (the loop) by me. The code is available on [GitHub](https://github.com/timadam03/perception-finalproject).
