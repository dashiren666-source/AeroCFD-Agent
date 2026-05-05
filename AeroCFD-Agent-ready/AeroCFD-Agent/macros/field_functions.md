# Star-CCM+ Field Functions for NACA0012 Case

## 1. Pressure Coefficient

```text
Cp = (StaticPressure - ReferencePressure) / (0.5 * Density * Velocity^2)
```

For example, if:

- Reference pressure = 0 Pa gauge
- Density = 1.225 kg/m³
- Velocity = 50 m/s

Then:

```text
DynamicPressure = 0.5 * 1.225 * 50^2 = 1531.25 Pa
Cp = $Pressure / 1531.25
```

In Star-CCM+ user field function form:

```text
($Pressure - 0.0) / 1531.25
```

---

## 2. Normalized Chord Coordinate

If the leading edge x-coordinate is `x_LE` and chord length is `c`:

```text
x_over_c = (x - x_LE) / c
```

If `x_LE = 0` and `c = 1`:

```text
$$Position[0]
```

If `x_LE = -0.5` and `c = 1`:

```text
$$Position[0] + 0.5
```

---

## 3. Recommended Plots

| Plot | X Axis | Y Axis | Purpose |
|---|---|---|---|
| Cp-x/c | x/c | Cp | Surface pressure distribution |
| Residual Plot | Iteration | Residual | Convergence check |
| CL Plot | Iteration | Lift Coefficient | Lift stability check |
| CD Plot | Iteration | Drag Coefficient | Drag stability check |
