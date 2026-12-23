---
layout: post
order: 4.5                     # sits between order 4 and order 5 on the home page

# ── TITLE & DESCRIPTION ──────────────────────────────────────────────────────
title: Physics-Informed Neural Networks for Dynamics and Fluid Flow   # h1 shown at the top of the page
description: Trained neural networks that learn from both data and the governing differential equation, as a group project in Deep Learning at DTU. The project covers a damped harmonic oscillator, trained with hand-derived gradients in NumPy, and potential flow around a cylinder in PyTorch. I implemented the Adam training loop from scratch and studied how the weight on the physics loss changes what the network learns.
# ↑ paragraph shown under "Project Overview"

# ── SKILLS ───────────────────────────────────────────────────────────────────
skills:                        # pill tags shown under "Skills Used" — add or remove lines
  - Python
  - Deep Learning
  - Physics-Informed Neural Networks
  - PyTorch
  - NumPy
  - Backpropagation
  - Adam Optimiser
  - Differential Equations

# ── IMAGES ───────────────────────────────────────────────────────────────────
main-image: /preview.png       # banner image at the top of the page (crop ratio 3:1)
images_in_column: 3            # optional: how many gallery images appear in the right column (rest flow below)
image_scales:                  # optional: width per gallery image in order (100% = fill container)
  - 100%                       # gallery-1: predictions for each physics weight
  - 100%                       # gallery-2: loss curves for each physics weight
  - 75%                        # gallery-3: predicted flow around the cylinder

# ── SPEC BOXES ───────────────────────────────────────────────────────────────
objectives:                    # yellow box — what you set out to do
  - Train a network on 10 data points from the first half of a damped oscillation, using the equation of motion as an extra loss term over the full time range.
  - Implement the training without automatic differentiation or a built-in optimiser.
  - Study how the physics loss weight affects the fit to the data and the prediction beyond it.
  - Solve a flow problem from the equation and boundary conditions alone, without any training data.

outcomes:                      # green box — key results and achievements
  - "Implemented Adam from scratch in NumPy, with moment estimates and bias correction, and trained all 385 network parameters with hand-derived gradients."
  - "Swept four physics loss weights over 50,000 steps each. Raising the weight from 1e-8 to 5e-6 cut the error beyond the data from 0.44 to 0.14 RMSE, with almost the same fit to the data (0.025 and 0.027)."
  - "Showed the failure case: at a weight of 5e-3 the network collapses to zero displacement, which satisfies the equation but ignores the data."
  - "Group result: the cylinder flow network reached a relative L2 error of 3.4% against the analytical solution."

technical:                     # red box — technologies, methods, and implementation details
  - "Oscillator: mass 1, damping 5, stiffness 500. One hidden layer with 128 tanh units."
  - "Loss: data error, equation residual at 200 points between 0 and 1 s, and initial position and velocity."
  - "Adam: learning rate 1e-3, beta values 0.9 and 0.999. Every run in the sweep starts from the same initial weights."
  - "Gradients: derived by hand for each parameter group and checked by a teammate against finite differences (maximum relative error 9e-9 for the input weights)."
  - "Cylinder flow: three hidden layers with 64 tanh units in PyTorch, trained with L-BFGS on the Laplace equation and boundary conditions."

limitations:                   # blue box — known constraints and future directions
  - "The oscillator network does not extrapolate well. Beyond the data, the predicted oscillation is too weak and out of phase, and its RMSE is no better than predicting zero."
  - The loss terms differ by several orders of magnitude, so the result is sensitive to the physics weight, which was tuned by hand.
  - Each setting was trained from a single random initialisation.
  - "Next steps: adaptive loss weighting, and scaling the inputs to the frequency of the system."

# ── GALLERY ──────────────────────────────────────────────────────────────────
# Drop any image named gallery-1.jpg, gallery-2.jpg, gallery-3.jpg etc. into
# this project folder — they appear automatically in order, no edits needed here.
---

## Physics Loss Weight

RMSE against the exact solution, inside the range covered by the data and beyond it.

| Physics weight | RMSE, 0 to 0.5 s | RMSE, 0.5 to 1 s |
| --- | --- | --- |
| 1e-8 | 0.025 | 0.441 |
| 5e-6 | 0.027 | 0.142 |
| 1e-4 | 0.066 | 0.132 |
| 5e-3 | 0.442 | 0.123 |

The largest weight has the lowest error beyond the data only because the network predicts zero everywhere and the oscillation is dying out.

## Potential Flow Around a Cylinder

The network predicts the velocity potential from the equation and boundary conditions, and the flow paths follow from its gradient. This part was implemented by a teammate.

<div style="display: flex; flex-wrap: wrap; gap: 2%; row-gap: 20px; margin: 1em 0;">
<figure style="width: 49%; margin: 0;"><img src="/_projects/physics-informed-neural-networks/flow-points.png" alt="Points where the equation and boundary conditions are enforced." style="width: 100%;"><figcaption style="font-size: 14px;">Points where the equation and boundary conditions are enforced.</figcaption></figure>
<figure style="width: 49%; margin: 0;"><img src="/_projects/physics-informed-neural-networks/flow-losses.png" alt="Loss terms during L-BFGS training." style="width: 100%;"><figcaption style="font-size: 14px;">Loss terms during L-BFGS training.</figcaption></figure>
<figure style="width: 43%; margin: 0;"><img src="/_projects/physics-informed-neural-networks/flow-potential.png" alt="Exact velocity potential." style="width: 100%;"><figcaption style="font-size: 14px;">Exact velocity potential.</figcaption></figure>
<figure style="width: 55%; margin: 0;"><img src="/_projects/physics-informed-neural-networks/flow-error.png" alt="Squared error of the predicted potential." style="width: 100%;"><figcaption style="font-size: 14px;">Squared error of the predicted potential.</figcaption></figure>
</div>

## Code

The code is available on [GitHub](https://github.com/kroezem/pinn-project).
