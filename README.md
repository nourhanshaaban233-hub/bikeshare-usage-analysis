# 🚲 US Bike-Share Usage Explorer

An **interactive command-line analytics tool** in Python that lets a user explore bike-share trips in **Chicago, New York City and Washington, D.C.**: when people ride, where they start and end, how long trips last, and who the riders are.

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)
![Udacity](https://img.shields.io/badge/Udacity-Data%20Analysis%20Nanodegree-02B3E4)

---

## How it works

```mermaid
flowchart LR
    A[get_filters<br/>city · month · day · filter type] --> B[load_data<br/>read city CSV, parse dates,<br/>apply month/day filter]
    B --> C[time_stats<br/>most common month,<br/>day, start hour]
    B --> D[station_stats<br/>popular start, end<br/>and start→end trip]
    B --> E[trip_duration_stats<br/>total and mean<br/>travel time]
    B --> F[user_stats<br/>user type, gender,<br/>birth-year stats]
    C & D & E & F --> G[view<br/>page through raw rows,<br/>5 at a time]
    G --> H{Restart?}
    H -->|yes| A
```

## What it reports

| Question | Statistic |
|---|---|
| **When** do people ride? | Most common month, day of week and start hour |
| **Where** do they ride? | Most popular start station, end station and start → end combination |
| **How long** are trips? | Total and average trip duration |
| **Who** rides? | Subscribers vs customers. Gender and birth-year statistics where the city records them (not in Washington) |

The user can filter by **month**, **day**, **both** or **none**. Input is validated, and the raw data can be paged through on request.

## Data

Trip data provided by **Motivate** for Chicago, New York City and Washington (first half of 2017). The CSV files are too large for GitHub: [download the zipped data](https://drive.google.com/file/d/1Ubvu-GGapKUqXlmFNh6cjgYCthCkN1XP/view) and place `chicago.csv`, `new_york_city.csv` and `washington.csv` next to the notebook. Then update the paths in the loading cell.

## How to run

```bash
git clone https://github.com/nourhanshaaban233-hub/us-bikeshare-data-explorer.git
cd us-bikeshare-data-explorer
pip install pandas numpy jupyterlab
jupyter lab "notebooks/bikeshare_data_explorer.ipynb"
```

*Project from the Udacity Data Analysis Nanodegree (2022).*

---

**Nourhan Aly El-Deweek** · [LinkedIn](https://www.linkedin.com/in/nourhan-aly-el-deweek-09853a221)
