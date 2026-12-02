# Tomiris Bakyt: Data Science Portfolio

Website: **https://tomirissskk.github.io**

Statistics and Data Science student at SDU University (2024–2028). This repository holds my portfolio website and the code and data behind each project.

| Project | Methods | Notebook |
|---|---|---|
| Book prices on flip.kz, a Kazakhstani online bookstore (team project with Dana, Aizere and Lailya) | Web scraping, data cleaning, EDA, linear regression, random forest | [notebooks/SDS106_bookworm.ipynb](notebooks/SDS106_bookworm.ipynb) |
| What 10,000 books on LoveRead tell us about genres (team project, group Bookworm) | Web scraping, hypothesis tests, ARIMA, TF-IDF, neural network, Power BI | [notebooks/LoveRead_bookworm.ipynb](notebooks/LoveRead_bookworm.ipynb) |
| Predicting hourly air temperature in London | Linear regression, statsmodels, scikit-learn, API data | [notebooks/Bakyt_Tomiris_HW1.ipynb](notebooks/Bakyt_Tomiris_HW1.ipynb) |
| Which stray animals get back home? | Logistic regression, regularisation, classification metrics | [notebooks/HW2_Bakyt_Tomiris.ipynb](notebooks/HW2_Bakyt_Tomiris.ipynb) |

## Structure

```
index.html, style.css   website main page
projects/               one page per project
assets/                 key plots used on the website
notebooks/              Jupyter notebooks (run from top to bottom)
data/                   datasets used by the notebooks (compressed .csv.gz, pandas reads them directly)
```

## Running the notebooks

```
pip install -r requirements.txt
cd notebooks
jupyter notebook
```

The weather notebook downloads its data from the Open-Meteo API; the other two read files from `data/`.

## Data sources

- Weather: [Open-Meteo historical weather API](https://open-meteo.com/en/docs/historical-weather-api)
- Animal shelter: [OAS Animal Shelter Pathway](https://data.montgomerycountymd.gov/d/hsz7-ef2y), Montgomery County, Maryland
- Books: scraped from [flip.kz](https://www.flip.kz) and [loveread.ec](https://loveread.ec)

Contact: bakyttomiris2006@gmail.com · [LinkedIn](https://www.linkedin.com/in/tomiris-bakyt-bb7400416)
