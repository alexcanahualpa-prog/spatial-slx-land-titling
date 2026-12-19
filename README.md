# Spatial Econometrics of Urban Land Titling

Computational companion to the independent research note by **Alex Canahualpa** (August 2026), *La estructura espacial de los efectos electorales de la titulación urbana: Interferencia territorial, modelos SLX y extensión espectral*.

The note develops a theoretical SLX extension of the working paper by Pavel Coronado Castellanos and Carlos Schmidt-Padilla, *The electoral effects of informal welfare policies: Evidence from the Peruvian urban property rights program (1996–2021)* (2026, unpublished manuscript, as cited in the note). This is an independent methodological extension, not a collaboration with those authors or an empirical replication of their study.

## Notebook

[Spatial_SLX.ipynb](Spatial_SLX.ipynb) reconstructs the six-district, two-period synthetic example from Section 5 and Appendix B and implements the external graph-exposure operator proposed in Section 7:

- adjacency and row-standardized spatial weights;
- exposure intensity, maturity and local contextual lags;
- synthetic SLX outcome and closed-territory comparison;
- automatic validation of all 84 derived entries in Table 8;
- symmetric normalized graph Laplacian, eigendecomposition, heat kernel and external-only multiscale exposure;
- visual comparison of own and contextual components, and local versus multiscale exposure.

All inputs are synthetic and embedded directly in the notebook. The notebook was prepared as an AI-assisted computational reconstruction of the research note.

## Run

Install the dependencies in your Jupyter environment:

```bash
pip install -r requirements.txt
```

Open the notebook in Jupyter Notebook or JupyterLab and select **Restart & Run All**. If Jupyter is not installed, install it separately (e.g. `pip install notebook`).

The code cells were executed sequentially in Python with NumPy 2.3.5, pandas 2.2.3 and Matplotlib 3.10.8; every numerical assertion passed. The displayed outputs were captured from that execution. A live Jupyter kernel was not available in the verification environment.

## Interpretation and limits

The 12 observations are fictional, the coefficients are assigned for illustration, and the calculations are deterministic. No model is fitted, no electoral data are included, and no real causal effect is estimated. The synthetic E–F late-period outcome difference equals 0.28 percentage points solely by construction. The spectral calculations illustrate different graph-based exposure operators, not a new estimated causal mechanism.

The unpublished research note and the original authors' manuscript are not distributed here. References and equation context are included in the notebook.
