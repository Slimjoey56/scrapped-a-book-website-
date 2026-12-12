# Book Store Scraper: Single-Page Prototype

**A quick prototype that scrapes the first page of books.toscrape.com, cleans the prices and ratings, and charts the results. It was the starting point for a larger scraper.**

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![BeautifulSoup](https://img.shields.io/badge/BeautifulSoup-4B8BBE) ![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white) ![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0)

## What it does

- Requests the catalogue's front page and parses the 20 book cards with BeautifulSoup
- Strips currency characters from prices and maps star-rating text (`"Three"`) to numbers
- Plots the price distribution, the average price by rating and stock availability
- Saves `books_data.csv`

## The full version

This prototype grew into **[Books to Scrape](https://github.com/Slimjoey56/Completed-Codveda-Task-1---Web-Scraping)**, which scrapes all 50 pages (1,000 books), adds a cleaning step and an exploratory analysis, and has a tested command-line pipeline.

## Run it

```bash
pip install -r requirements.txt
jupyter notebook main.ipynb
```

## Author

**Jehosaphat Brobbey Impiani**
[GitHub](https://github.com/Slimjoey56) · [LinkedIn](https://www.linkedin.com/in/jehosaphat-brobbey-impiani-9797b8252/)
