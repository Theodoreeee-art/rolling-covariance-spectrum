# Rolling spectrum of a stock correlation matrix

How do the eigenvalues and eigenvectors of the correlation matrix of US stock returns evolve over time?
The notebook `notebooks/rolling_spectrum.ipynb` uses 100 random stocks (2016-2025), a one-year rolling window
moved by 5 days, and studies:

- the noise bulk vs the Marchenko-Pastur law, and the eigenvalues that carry information;
- the market mode (largest eigenvalue) through time, and its jump during the Covid crash;
- the stability of the eigenvectors (overlaps between windows, top-K subspace);
- what the eigenvectors look like (participation ratio, long/short sector portfolios, block structure);
- correlation vs covariance, and the effect of the window length.

Data: `data/returns.parquet`, daily returns of ~670 US large caps (from the P15 portfolio project).

```bash
pip install numpy pandas pyarrow matplotlib jupyter
jupyter notebook notebooks/rolling_spectrum.ipynb
```
