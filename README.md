# Pert11-friction-bending-machine
An interactive engineering learning platform featuring 50 sheet metal forming case studies, editable parameters, automated calculations, dynamic visualizations, animated simulations, and downloadable PDF reports for practical manufacturing education.
# Interactive Sheet Metal Forming Lab

An interactive educational application for learning, calculating, and simulating sheet metal forming processes. This application provides engineering-based case studies, editable process parameters, step-by-step calculations, graphical visualizations, and simulation features to support practical learning in Manufacturing Engineering.

## 1. Application Overview

**Interactive Sheet Metal Forming Lab** is a browser-based learning tool designed to help students understand the fundamental principles and engineering calculations involved in sheet metal forming.

The application covers five major modules, consisting of 50 interactive case studies (10 cases per module).

### Learning Modules

| Module | Topic | Case Studies |
|---|---|---:|
| 1 | Temperature Effects in Metal Forming | 10 |
| 2 | Friction and Lubrication in Forming | 10 |
| 3 | Shearing and Blanking | 10 |
| 4 | Bending and Springback | 10 |
| 5 | Deep Drawing | 10 |
| | **Total** | **50** |

## 2. Main Features

- **50 Engineering Case Studies:** Each module contains 10 industrially oriented learning scenarios.
- **Editable Input Parameters:** Users can modify material properties, dimensions, process parameters, and operating conditions.
- **Step-by-Step Calculations:** Engineering calculations are presented in sequential stages.
- **Dynamic Results:** Outputs are recalculated based on the entered parameters.
- **Interactive Graphs:** Visual representations help users interpret the effects of changing process variables.
- **Animated Process Simulation:** Schematic animations illustrate the fundamental mechanisms of metal forming.
- **Audio Feedback:** Sound feedback is available during simulator interaction.
- **Video Recording:** Users can record the canvas-based simulation and save it as a WebM video.
- **PDF Export:** Users can export their calculation results and report using their student identity.
- **Responsive Interface:** The application is designed to work on desktop and laptop browsers.

## 3. System Requirements

The application runs directly in a modern web browser.

Recommended environment:

- Google Chrome
- Microsoft Edge
- Mozilla Firefox
- Safari

An internet connection is recommended because the PDF export functionality uses external JavaScript libraries loaded through CDN.

No server installation or database configuration is required for the standalone HTML version.

## 4. How to Access the Application

1. Download or clone this repository.
2. Locate the main HTML file.
3. Open the HTML file using a modern web browser.
4. Wait until the application interface is fully loaded.
5. Select the module you want to study.

The application can run locally without a backend server.

## 5. Standard Operating Procedure (SOP)

### Step 1 – Enter Student Information

Before starting a case study, complete the student identification fields:

| Field | Description |
|---|---|
| NIM | Student identification number |
| Name | Full student name |
| Department | Study program or department |

Make sure that the information is correct because it is used in the exported PDF report filename and report identification.

### Step 2 – Select a Learning Module

Choose one of the five available modules:

1. Temperature Effects
2. Friction and Lubrication
3. Shearing and Blanking
4. Bending and Springback
5. Deep Drawing

Each module contains 10 case studies.

### Step 3 – Select a Case Study

1. Open the selected module.
2. Review the available case studies.
3. Select one case based on the assignment.
4. Read the industrial problem description carefully.
5. Identify the engineering objectives and required outputs.

Students should understand the physical process before modifying the numerical parameters.

### Step 4 – Review the Initial Parameters

Examine the default input values provided by the selected case study.

Typical input parameters include:

- Material type and mechanical properties.
- Sheet thickness.
- Process temperature.
- Friction coefficient.
- Lubrication conditions.
- Tool and die dimensions.
- Punch dimensions.
- Forming force parameters.
- Geometric and process factors.

Always check the units before performing calculations.

**Important:** Do not mix units such as mm, m, MPa, N, and kN without proper conversion.

### Step 5 – Modify Input Parameters

Users can change the available numerical inputs to investigate different operating conditions.

Recommended procedure:

1. Record the initial input values.
2. Change one parameter at a time.
3. Execute or update the calculation.
4. Record the resulting output.
5. Compare the results with the initial condition.
6. Repeat the process for other parameters.

This procedure helps students understand parameter sensitivity and the relationships between material properties, process conditions, and manufacturing performance.

### Step 6 – Execute Engineering Calculations

After entering the required parameters, use the calculation interface to obtain the results.

Depending on the selected module, the application may include the following engineering calculations:

| Module | Main Engineering Calculations |
|---|---|
| Temperature Effects | Johnson–Cook flow stress model and temperature effects |
| Friction and Lubrication | Coulomb friction force and estimated total process force |
| Shearing and Blanking | Cutting force, design force, and clearance ratio |
| Bending and Springback | Bend allowance, outside setback, bend deduction, and springback |
| Deep Drawing | Drawing ratio, punch force, and blank holder force |

Students should record the input values, equations, intermediate calculations, final outputs, and engineering interpretations.

### Step 7 – Analyze Graphs and Results

Review the displayed graphs and numerical outputs.

The analysis should address:

- The relationship between input parameters and calculated outputs.
- The influence of material properties on process performance.
- Changes in forming force and process requirements.
- Potential manufacturing defects.
- Machine capacity and process limitations.
- The most appropriate operating conditions based on the calculated results.

Do not interpret numerical results without considering the physical meaning of the manufacturing process.

### Step 8 – Run the Animated Simulation

Use the simulation controls to observe the schematic forming process.

The animation is intended to illustrate the basic deformation mechanism and tool-workpiece interaction.

Students should observe:

- The movement of the forming tool.
- The deformation of the workpiece.
- The interaction between the tool and material.
- The relationship between process parameters and the displayed results.

The animation is an educational visualization, not a finite element analysis (FEA) model.

### Step 9 – Record the Simulation Video

If the video recording feature is available:

1. Select the simulation recording control.
2. Start the recording process.
3. Observe the animation during the recording period.
4. Wait until the recording is completed.
5. Save the generated WebM video file.

The generated video can be used as supplementary material for assignments and presentations.

### Step 10 – Export the Calculation Report

After completing the case study:

1. Verify the student identification fields.
2. Review the numerical inputs.
3. Check the calculation outputs.
4. Review the displayed interpretation.
5. Select the PDF export function.
6. Save the generated PDF report.

The report filename is generated using the student identification information.

Recommended filename format:

`NIM_Name_Department.pdf`

Example:

`12345678_Johan_ManufacturingEngineering.pdf`

If PDF export does not work because external libraries cannot be loaded, use the browser's **Print → Save as PDF** function as an alternative.

## 6. Engineering Models and Equations

The application uses simplified engineering models for educational calculations.

### 6.1 Temperature Effects – Johnson–Cook Model

\[
\sigma =
[A+B\varepsilon^n]
[1+C\ln(\dot{\varepsilon}/\dot{\varepsilon}_0)]
[1-(T^*)^m]
\]

Where:

- \(\sigma\) = equivalent flow stress
- \(A\) = initial yield stress
- \(B\) = strain hardening coefficient
- \(\varepsilon\) = equivalent plastic strain
- \(n\) = strain hardening exponent
- \(C\) = strain-rate coefficient
- \(\dot{\varepsilon}\) = plastic strain rate
- \(T^*\) = homologous temperature
- \(m\) = thermal softening exponent

### 6.2 Friction and Lubrication

\[
F_f=\mu N
\]

Where:

- \(F_f\) = friction force
- \(\mu\) = coefficient of friction
- \(N\) = normal contact force

### 6.3 Shearing and Blanking

\[
F_s=L\,t\,\tau_s
\]

\[
F_d=K F_s
\]

Where:

- \(F_s\) = theoretical cutting force
- \(L\) = total cutting perimeter
- \(t\) = sheet thickness
- \(\tau_s\) = material shear strength
- \(F_d\) = design cutting force
- \(K\) = design factor

### 6.4 Bending

\[
BA=\theta(R_i+K_f t)
\]

\[
OSSB=(R_i+t)\tan(\theta/2)
\]

\[
BD=2OSSB-BA
\]

Where:

- \(BA\) = bend allowance
- \(OSSB\) = outside setback
- \(BD\) = bend deduction
- \(R_i\) = inside bend radius
- \(K_f\) = K-factor
- \(t\) = sheet thickness
- \(\theta\) = bend angle in radians

### 6.5 Deep Drawing

\[
DR=\frac{D_b}{D_p}
\]

\[
r=\frac{D_b-D_p}{D_b}\times100\%
\]

An approximate punch force model is:

\[
F_p\approx\pi D_p t\,UTS(DR-0.7)
\]

An approximate blank holder force model is:

\[
BHF=p_{bh}\frac{\pi}{4}(D_b^2-D_d^2)
\]

These equations are simplified learning models. Their assumptions and applicability must be considered before using them for industrial process design.

## 7. Student Assignment and Reporting Requirements

For each assigned case study, students are expected to submit:

1. Student identity.
2. Case study title and problem description.
3. Initial input parameters.
4. Modified input parameters, if applicable.
5. Engineering equations.
6. Step-by-step calculations.
7. Final numerical results with units.
8. Graph interpretation.
9. Manufacturing process evaluation.
10. Engineering conclusions and recommendations.
11. Exported PDF report.
12. Simulation video, if required by the instructor.

Students should explain not only what the numerical result is, but also why the result is important for manufacturing operations.

## 8. Technical Limitations

This application is developed for educational and introductory engineering analysis.

Users should consider the following limitations:

- The case study datasets are illustrative learning data, not certified experimental measurements.
- The mathematical models use simplified assumptions.
- The animations are schematic visualizations rather than validated FEA simulations.
- The simulation recording produces WebM video, not MP4.
- The PDF export functionality requires the external libraries to load successfully.
- The application does not replace laboratory testing, material characterization, toolmaker specifications, or industrial process validation.
- Actual forming behavior depends on material anisotropy, strain hardening, strain rate, temperature, lubrication, tooling geometry, and boundary conditions.

For engineering applications, calculated results must be validated against experimental measurements, applicable standards, or reliable numerical simulations.

## 9. Relevant Standards and References

The following standards may be relevant to material characterization and forming-related testing:

| Standard | General Scope |
|---|---|
| ASTM E8/E8M | Tension Testing of Metallic Materials |
| ASTM E21 | Elevated Temperature Tension Tests of Metallic Materials |
| ISO 6892-1 | Metallic Materials – Tensile Testing at Room Temperature |
| ISO 6892-2 | Metallic Materials – Tensile Testing at Elevated Temperature |
| ASTM E290 | Bend Testing of Material for Ductility |
| ISO 7438 | Metallic Materials – Bend Test |
| ISO 12004-2 | Determination of Forming-Limit Curves for Sheet and Strip |

ASME BPVC Section IX is relevant to welding procedure and performance qualification, including specified bend tests. It should not be treated as a general design standard for press-brake bending.

Always verify the latest edition, scope, and applicability of each standard before using it in engineering practice.

## 10. Repository Structure

Recommended repository structure:

```text
interactive-sheet-metal-forming-lab/
│
├── index.html
├── README.md
├── LICENSE
└── assets/
    └── (optional images, documentation, and supporting files)
```

If the application is maintained as a single standalone HTML file, the CSS and JavaScript may remain embedded in `index.html`.

## 11. How to Publish with GitHub Pages

1. Create a new repository on GitHub.
2. Upload the application HTML file.
3. Rename the main HTML file to `index.html`.
4. Upload this `README.md` file.
5. Open the repository's **Settings**.
6. Select **Pages** from the sidebar.
7. Under **Build and deployment**, select **Deploy from a branch**.
8. Select the `main` branch and `/ (root)` folder.
9. Click **Save**.
10. Wait for GitHub Pages deployment to complete.

The application will then be accessible through the GitHub Pages URL provided by GitHub.

## 12. Educational Purpose

This application is intended to support practical learning in:

- Manufacturing Engineering.
- Metal Forming Technology.
- Mechanical Engineering.
- Industrial Engineering.
- Materials Engineering.
- Production Process Planning.
- Engineering Design and Analysis.

The primary objective is to connect engineering theory, mathematical modeling, numerical calculations, and manufacturing process interpretation through interactive case-based learning.

---

**Developed for educational and engineering learning purposes.**

*Interactive Sheet Metal Forming Lab – Learn, Calculate, Simulate, and Analyze.*
