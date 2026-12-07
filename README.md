# Measurement of Hall Effect in P-type and N-type Semiconductors at Varying Temperatures

An interactive, browser-based virtual laboratory experiment following the section layout of the Virtual Labs learning interface.

## Open the experiment

Open **[index.html](./index.html)** in a modern browser, or publish this repository with GitHub Pages.

## Experiment information

| Field | Details |
|---|---|
| Discipline | Physical Sciences |
| Lab | Basics of Physics |
| Experiment | Measurement of Hall Effect in P-type and N-type Semiconductors at Varying Temperatures |
| Student developer | Anjali Sen |
| Roll number | 2507340130010 |
| Department | Information Technology |
| Institute | REC Banda |

## Sections included

- **Aim** – objective and learning outcomes.
- **Theory** – Hall effect, Hall coefficient, equations and P-type/N-type comparison.
- **Pretest** – introductory multiple-choice questions with scoring.
- **Procedure** – step-by-step virtual experiment procedure and observation table.
- **Simulation** – adjustable semiconductor type, temperature, magnetic field, current, thickness and carrier concentration; calculated Hall coefficient and Hall voltage; graph and observation recording.
- **Posttest** – assessment questions with scoring.
- **References** – learning references.
- **Feedback** – local feedback form.

## Model and assumptions

The simulator uses the single-majority-carrier approximation:

\[
R_H = \pm\frac{1}{ne}, \qquad V_H = \frac{R_H I B}{t}
\]

The sign is positive for P-type (holes) and negative for N-type (electrons), using the convention shown in the experiment. The graph displays the calculated Hall voltage across the selected temperature sweep for the current carrier-concentration setting. To explore a temperature-dependent carrier response, adjust the carrier-concentration control and recalculate. This is an educational numerical model, not a substitute for calibrated laboratory measurements or a complete two-carrier semiconductor model.

## Run locally

1. Download or clone this repository.
2. Open `index.html` in Chrome, Edge, Firefox or another modern browser.
3. Internet access is needed to load the Chart.js and Google Fonts CDN resources; the rest of the page is static HTML, CSS and JavaScript.

## Publish with GitHub Pages

1. Open the repository **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select branch **main** and folder **/(root)**, then save.
4. Wait for the Pages deployment to complete. The published URL will be shown in Settings → Pages.

The repository includes an `.nojekyll` file so GitHub Pages serves the static files without a Jekyll build step.

## Technologies

HTML5 · CSS3 · JavaScript · Chart.js
