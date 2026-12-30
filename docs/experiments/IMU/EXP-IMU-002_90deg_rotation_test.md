# EXP-IMU-002: 90° Clockwise and Counterclockwise Rotation Test

**Test Category:** IMU Validation
**Sensor:** MPU6050
**Test Date:** 15 Dec 2026
**Status:** Completed

## 1. Objective

Evaluate the MPU6050 gyroscope response during two consecutive controlled rotational maneuvers:

- 90° clockwise rotation.
- 90° counterclockwise rotation.

The objective is to examine angular-rate measurements, rotational direction detection, residual bias, and cross-axis response.

## 2. Measurement Overview

The recorded data contains corrected angular velocity measurements along three axes:

- `gx_corr`: Corrected angular velocity around X.
- `gy_corr`: Corrected angular velocity around Y.
- `gz_corr`: Corrected angular velocity around Z.

The dominant response appears on the Z-axis, indicating that the main rotational motion occurred around this axis.

## 3. Observations

Based on visual inspection of the plotted data:

- The X and Y angular-rate signals remain relatively close to zero.
- The Z-axis signal exhibits two major rotational phases.
- The first phase has a predominantly negative angular velocity.
- The second phase has a predominantly positive angular velocity.
- The gyroscope signal exhibits fluctuations during rotational motion.
- The corrected signals return close to zero after the rotational phases.

Approximate angular-rate extrema observed in the plot:

| Parameter | Approximate value |
|---|---:|
| First rotational phase | -0.70 rad/s |
| Second rotational phase | +0.54 rad/s |
| X/Y residual variations | Within approximately ±0.04 rad/s |

These values are visual estimates, not exact numerical results extracted from the original dataset.

## 4. Engineering Interpretation

The opposite signs of the two dominant Z-axis angular-rate phases are consistent with rotations in opposite directions.

The relatively small X and Y responses suggest limited cross-axis excitation during the test.

A more quantitative evaluation should integrate the corrected Z-axis angular velocity over each maneuver to estimate the corresponding angular displacement.

## 5. Further Analysis

The following analyses are recommended:

1. Integrate angular velocity to estimate the first and second rotation angles independently.
2. Compare estimated angles against the 90° reference rotations.
3. Calculate angular displacement error.
4. Evaluate residual drift before and after motion.
5. Investigate the effect of filtering on angular-rate noise.

## 6. Conclusion

The test demonstrates that the MPU6050 can detect rotational motion and distinguish opposite rotational directions around the Z-axis.

The accuracy of the estimated 90° rotations must be determined through numerical integration and comparison with the reference angles.
