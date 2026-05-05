# NACA0012 0° Airfoil CFD Case Study

## 1. Case Description

This case studies the external flow around a 2D NACA0012 airfoil at 0° angle of attack. The objective is to validate the Star-CCM+ CFD workflow and compare common RANS turbulence models.

---

## 2. Physical Conditions

| Parameter | Value | Note |
|---|---:|---|
| Airfoil | NACA0012 | Symmetric airfoil |
| Angle of attack | 0° | Baseline case |
| Fluid | Air | Standard atmospheric condition |
| Density | 1.225 kg/m³ | Standard sea-level air density |
| Dynamic viscosity | 1.7894e-5 Pa·s | Typical air viscosity |
| Flow regime | External flow | Airfoil aerodynamic validation |

---

## 3. Computational Domain Recommendation

A typical 2D airfoil computational domain can be defined as:

- Inlet distance from leading edge: 10c.
- Outlet distance from trailing edge: 20c.
- Upper and lower far-field distance: 10c.
- Airfoil chord length: c.

The domain should be large enough to reduce artificial boundary influence on the near-airfoil pressure and velocity field.

---

## 4. Mesh Strategy

Recommended mesh controls:

1. **Global base size**: determined by domain scale.
2. **Target surface size**: refined on the airfoil wall.
3. **Minimum surface size**: smaller near leading and trailing edges.
4. **Prism layers**: used to resolve near-wall boundary layer.
5. **Leading-edge refinement**: captures rapid pressure variation.
6. **Trailing-edge refinement**: captures wake separation and velocity gradient.
7. **Wake volume refinement**: improves downstream vortex and wake prediction.

---

## 5. Physics Models

Initial model:

- Steady RANS.
- Segregated flow solver.
- Constant density air.
- SST k-ω turbulence model.
- Two-dimensional mesh.

Comparison models:

- Spalart-Allmaras.
- Standard k-ω.
- Standard k-ε or realizable k-ε.

---

## 6. Monitors and Reports

The case should monitor:

- Continuity residual.
- Momentum residuals.
- Turbulence residuals.
- Lift coefficient.
- Drag coefficient.
- Moment coefficient.
- Pressure coefficient distribution.

---

## 7. Expected Results at 0°

Because NACA0012 is symmetric and the angle of attack is 0°:

- The lift coefficient should be close to zero.
- The pressure distribution on upper and lower surfaces should be approximately symmetric.
- The wake should be symmetric behind the trailing edge under ideal conditions.
- Drag coefficient should reach a stable value after convergence.

---

## 8. PPT Conclusion Template

At 0° angle of attack, the velocity field around the NACA0012 airfoil remains generally symmetric. The flow accelerates around the upper and lower surfaces, while a wake region appears downstream of the trailing edge. The SST model provides stable convergence and reasonable near-wall behavior, making it suitable as the baseline turbulence model for subsequent RANS model comparison.
