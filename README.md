<h1 align="center">NeuroBathyNet</h1>

<p align="center"><b>Uncertainty-Guided Correlation Learning for Loop Closure in Bathymetric SLAM</b></p>

<p align="center">
  <img src="https://img.shields.io/badge/paper-submitted%20to%20Autonomous%20Robots-1F5AA6" alt="paper">
  <img src="https://img.shields.io/badge/code-released%20upon%20acceptance-lightgrey" alt="code">
  <a href=" https://ituroblab.github.io/NeuroBathyNet-website/"><img src="https://img.shields.io/badge/project-page-2E7D32" alt="project page"></a>
</p>

<p align="center">
  <img src="docs/loop_closure.gif" width="900" alt="Loop closure on real North River data: two passes build submaps A and B, B is placed at the drifted initial guess and registered by NeuroBathyNet">
  <br><sub><b>Real survey data</b> (North River, WASSP multibeam, a sonar not seen in training). Two passes 6.9 min apart
  build submaps A and B; dead reckoning places B 5.0 m from its true pose; NeuroBathyNet brings it to 0.89 m with a
  1σ of 0.84 m (relief ×4, vehicle ×3).</sub>
</p>

> **Code will be released upon acceptance.** This repository currently holds the project description only; the
> folders below will be filled with the final code and models after the review.

NeuroBathyNet registers two multibeam (MBES) submaps for a loop closure in bathymetric SLAM. Instead of refining a
single initial guess, it scores every candidate pose in a window around the navigation estimate with learned dense
descriptors, combines the scores with the navigation prior into a pose and its covariance, and gives the pose graph
a closure covariance that does not count the drift prior twice.

**Project page:** https://ituroblab.github.io/NeuroBathyNet-website/

## Highlights

- **Most pairs registered** within 1 m on real revisits of three surveys, at every site and initial error, ahead of
  GICP, FPFH + RANSAC, BUFFER-X, Predator, FCGF, DGR and BathyNN; from initial errors of up to 12 m it still
  registers **32–60 %** of the pairs, against 26–42 % for the best baseline.
- **Close-to-calibrated uncertainty**: the 95 % region contains the true pose for 84–99 % of the pairs; for
  unrelated submaps the posterior widens to the prior.
- **Transfers without retraining** to an unseen sonar and to the DotsonEast under-ice benchmark.
- **About 60 % lower trajectory error** than dead reckoning in pose-graph SLAM, and **real time** in a complete
  ROS 2 / iSAM2 system with a C++ implementation.

## Results

Real revisit pairs of three public surveys (Krasnosky et al., 2022); 300 pairs per site; every method gets the same
pairs, initial guesses and prior.

**Success within 1 m** (translation), initial error up to 2 / 6 / 12 m:

| Site | NeuroBathyNet | GICP + prior gate | BUFFER-X + GICP (fine-tuned) |
|---|---|---|---|
| Dutch Harbor | **63.7 / 44.3 / 32.0 %** | 43.0 / 33.0 / 30.3 % | 33.7 / 31.7 / 26.7 % |
| Wiggles Bank | **83.7 / 69.7 / 60.3 %** | 53.7 / 46.7 / 42.3 % | 51.0 / 47.0 / 41.3 % |
| North River | **73.7 / 56.0 / 48.7 %** | 47.3 / 34.0 / 25.0 % | 37.3 / 33.0 / 23.0 % |

**DotsonEast benchmark** (Ling et al., 2024), within 10 m and 5° at overlap ratio 0.2: **53.6 %** without training
on it and **76.1 %** trained on its training split, against 44.5 % for GICP.

## Planned contents

| Folder | Contents (after acceptance) |
|---|---|
| `models/` | trained models of the paper |
| `tools/` | data preparation, training and evaluation |
| `ros2/` | ROS 2 / C++ implementation for online SLAM |
| `release/` | test pairs and files to reproduce the paper's results |

## Citation

The paper is under review. If you refer to this work, please cite:

```bibtex
@unpublished{neurobathynet2026,
  title  = {NeuroBathyNet: Uncertainty-Guided Correlation Learning for Loop Closure in Bathymetric SLAM},
  note   = {Submitted to Autonomous Robots},
  year   = {2026}
}
```

## License

Copyright © 2026 ITU Robotics Laboratory, Istanbul Technical University. All rights reserved; see [LICENSE](LICENSE).
The code and models will be released under a license announced upon acceptance.
