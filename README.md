# 🚲 US Bike-Share Explorer

<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/overview-dark.svg">
  <img src="assets/overview-light.svg" width="480" alt="Weekday trips by hour, in three US cities. Weekday trips by hour. The two highest bars are 8 am and 5 pm. 900,000 trips, January to June 2017. 81% made by subscribers.">
</picture>
</p>

A small tool that answers questions about shared bikes in Chicago, New York City and Washington: when people ride, where, for how long, and who they are.

- **Problem:** The trip files are large and hard to read by hand.
- **What I did:** Built a question-and-answer tool in Python. You pick a city, a month and a day, and it shows the matching results.
- **Result:** Across 900,000 trips, weekday riding peaks at 8 am and 5 pm, so people mainly use the bikes to go to work and back. Subscribers make 81% of the trips.

**[Open the notebook](notebooks/bikeshare_data_explorer.ipynb)** · [Run it yourself](#how-to-run)

*Python, pandas · Udacity Data Analysis Nanodegree, 2022*

---

## Results in detail

| City | Busiest hour | Average trip | Trips by subscribers |
|---|---|---|---|
| Chicago | 5 pm | 15.6 minutes | 80% |
| New York City | 5 pm | 15.0 minutes | 90% |
| Washington | 8 am | 20.6 minutes | 74% |

Each file holds 300,000 trips from January to June 2017. On weekends the two peaks disappear and riding is highest around midday.

## What you can ask

| Question | Statistic |
|---|---|
| **When** do people ride? | Most common month, day of week and start hour |
| **Where** do they ride? | Most popular start station, end station and start → end combination |
| **How long** are trips? | Total and average trip duration |
| **Who** rides? | Subscribers vs customers. Gender and birth-year statistics where the city records them (not in Washington) |

The user can filter by **month**, **day**, **both** or **none**. Input is validated, and the raw data can be paged through on request.

## How it works

```mermaid
%%{init: {'theme':'base','flowchart':{'curve':'basis','htmlLabels':true},'themeVariables':{'fontFamily':'Segoe UI, Inter, Helvetica, Arial, sans-serif','fontSize':'14px','primaryColor':'#D7F2EE','primaryBorderColor':'#0A7D70','primaryTextColor':'#053B35','secondaryColor':'#E4E1FA','secondaryBorderColor':'#5A48C2','secondaryTextColor':'#2A1F72','tertiaryColor':'#FDF1D2','tertiaryBorderColor':'#C98A0B','tertiaryTextColor':'#5C3E00','lineColor':'#7A8BA0','clusterBkg':'#F4F7FB','clusterBorder':'#B8C4D6','edgeLabelBackground':'#FFFFFF','actorBkg':'#D7F2EE','actorBorder':'#0A7D70','actorTextColor':'#053B35','signalColor':'#5A6B80','noteBkgColor':'#FDF1D2','noteBorderColor':'#C98A0B','labelBoxBkgColor':'#E4E1FA','cScale0':'#0A7D70','cScale1':'#5A48C2','cScale2':'#E07A5F','cScale3':'#2C62A0','cScale4':'#C98A0B','cScale5':'#C2477D','cScale6':'#4C8A2B','cScale7':'#0E9AA7','cScaleLabel0':'#ffffff','cScaleLabel1':'#ffffff','cScaleLabel2':'#ffffff','cScaleLabel3':'#ffffff','cScaleLabel4':'#ffffff','cScaleLabel5':'#ffffff','cScaleLabel6':'#ffffff','cScaleLabel7':'#ffffff'}}}%%
flowchart LR
    A[get_filters<br/>city · month · day · filter type] --> B[load_data<br/>read city CSV, parse dates,<br/>apply month/day filter]
    B --> C[time_stats<br/>most common month,<br/>day, start hour]
    B --> D[station_stats<br/>popular start, end<br/>and start→end trip]
    B --> E[trip_duration_stats<br/>total and mean<br/>travel time]
    B --> F[user_stats<br/>user type, gender,<br/>birth-year stats]
    C & D & E & F --> G[view<br/>page through raw rows,<br/>5 at a time]
    G --> H{Restart?}
    H -->|yes| A
    classDef c0 fill:#D7F2EE,stroke:#0A7D70,stroke-width:1.5px,color:#053B35
    class A,H c0
    classDef c1 fill:#E4E1FA,stroke:#5A48C2,stroke-width:1.5px,color:#2A1F72
    class B c1
    classDef c2 fill:#FCE3DA,stroke:#E07A5F,stroke-width:1.5px,color:#6B2A17
    class C c2
    classDef c3 fill:#DCEBFB,stroke:#2C62A0,stroke-width:1.5px,color:#12345C
    class D c3
    classDef c4 fill:#FDF1D2,stroke:#C98A0B,stroke-width:1.5px,color:#5C3E00
    class E c4
    classDef c5 fill:#FBE0EC,stroke:#C2477D,stroke-width:1.5px,color:#5E1638
    class F c5
    classDef c6 fill:#E2F4D8,stroke:#4C8A2B,stroke-width:1.5px,color:#24451A
    class G c6
```

## Data

Trip data provided by **Motivate** for Chicago, New York City and Washington (first half of 2017). The course gave a cleaned sample of 300,000 trips per city. The files are too large for GitHub. The original trips are public: [Chicago](https://divvybikes.com/system-data), [New York City](https://citibikenyc.com/system-data) and [Washington](https://capitalbikeshare.com/system-data). Save them with the same column names as the notebook, and place `chicago.csv`, `new_york_city.csv` and `washington.csv` next to the notebook. Then update the paths in the loading cell.

## How to run

```bash
git clone https://github.com/nourhanshaaban233-hub/us-bikeshare-data-explorer.git
cd us-bikeshare-data-explorer
pip install pandas numpy jupyterlab
jupyter lab "notebooks/bikeshare_data_explorer.ipynb"
```


---

**Nourhan Aly El-Deweek** · [LinkedIn](https://www.linkedin.com/in/nourhan-aly-el-deweek-09853a221) · [More projects](https://github.com/nourhanshaaban233-hub)
