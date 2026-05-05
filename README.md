# AeroCFD-Agent

**AeroCFD-Agent** is an AI-driven CFD workflow agent project for **Star-CCM+**, automotive aerodynamics, and airfoil simulation. The project focuses on converting long CFD workflows into structured agent tasks: task planning, mesh strategy, physics setup, Java Macro generation, post-processing, result verification, and technical report generation.

> Current validation case: **2D NACA0012 airfoil flow simulation at 0° angle of attack**, including RANS turbulence model comparison and aerodynamic post-processing.

---

## 1. Project Motivation

CFD simulation workflows are long, repetitive, and error-prone. A single Star-CCM+ case may involve geometry preparation, domain sizing, mesh controls, prism layers, physics models, solver settings, monitors, reports, scenes, plots, and final technical writing. Students and engineers often lose time on repeated setup work and result interpretation.

AeroCFD-Agent aims to build a reusable agent workflow that can:

- Read simulation task descriptions and screenshots.
- Decompose CFD assignments into executable Star-CCM+ operations.
- Generate setup checklists and Java Macro templates.
- Suggest mesh refinement strategies for airfoil and automotive cases.
- Generate Field Functions, reports, scenes, and plots.
- Verify convergence using residuals, aerodynamic coefficient stability, and Cp curve reasonableness.
- Produce Chinese/English technical reports and presentation content.

---

## 2. Core Application Scenarios

### 2.1 NACA0012 Airfoil Simulation

- 2D airfoil external flow simulation.
- 0° angle of attack baseline case.
- RANS model comparison: SST, Spalart-Allmaras, k-ω, and k-ε.
- Mesh refinement around leading edge, trailing edge, and wake region.
- Cp-x/c curve generation and aerodynamic coefficient analysis.

### 2.2 Automotive Aerodynamics

- Ahmed body wake structure analysis.
- SUV / sedan drag estimation and post-processing.
- Underbody flow and chassis aerodynamic optimization.
- Rear wing and spoiler parametric design.
- CFD competition workflow standardization.

### 2.3 Technical Writing and Presentation

- CFD experiment reports.
- PPT outline and speech draft generation.
- Result interpretation for velocity contour, pressure contour, streamlines, residuals, lift coefficient, drag coefficient, and Cp curve.

---

## 3. Agent Architecture

AeroCFD-Agent is designed as a multi-agent CFD assistant.

| Agent | Responsibility | Output |
|---|---|---|
| Planner Agent | Decomposes the CFD problem into geometry, meshing, physics, solver, post-processing, and report stages | Task plan and execution checklist |
| CFD Expert Agent | Determines physical models, boundary conditions, convergence criteria, and aerodynamic metrics | Model setup recommendations |
| Mesh Strategy Agent | Designs surface mesh, volume mesh, wake refinement, and prism layer controls | Mesh parameter table |
| Macro Coder Agent | Generates Star-CCM+ Java Macro templates and Field Function definitions | Macro code and automation snippets |
| Verifier Agent | Checks residual convergence, force coefficient stability, Cp curve quality, and image consistency | Verification report |
| Report Writer Agent | Generates formal technical report and presentation text | Report, PPT content, and conclusions |

---

## 4. Repository Structure

```text
AeroCFD-Agent/
├── README.md
├── LICENSE
├── .gitignore
├── docs/
│   ├── project_overview.md
│   ├── workflow.md
│   ├── naca0012_case_study.md
│   ├── roadmap.md
│   └── mimo_application_text.md
├── prompts/
│   ├── planner_prompt.md
│   ├── cfd_expert_prompt.md
│   ├── mesh_strategy_prompt.md
│   ├── macro_coder_prompt.md
│   ├── verifier_prompt.md
│   └── report_writer_prompt.md
├── macros/
│   ├── starccm_naca0012_template.java
│   └── field_functions.md
├── examples/
│   ├── naca0012_0deg_workflow.md
│   ├── sample_report.md
│   └── sample_mimo_application.md
├── assets/
│   ├── README.md
│   ├── workflow_architecture.svg
│   └── naca0012_workflow_diagram.svg
├── src/
│   ├── agent_schema.json
│   └── config.yaml
└── scripts/
    └── generate_case_folder.py
```

---

## 5. Initial Validation Case

The first validation case is **NACA0012 airfoil flow simulation at 0° angle of attack**.

The workflow includes:

1. Define airfoil geometry and computational domain.
2. Set inlet, outlet, far-field, and airfoil wall boundaries.
3. Generate 2D mesh with leading-edge, trailing-edge, and wake refinement.
4. Configure RANS turbulence models.
5. Monitor residuals, lift coefficient, drag coefficient, and moment coefficient.
6. Create pressure coefficient Field Function.
7. Generate velocity contour, pressure contour, streamline, Cp contour, residual plot, and Cp-x/c plot.
8. Compare SST, S-A, k-ω, and k-ε results.
9. Generate final report and PPT conclusions.

---

## 6. Why Long-Context Model Credits Are Needed

A complete CFD agent workflow requires long-context reasoning and repeated model calls. Typical tasks include:

- Reading long simulation task documents.
- Interpreting Star-CCM+ screenshots and result plots.
- Generating detailed operation steps.
- Producing Java Macro templates.
- Checking parameter consistency.
- Comparing multiple turbulence models.
- Writing technical reports and PPT scripts.
- Performing iterative verification and correction.

Each case may require many rounds of planning, coding, verification, and writing. Future work will expand to multiple airfoils, mesh densities, turbulence models, vehicle bodies, and aerodynamic optimization cases.

---

## 7. Roadmap

- [x] Project architecture design.
- [x] NACA0012 0° workflow definition.
- [x] Multi-agent prompt templates.
- [x] Star-CCM+ macro template scaffold.
- [ ] Upload real Star-CCM+ mesh and post-processing screenshots.
- [ ] Add complete SST baseline result report.
- [ ] Add S-A / k-ω / k-ε comparison results.
- [ ] Extend to Ahmed body simulation.
- [ ] Extend to automotive underbody and rear wing optimization.

---

## 8. License

This project is released under the MIT License.
