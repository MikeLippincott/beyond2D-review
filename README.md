# beyond2D-review

Analysis and interactive tools supporting a review of high-content imaging (HCI) beyond 2D: how timepoints, z slices and sample counts trade off against imaging time, data volume and cost.

**Interactive site:** <https://wayscience.github.io/beyond2D-review/>

The site is a single page (`index.html`) with sliders for the imaging parameters. It assumes a confocal imaging system and shows how many timepoints, z slices and samples fit in a given imaging window. It also shows the resulting data volume.

## Repository layout

| Path | Contents |
| --- | --- |
| `index.html` | The interactive search-space page published to GitHub Pages |
| `0.cost_analysis/` | Cost per sample analysis (`notebooks/`, `figures/`) |
| `1.throughput/` | Throughput analysis: Python metrics, R plots, and figures (`notebooks/`, `scripts/`, `figures/`) |
| `pyproject.toml`, `uv.lock` | Python environment (managed with [uv](https://docs.astral.sh/uv/)) |
| `uvr.toml`, `uvr.lock` | R environment (managed with [uvr](https://github.com/nbafrank/uvr)) |
| `uv_setup.sh` | Builds the Python and R environments and registers the Jupyter R kernel |

## Setup

Requires [uv](https://docs.astral.sh/uv/) and `uvr`.

```bash
source uv_setup.sh
```

This creates `.venv`, installs the locked Python and R dependencies, and installs a Jupyter kernel for the R environment.

## Running the analyses

Analyses are Jupyter notebooks in each module's `notebooks/` folder. The throughput scripts are generated from those notebooks:

```bash
bash 1.throughput/run_throughput.sh
```

This converts `1.throughput/notebooks/*.ipynb` to scripts in `1.throughput/scripts/`. Figures are written to each module's `figures/` folder.

## Website

`index.html` is deployed to GitHub Pages by `.github/workflows/publish-pages.yml` on every push to `main` that changes it. Pull requests are checked by `.github/workflows/check-pages.yml`, which confirms the page's script parses and that its charts render without errors.

To preview locally, open `index.html` in a browser. It has no build step.

## License

BSD 3-Clause. See [LICENSE](LICENSE).
