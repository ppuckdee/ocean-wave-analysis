# Ocean Wave Data Analysis

I used Python to study ocean waves at Mooloolaba, a beach in Queensland, Australia.

The data comes from a buoy, which is a floating sensor in the ocean. It measured the waves every 30 minutes from January 2017 to June 2019.

## What I asked

1. Are waves bigger in some months than others?
2. Do bigger waves have more time between them?
3. Are the waves biggest when the water is warmest?

## What I found

> **The short version:** The best time to surf at Mooloolaba is February to April. The waves are at their biggest and the water is warm.

**1. Yes. Waves are biggest from February to April and smallest in July and August.** Waves in the big season are about 1.8 times as big.

![Average wave height by month](images/waves_by_month.png)

**2. No. Wave height and the time between waves are not linked.**

**3. Yes, mostly. The biggest waves come in the warmest months, and the smallest waves in the coldest.**

![Wave height and water temperature by month](images/waves_and_water_temperature.png)

**Bonus:** the tallest single wave was 7.9 m, in February 2019.

## How I cleaned the data

- The dates were written two different ways. I fixed them so every date reads correctly.
- Some readings were -99.9, which means a sensor failed. I removed those 85 rows.

## What is in this folder

- `ocean_wave_analysis.ipynb`: the notebook with the code, charts and notes
- `ocean_wave_analysis.html`: the same report as a web page
- `data/waves_raw.csv`: the original data
- `images/`: the charts shown on this page

## How to run it

1. Install the tools: `pip install -r requirements.txt`
2. Open `ocean_wave_analysis.ipynb` in VS Code or Google Colab.
3. Run every cell from top to bottom.

## Tools

Python, pandas, NumPy, matplotlib

## Data source

Queensland Government, Coastal Data System: Waves (Mooloolaba). I found it on Kaggle.
https://www.data.qld.gov.au/dataset/coastal-data-system-waves-mooloolaba
