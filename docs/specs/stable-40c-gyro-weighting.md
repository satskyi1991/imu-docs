# Stable 40C Gyro Fusion and Stress-Mode Rejection Spec

## 1. Purpose

Define a board-specific stable-heated gyro fusion method for the IN module.

The goal is to improve:

- low-frequency gyro bias wander over DR-relevant windows
- gyro Allan deviation bias instability
- fused gyro stability in the stable heated operating regime
- while preserving the main array improvement in short-term noise

This spec applies only around the target heater temperature after thermal lock and stationary startup bias calibration.

## 2. Problem

In the stable heated regime, low-frequency gyro drift is not always independent per sensor.

The observed failure mode can be modeled as:

`g_i(t) = g_true(t) + v_i * m(t) + n_i(t)`

Where:

- `g_i(t)` is calibrated gyro output from sensor `i`
- `g_true(t)` is the true board angular rate, common to all sensors
- `m(t)` is a slow board/package stress mode
- `v_i` is the sensor-specific coupling/loading to that mode
- `n_i(t)` is remaining independent or weakly correlated noise

In this case, equal averaging does not fully reject the mode, and simple per-sensor offender downweighting can be wrong because mixed-sign loadings can cancel each other.

Stable temperature does not guarantee stable mechanical stress. A heater can hold average sensor temperature nearly constant while thermal gradients, PCB/package strain, mounting stress, solder/package creep, or slow relaxation continue to move MEMS gyro bias.

## 3. Scope

### In scope

- gyro fusion only
- stable heated regime only
- per-board and per-assembly characterization
- fixed per-axis stress-mode loadings derived from stable-only logs
- low-frequency mode-rejecting fusion
- static per-axis sensor weighting as fallback
- validation against equal-weight fusion

### Out of scope

- heating/cooling transient compensation
- runtime temperature-dependent gyro compensation
- dynamic robust fusion for outliers/RTS/glitches
- accelerometer weighting
- online PCA or online mode learning in v1
- physical root-cause elimination in hardware

## 4. Non-goals

This spec does not attempt to solve:

- transient outliers
- RTS / glitches
- warmup transients
- online bias estimation
- generic sensor health scoring
- mechanical redesign of the sensor island or heater

Those may be handled elsewhere.

## 5. Key decision

### Gyro

Use a two-layer stable-40C fusion method:

1. Preserve equal-weight averaging for the full-band/high-frequency gyro path.
2. Apply a low-frequency correction from a stress-mode-rejecting weighted average when the stress mode is repeatable and validates.

Static per-axis sensor weighting remains allowed as a fallback when stress-mode rejection does not validate.

### Accelerometer

Do not apply stress-mode rejection or static stable-40C weighting to accelerometers in v1.

Reason: current stable-only characterization does not show sufficiently strong and repeatable accelerometer structure to justify the added complexity.

## 6. Operating assumptions

Stable-40C gyro fusion is valid only when all of the following are true:

- heater is locked near target operating temperature
- board is in stable thermal condition
- startup stationary bias calibration has completed
- gyro data is already calibrated by the existing bias / scale / misalignment pipeline
- all gyro axes are expressed in a common board frame before fusion
- the board mechanical assembly matches the characterization assembly

Outside this regime, default behavior is equal-weight gyro averaging.

Revert to equal weights if:

- heater is not locked
- startup bias calibration is incomplete
- runtime detects invalid/missing sensor data
- calibration data does not contain a valid mode-rejection table for the axis

## 7. Runtime fusion rule

For each gyro axis `a`, let:

- `g[i,a]` be the calibrated gyro sample for sensor `i`
- `N = 16`
- `u = [1/N, ..., 1/N]` be the equal-average weights

Compute the equal average:

`g_eq[a] = sum_i(u[i] * g[i,a])`

If stress-mode rejection is disabled for axis `a`:

`gyro_fused[a] = g_eq[a]`

If stress-mode rejection is enabled for axis `a`, compute:

`g_mr[a] = sum_i(w_mr[i,a] * g[i,a])`

Where `w_mr[:,a]` is normalized so:

`sum_i(w_mr[i,a]) = 1`

Then apply only the slow correction:

`delta[a] = g_mr[a] - g_eq[a]`

`delta_lp[a] = lowpass(delta[a], fc[a])`

`gyro_fused[a] = g_eq[a] + delta_lp[a]`

### Default low-pass behavior

Recommended candidate cutoff range:

`fc = 0.003 .. 0.01 Hz`

This targets minutes-scale drift and avoids modifying the fast gyro path.

Implementation notes:

- first-order IIR is acceptable in v1
- initialize `delta_lp` to the current `delta` when enabling the mode to avoid a step
- optionally ramp in correction after startup calibration over `30..120 s`
- do not apply the mode-rejecting weights full-band unless validation explicitly shows no short-term noise penalty

## 8. Stress-mode model

For a stable repeated spatial mode:

`g_i(t) = g_true(t) + v_i * m(t) + n_i(t)`

A fusion vector `w` preserves true angular rate if:

`sum_i(w_i) = 1`

It rejects the dominant stress mode if:

`sum_i(w_i * v_i) = 0`

Then:

`sum_i(w_i * g_i) = g_true + sum_i(w_i * n_i)`

This is the core difference from simple static offender weighting. A sensor with large drift may still be useful if its loading sign cancels another sensor.

## 9. Characterization dataset

Characterization must use stable-only static logs from the same board and same mechanical assembly.

### Minimum dataset

- 3 stable static logs
- same hardware
- same mechanical assembly and mounting torque/state
- same heater behavior
- same sensor ODR / LPF / decimation as runtime
- no intentional motion

### Recommended dataset

- 5 or more stable logs across separate runs / boots
- at least one holdout log not used to derive the mode table
- repeat with realistic mounting and enclosure conditions

## 10. Characterization preprocessing

For each stable log:

1. Trim the first `120 s`.
2. Emulate runtime startup bias calibration:
   - use the next `60 s`
   - subtract the per-sensor mean over this window from the remaining signal
3. Downsample or average to `1 Hz` for low-frequency characterization.
4. Build a low-frequency residual trajectory:
   - low-pass at `0.01 Hz` for PCA stress-mode extraction
   - use a `30 s` moving average for DR-wander metrics
5. Use the full trimmed signal for Allan deviation / BI metrics.

All characterization is performed axis by axis.

If `120 s` is not enough to reach stable heater lock for a dataset, increase the trim for that dataset. The characterization window must represent stable operation, not warmup.

## 11. PCA stress-mode extraction

For each gyro axis `a` and log `k`:

1. Build matrix `X[a,k]` with shape `16 sensors × T samples` from the low-frequency residuals.
2. Center each row by subtracting its mean.
3. Compute the `16 × 16` covariance matrix.
4. Eigendecompose the covariance matrix.
5. Store:
   - PC1 loading vector `v1[:,a,k]`
   - PC1 explained variance `EV1[a,k]`
   - optional PC2/PC3 loadings and explained variance for diagnostics

### Sign alignment

PCA sign is arbitrary. Align loadings before comparing logs:

- choose a reference loading vector `v_ref[:,a]`
- if `dot(v1[:,a,k], v_ref[:,a]) < 0`, multiply `v1[:,a,k]` by `-1`

The final calibration loading vector is:

`v_mode[:,a] = median_k(aligned_v1[:,a,k])`

Then normalize for storage/diagnostics:

`v_mode[:,a] = v_mode[:,a] / ||v_mode[:,a]||`

## 12. Mode eligibility

Stress-mode rejection is eligible per axis only if the mode is repeatable.

Default eligibility gates:

- median `EV1[a] >= 0.50`
- median pairwise sign-aligned loading similarity `dot(v1_k, v1_l) >= 0.80`
- holdout fused-output validation passes

Recommended axis interpretation:

- `EV1 >= 0.80`: strong single-mode candidate
- `0.50 <= EV1 < 0.80`: moderate candidate, validate carefully
- `EV1 < 0.50`: likely multi-mode/weak; default to equal or static weighting

Eligibility does not guarantee enablement. Final enablement is based on fused-output validation.

## 13. Mode-rejecting weight solve

For each eligible gyro axis, derive `w_mr[:,a]` such that:

`1^T w = 1`

`v_mode^T w = 0`

### Default solve

Minimize expected white-noise penalty:

`minimize w^T R w`

Subject to:

- `1^T w = 1`
- `v_mode^T w = 0`
- `w_i >= 0`

Where:

- `R` is diagonal using short-noise metric `N1_med[i,a]^2`
- if `N1_med` is unavailable, use identity `R = I`

### Fallback solve

If exact bounded rejection fails, solve a leakage-penalized problem:

`minimize w^T R w + lambda * (v_mode^T w)^2`

Subject to:

- `1^T w = 1`
- `w_i >= 0`
- optional upper bound `w_i <= w_max`

Default candidates:

- `w_max = 0.15`
- tune `lambda` until mode leakage is materially reduced without excessive noise penalty

### Diagnostics

Store/report for each axis:

- `mode_leak_equal = abs(u^T v_mode)`
- `mode_leak_mr = abs(w_mr^T v_mode)`
- `mode_leak_reduction = 1 - mode_leak_mr / mode_leak_equal`
- ideal white-noise penalty vs equal average:

`noise_penalty = sqrt((w_mr^T R w_mr) / (u^T R u))`

Default acceptance target:

- `mode_leak_reduction >= 50%` for enabled axes
- `noise_penalty <= 1.05`, unless validation proves the tradeoff is beneficial

## 14. Static per-axis weighting fallback

Static per-axis weighting is allowed only as a fallback or comparison method.

Runtime rule:

`g_static[a] = sum_i(w_static[i,a] * g[i,a]) / sum_i(w_static[i,a])`

Static weighting may be useful when the problem is dominated by individual bad sensor/axis pairs.

Static weighting is not sufficient when the dominant drift is a mixed-sign spatial mode. In that case, downweighting high-loading sensors can reduce or destroy natural cancellation and worsen fused wander.

## 15. Static weighting characterization metrics

For fallback static weighting, retain the stable per-sensor metrics.

For each sensor `i`, axis `a`, log `k`:

### 15.1 Allan BI metric

- `BI[i,a,k]`
- from overlapping Allan deviation minimum on the trimmed stable log

### 15.2 DR-wander metrics

From the 30 s smoothed residual after startup calibration:

- `W5[i,a,k]` = range over first 5 min
- `W10[i,a,k]` = range over first 10 min
- `W15[i,a,k]` = range over first 15 min, if available

Where:

`range = max - min`

### 15.3 Short-noise preservation metric

For validation and weight penalty:

- `N1[i,a,k]`
- raw short-term noise proxy, e.g. 1 s standard deviation

## 16. Static weighting score

For each sensor and axis, aggregate across logs using medians:

- `BI_med[i,a]  = median_k BI[i,a,k]`
- `W5_med[i,a]  = median_k W5[i,a,k]`
- `W10_med[i,a] = median_k W10[i,a,k]`
- `W15_med[i,a] = median_k W15[i,a,k]`
- `N1_med[i,a]  = median_k N1[i,a,k]`

Define the stable DR score with 10 min weighted highest.

If 15 min is available:

`DR_med[i,a] = geometric_mean(W5_med, W10_med, W10_med, W15_med)`

If 15 min is not available:

`DR_med[i,a] = geometric_mean(W5_med, W10_med, W10_med)`

Normalize within each axis:

`BI_n[i,a] = BI_med[i,a] / median_j(BI_med[j,a])`

`DR_n[i,a] = DR_med[i,a] / median_j(DR_med[j,a])`

Score:

`score[i,a] = (DR_n[i,a]^2 * BI_n[i,a])^(1/3)`

Raw static weight:

`w_raw[i,a] = score[i,a]^(-1.0)`

Clamp:

`w_static[i,a] = clamp(w_raw[i,a], 0.35, 1.0)`

Deadband:

If `score[i,a] < 1.05`, set:

`w_static[i,a] = 1.0`

Weights may be rounded to the nearest `0.05` for inspection/storage.

## 17. Validation

Validate every candidate table on stable logs. If possible, keep at least one holdout log.

Compare against:

- equal-weight average across all 16 sensors
- stress-mode-rejecting fusion candidate
- static weighted average candidate, if used
- current fused runtime output, if useful for reference

Validation metrics per axis:

- `W5`, `W10`, `W15` fused-output range after startup bias calibration and 30 s smoothing
- rolling 10 min range over the full stable log
- Allan BI of fused output
- short-term noise proxy, e.g. 1 s standard deviation
- PC1 mode leakage reduction, if stress-mode rejection is enabled

### Required pass criteria for stress-mode rejection

Enable stress-mode rejection per axis only if median holdout/validation results show:

- `W10` improvement `>= 10%`, or no `W10` degradation with BI improvement `>= 10%`
- Allan BI improvement `>= 10%`, unless DR metrics are the explicit primary target for that axis
- short-term noise degradation `<= 5%`
- no `W5`, `W10`, or `W15` degradation `> 10%` on more than one validation log
- PC1 leakage reduced versus equal average

### Rejection criteria

Reject the candidate for an axis if:

- mode loading repeatability fails
- short-term noise degradation exceeds limit
- DR-window wander degrades materially on validation logs
- the enabled low-frequency correction creates startup steps or settling artifacts

If stress-mode rejection fails for an axis, fallback order is:

1. equal-weight average
2. validated static per-axis weighting

## 18. Storage

Calibration data shall store per-axis fusion configuration.

Recommended fields:

- `gyro_fusion.mode.x/y/z`: `equal | stress_mode_reject | static_weight`
- `gyro_fusion.fc_hz.x/y/z`
- `gyro_stress_mode.v.x/y/z[16]`
- `gyro_stress_mode.weight.x/y/z[16]`
- `gyro_stress_mode.ev1.x/y/z`
- `gyro_stress_mode.similarity.x/y/z`
- `gyro_static_weight.x/y/z[16]`

Default values:

- mode: `equal`
- cutoff: disabled / zero
- all static weights: `1.0`

Calibration is board-specific and assembly-specific.

## 19. Runtime integration

At fusion time:

1. read calibrated gyro sample for each sensor
2. verify stable-heated operating conditions
3. compute equal gyro average
4. if enabled for the axis, compute mode-rejecting weighted average
5. low-pass only the difference between mode-rejecting and equal average
6. add the low-frequency correction to the equal average
7. output fused gyro

Accel remains equal-weight in v1.

## 20. Re-characterization triggers

Recompute fusion calibration if any of the following change:

- board revision
- IMU replacement
- mechanical assembly / mounting / screw torque
- enclosure or mounting interface
- heater control behavior
- heater setpoint
- ODR / LPF / decimation
- gyro calibration model
- fusion sampling pipeline
- PCB rework near sensor/heater area

## 21. Initial current-board observations

These observations are non-normative and must not be shipped without validation.

From the current stable heater log, the gyro PCA result showed:

- X gyro: moderate PC1 mode, approximately `56%` explained variance
- Y gyro: weaker/multi-mode behavior, approximately `40%` explained variance
- Z gyro: strong PC1 mode, approximately `93%` explained variance

The Z gyro mode showed strong mixed-sign spatial structure with top-vs-bottom opposition, consistent with a board/package stress mode rather than scalar temperature drift.

Previous static seed weights are historical only. Static downweighting can worsen fused output when the dominant drift is a mixed-sign spatial mode. Stress-mode-rejecting weights should be validated before shipping static offender weights for this board.

## 22. Acceptance outcome

This spec is considered successful if, in stable 40C operation:

- fused gyro output is smoother over DR windows
- Allan BI improves versus equal averaging
- short-term array noise improvement is substantially preserved
- behavior is consistent across repeated stable logs
- enabled axes have repeatable spatial loadings and reduced stress-mode leakage
