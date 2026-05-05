# NACA0012 0° Star-CCM+ Workflow Example

## 1. Geometry and Domain

1. Import or create NACA0012 airfoil geometry.
2. Set chord length `c = 1 m` or normalize all dimensions by chord length.
3. Create computational domain:
   - Inlet: 10c upstream of leading edge.
   - Outlet: 20c downstream of trailing edge.
   - Upper boundary: 10c above centerline.
   - Lower boundary: 10c below centerline.

## 2. Boundary Conditions

| Boundary | Type | Setting |
|---|---|---|
| Inlet | Velocity Inlet | Freestream velocity |
| Outlet | Pressure Outlet | 0 Pa gauge |
| Upper / Lower | Symmetry or Far-field | Reduce artificial wall influence |
| Airfoil | Wall | No-slip wall |

## 3. Mesh Controls

| Region | Control | Purpose |
|---|---|---|
| Airfoil surface | Fine surface mesh | Capture pressure gradient |
| Leading edge | Local refinement | Capture stagnation and acceleration |
| Trailing edge | Local refinement | Capture wake formation |
| Wake region | Volume refinement | Improve downstream wake prediction |
| Wall-normal direction | Prism layers | Resolve boundary layer |

## 4. Physics Model

Baseline:

- Steady.
- Segregated flow.
- Constant density air.
- RANS turbulence.
- SST k-ω.

Comparison:

- Spalart-Allmaras.
- k-ω.
- k-ε.

## 5. Monitors

Create monitors for:

- Residuals.
- Lift coefficient.
- Drag coefficient.
- Moment coefficient.

## 6. Post-processing

Create the following scenes and plots:

1. Mesh scene.
2. Velocity magnitude contour.
3. Static pressure contour.
4. Cp contour.
5. Streamline plot.
6. Residual plot.
7. CL/CD monitor plot.
8. Cp-x/c plot.

## 7. Verification

At 0° angle of attack:

- CL should be near zero.
- Upper and lower Cp curves should be close.
- Velocity field should be symmetric.
- Wake should be physically reasonable.
- Residuals and force coefficients should become stable.
