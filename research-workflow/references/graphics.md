# Computer graphics and computational photography

Pick checks that would change the conclusion. Protect original scenes, captures, calibration files, reference implementations and evaluation code.

## Rendering and geometry

- Define coordinate frames, handedness, units, measure, sampling density and Jacobians. Check physical invariants only under their stated assumptions. Test limiting cases (grazing incidence, thin geometry, discontinuities, occlusion, near-zero denominators).
- Build an independent oracle such as an analytic special case, a high-precision integral or a different estimator with uncertainty. A shared kernel can reproduce its own defect. Separate modeling, discretization, sampling and floating-point error. Sweep the relevant resolution, sample count or precision.
- Compare linear radiance and display output separately. Inspect localized residuals and temporal flicker. Do not hide clipping or dark-region errors with per-image normalization. Define absolute error near zero and a justified scale for relative error.

## Imaging and inverse problems

- Trace RAW vs processed RGB, black and white levels, exposure, gain, response, white balance, color transform, saturation, noise and registration. Match scale and cropping policies across methods. Keep paired scenes and bursts together when splitting. Check subject, camera and scene leakage.
- Specify the forward operator and assumptions. Test a synthetic case with known truth, then independent measurements when claiming real-world performance. A reconstruction that reprojects well may still be nonunique. Check domain shift and artifacts such as ghosting or hallucinated detail.
- Pin metric domain, dynamic range, valid mask, aggregation and alignment. Pair quantitative metrics with fixed-view crops and failure cases. A perceptual gain need not imply faithful reconstruction.

## GPU and algorithm claims

- Compare at matched quality or report a quality–cost curve. Separate mathematical gains from implementation changes with an ablation. Pin device, software, workload, precision, warm-up and synchronization. Distinguish kernel time, end-to-end latency, throughput, memory and preprocessing.
- Preserve raw timing samples and variation across runs and scenes. Avoid simultaneous jobs that perturb the measured device. Count preparation and tuning when relevant. A faster invalid result fails the constraint. Do not claim hardware speedups from static code or CPU mocks.
