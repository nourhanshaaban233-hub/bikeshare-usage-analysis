# 🚲 US Bike-Share Usage Explorer

An **interactive command-line analytics tool** in Python that lets a user explore bike-share trips in **Chicago, New York City and Washington, D.C.**: when people ride, where they start and end, how long trips last, and who the riders are.

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)
![Udacity](https://img.shields.io/badge/Udacity-Data%20Analysis%20Nanodegree-02B3E4)

---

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
