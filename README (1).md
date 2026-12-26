# FoilLab

FoilLab is an aerofoil analysis tool that runs in your browser. It follows the XFOIL workflow: load an aerofoil, set the flow, then read lift, drag and moment at one angle or over a range of angles.

It is a single HTML file with nothing to install.

## How to open it

Double-click `foillab.html` to open it in a modern browser such as Chrome, Edge or Firefox. It works offline; only the web fonts need internet.

## Quick start

1. Type `2415` in the NACA box and click **Load**.
2. Click **Viscous** at the top right.
3. Set the Reynolds number to `500k`.
4. Move the **Angle of attack** slider to 5°.

With the other settings left at their defaults, you should see:

| Result | Value |
|---|---|
| CL | 0.776 |
| CD | 0.0113 |
| CM | −0.047 |
| Lift ÷ drag | 68.9 |

5. Click **Run sweep** to plot polars from −4° to 18°.

## Inviscid or viscous?

| Mode | Gives you | Use it for |
|---|---|---|
| Inviscid | Lift, moment, pressure distribution | Quick checks of ideal flow |
| Viscous | All of the above, plus drag, transition and separation | Drag, polars and stall |

The app starts in inviscid mode, where drag is always zero and the aerofoil never stalls.

## Features

- **Aerofoil:** NACA 4-digit and 5-digit codes, or your own coordinates (Selig or Lednicer format)
- **Flap:** hinge position and deflection
- **Flow:** Reynolds number, Ncrit and forced transition (trip) points
- **Target lift:** finds the angle of attack for a given CL
- **Polar sweep:** stores up to 8 polars so you can compare them
- **Flow view:** streamlines, moving smoke, pressure arrows, boundary layer and panels
- **Shape study:** shows how camber or thickness changes the results (NACA 4-digit only)
- **Same analysis in XFOIL:** lists the matching XFOIL commands so you can check a result

## Inputs

| Input | Meaning | Default |
|---|---|---|
| Panels | Number of surface panels (60 to 300) | 160 |
| Reynolds number | ρVc/μ, based on chord. Accepts `500000`, `500k` or `0.5M` | 1,000,000 |
| Ncrit | Transition setting. 9 is a standard wind tunnel; use less for turbulent air | 9 |
| Trip, upper and lower | Forces transition at this x/c. 1 means free transition | 1 |

Reynolds number, Ncrit and trip points only affect viscous mode.

## Saving results

| Button | File |
|---|---|
| Save coordinates | `.txt` |
| Save polars | `.csv` |
| Save Cp data, or boundary layer data | `.csv` |
| Save image | `.png` |

Your settings and polars are not kept when you close or refresh the page, so save them first.

## How it works

1. **Geometry:** builds the aerofoil and splits its surface into panels.
2. **Inviscid flow:** Hess–Smith panel method with the Kutta condition.
3. **Laminar boundary layer:** Thwaites' method.
4. **Transition:** e^N method.
5. **Turbulent boundary layer:** Head's method.
6. **Drag:** Squire–Young formula, plus an extra term when the flow separates.
7. **Stall:** Kirchhoff flow-separation model.

## Accuracy and limits

The app's own notes give these figures. They were not checked independently for this README.

- **Re of 1,000,000 and above:** lift before stall is typically within 0.02 of XFOIL, drag within 5–15%, and maximum lift within about 10%.
- **Re below 300,000:** results are rougher, because laminar separation bubbles matter.
- **After stall:** treat the numbers as trends only.

It does not include:

- 3-D wings, fuselages or tails (it analyses 2-D sections only)
- Compressibility (Mach number)
- Full viscous–inviscid coupling or wake modelling
- XFOIL's inverse design tools

Check important results against XFOIL, CFD or wind tunnel data.

## Code structure

Everything is in `foillab.html`:

| Part | Contents |
|---|---|
| `<style>` | Layout, with light and dark themes |
| `<body>` | Controls, flow view, results and plots |
| First `<script>` | Solver, available as `window.Foil` |
| Second `<script>` | Interface, plots and file saving |

The main solver functions are `nacaContour`, `parseDat`, `applyFlap`, `repanel`, `buildSolver`, `inviscid` and `viscous`.
