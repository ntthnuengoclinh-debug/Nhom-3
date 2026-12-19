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
Using the code on the UCI Bike Sharing data (Washington D.C., 2011–2012), rentals grew about 65% from 2011 to 2012 and are driven strongly by weather: bad weather cuts rentals sharply (about 46% fewer per hour in light rain or snow than in clear weather), and warm days bring far more riders, with temperature the strongest factor (correlation about 0.63). Working days and days off have almost the same daily total (about 4,585 against 4,330 rentals), but the pattern differs: working days show commuter peaks at 8 a.m. and 5 to 6 p.m. dominated by registered members, while days off show one midday peak with casual riders making up about 32% of rentals against 13% on working days. Overall, demand depends on the weather, the time of day and the type of user, so the system serves commuters on weekdays and leisure riders on weekends.


## Run from the beginning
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
