# NYC taxi fare and trip duration prediction

## Exploratory data analysis

Open `EDA.ipynb` to review the executed analysis. To analyze another month, place
the Parquet file in `Data/`, update `DATASET_PATH` in the first code cell,
and restart the kernel and run all cells. Use the same Yellow Taxi columns as
the supplied dataset. Time charts use the most frequent pickup month in the file.
All explanatory text and code comments are in English.

The EDA covers data quality, distributions, temporal patterns, correlations,
weekday/hour demand normalized by calendar days, frequent pickup zones and routes,
average speed, IQR outlier flags, monetary components, and missingness by provider.
Location codes are analyzed as recorded; a geographical lookup is not required.

The notebook loads the complete file into memory; allow several GB of RAM for
monthly datasets. Plot sampling does not reduce the scope of quality checks.
Datasets and local environments are excluded from Git; notebook outputs are kept.

## Local environment (PowerShell)

```powershell
python -m venv .venv
.\.venv\Scripts\python -m pip install -r requirements.txt
.\.venv\Scripts\python -m jupyterlab
```

Use Python 3.14 to match the Docker environment.

## Docker (PowerShell)

Start Docker Desktop with Linux containers, then run from the project root:

```powershell
docker build -t nyc-taxi-eda .
docker run --rm -p 127.0.0.1:8888:8888 --mount "type=bind,source=$($PWD.Path),target=/workspace" nyc-taxi-eda
```

Open the localhost URL with the token printed by Jupyter. The mounted project
provides `Data/` and persists notebook changes. Datasets are not copied into the
image. Preserve folder-name capitalization when running on Linux.
