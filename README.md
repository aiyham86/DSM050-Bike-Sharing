# Capital Bikeshare in Washington, DC, 2011–2012

**DSM050 Data Visualisation, Coursework 1**

The [Jupyter notebook](Bike_Sharing_Analysis.ipynb) examines 731 days of bike rentals by casual and registered users. It compares working and non-working days, explores the relationship between temperature and daily rentals, and compares monthly medians in 2011 and 2012.

The notebook includes the data checks, calculations and charts. The [figures](figures/) folder contains the ten PNG files used in the report. The original [daily data](data/raw/day.csv) are included so the analysis can be run offline after installing the dependencies.

## Open the notebook

To view the saved results, open the notebook on GitHub. To rerun the analysis, download or clone the whole repository. Open PowerShell in the project folder and run the following commands using Python 3.15 and uv.

```powershell
uv venv --python 3.15 .venv
uv pip install --python .\.venv\Scripts\python.exe -r requirements.txt
.\.venv\Scripts\python.exe -m jupyterlab Bike_Sharing_Analysis.ipynb
```

Select the project environment if prompted, restart the kernel and run all cells in order. The notebook reads `data/raw/day.csv` and replaces the ten charts in `figures/`. The saved outputs were generated with Python 3.13.5. The analysis was also tested with Python 3.15.3 and the packages in [requirements.txt](requirements.txt).

## Data and attribution

- Fanaee-T, H. (2013). [Bike Sharing](https://doi.org/10.24432/C5W894). UCI Machine Learning Repository. Distributed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- Fanaee-T, H. and Gama, J. (2014). [Event labeling combining ensemble detectors and background knowledge](https://doi.org/10.1007/s13748-013-0040-3). *Progress in Artificial Intelligence*, 2, 113–127. Published online in 2013.

The [source archive](https://archive.ics.uci.edu/static/public/275/bike+sharing+dataset.zip) was retrieved on 28 December 2026. [day.csv](data/raw/day.csv) was extracted unchanged. Its SHA-256 checksum is `a6bcf826782d3c0fbfdcbeead17cd0884185a0dafe8ff10cd48a874ee7ba18be`. Preserve the original line endings when copying the file.

Each row covers one calendar day across the system. Counts represent rentals. An individual may rent a bike more than once. The notebook uses the recorded normalised temperature and checks calendar fields against the dates and holiday flag.
