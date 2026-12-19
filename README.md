# Battery Monitoring & Prediction System — Final Integrated Project (P09)

## Run in Google Colab
1. Open https://colab.research.google.com/.
2. File > Upload notebook > select Battery_Monitoring_Final.ipynb.
3. Runtime > Run all (CPU runtime is sufficient).
4. The notebook regenerates the dataset, 8 plots, tables and automated test results under results/.

The notebook is self-contained. It uses NumPy, Pandas and Matplotlib (available in the standard Colab Python runtime); no GPU, external CSV or hardware is required.

## Files for submission
- Battery_Monitoring_Final.ipynb: full, executed notebook with formulas, code, outputs, figures and decision memo.
- Battery_Monitoring_Submission_Report.pdf: eight-page academic report covering the nine lectures with the team roster on the cover.
- Battery_Monitoring_Presentation.pptx: editable 13-slide English presentation covering the methods, results, conclusion and team roster.
- battery_data.csv: synthetic raw dataset; one masked interior SOC reading.
- results/: cleaned data, rate estimates, least-squares residuals, integration and ODE refinement, root histories, convergence plots, sensitivity analysis and test results.

## Methods
Errors and validation; fixed-point convergence/divergence; linear interpolation; least squares; bisection, false position, Newton-Raphson, secant, fixed point; forward/backward/central/second differences; rectangle, trapezoid, Simpson 1/3 (Newton-Cotes family); Euler, Taylor order 2, RK4; integrated decision.

## Notes
The simulated measurements are generated using an explicitly disclosed exponential reference, not real-device measurements. The threshold and coefficient sensitivity are assumptions. The forecast is not a real-device guarantee. All 16 code cells and 18 automated checks were executed successfully in a Python environment; no claim of live Colab testing is made.
