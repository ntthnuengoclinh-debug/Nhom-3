# Nhom 3 - Public Bike Sharing

This project studies the UCI Bike Sharing Dataset and how weather and the type of day relate to bike rentals.

## Research questions

1. How does the weather affect the number of bike rentals?
2. How is a working day different from a day off?

## Data source and permission

- Dataset: [UCI Bike Sharing Dataset](https://archive.ics.uci.edu/dataset/275/bike+sharing+dataset)
- Permission and repository reference: [UCI Machine Learning Repository source](https://github.com/uci-ml-repo/ucimlrepo/tree/main/src)
- Download date: **Pending.** The dataset has not been downloaded in this repository yet. Record the date here when the group downloads it.

Keep the original downloaded files unchanged in `data/raw/`. Record any cleaning or transformations in the analysis notebook so the results can be reproduced.

## Main result (3 sentences)

The repository currently contains only this README, so no analysis has been run and there are no measured findings to report yet. The planned analysis will compare rental counts across weather conditions and between working days and days off. Add the verified findings here in three sentences after the notebooks have been run.

## Run from the beginning

The project is not yet runnable end-to-end because it does not contain the dataset, notebooks, scripts, or dependency file. Once the group adds the analysis notebook, reproduce the work from a clean checkout:

1. Download the dataset from the UCI link above, extract it into `data/raw/`, and record the download date in this README.
2. Install the Python packages required by the notebook (the project should add a `requirements.txt` with the exact versions used).
3. From the repository root, start Jupyter with `jupyter lab` and run the notebook(s) in `notebooks/` from top to bottom.
4. Confirm the notebook reads only from `data/raw/` and recreates the reported tables, figures, and conclusions.

## Team responsibilities

| Member | Responsibility |
|---|---|
| Nguyễn Thị Ngọc Linh (leader) | Obtain and organize the data; create and maintain the analysis notebooks (`.ipynb`); ensure the notebook runs from beginning to end. |
| Lê Nhật My | Analyze the relationship between weather and rental counts; document the method and findings. |
| Chu Thanh Thuy | Compare working days with days off; document the method and findings. |
| Nguyễn Như Hòa | Create and review visualizations; check that charts have clear labels and support the conclusions. |
| Vũ Tiến Nam | Integrate the report and README, verify reproducibility, and coordinate peer review and AI-use disclosure. |

## AI use

AI tools may be used to explain Python or statistical concepts, help debug notebook errors, and improve wording. Group members must verify AI-suggested code and claims against the dataset, independently check calculations, and disclose material AI assistance in the report; AI output is not evidence and must not be presented as a measured result without verification.
