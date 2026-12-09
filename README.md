# How Long Will I Wait? Sample Size and Sampling Error

A simulation study of how the error of an estimate shrinks as sample size grows, written as a blog post for a Computational Probability course (Deliverable 2).

**[Read the blog post](https://gaayathrimathuria.github.io/sampling-error/clinic-waiting-room.html)**

## The question

A researcher times 100 patients in a clinic waiting room to estimate the average wait. Their advisor asks them to cut the error in half. Is doubling the sample size enough?

## Approach

- **Model:** patient wait times follow a Gamma distribution (shape = 2, scale = 7.5), so the true mean wait is 15 minutes.
- **Simulation:** run 2,000 simulated studies at each sample size from n = 10 to n = 5,120 (doubling each time), and record how far each study's average lands from the truth.
- **Measure:** mean squared error (MSE) and its square root (RMSE, the typical error in minutes), plotted against sample size on ordinary and log-log axes.

## Result

MSE has a log-log slope of about −1, so the typical error (RMSE) has a slope of about −½. Error shrinks with √n, so **halving the error takes 4× the data**: 400 patients, not 200.

## Files

| File | Description |
|---|---|
| `clinic-waiting-room.ipynb` | Source notebook with code, figures and write-up |
| `clinic-waiting-room.html` | Rendered blog post ([view online](https://gaayathrimathuria.github.io/sampling-error/clinic-waiting-room.html)) |
| `*.png` | Images used in the post |

## Running it

Requires Python with `numpy`, `pandas`, `matplotlib` and `scipy`.

```bash
pip install numpy pandas matplotlib scipy
```

Open the notebook in Jupyter or VS Code and run all cells. To render the HTML with [Quarto](https://quarto.org):

```bash
quarto render clinic-waiting-room.ipynb --execute
```
