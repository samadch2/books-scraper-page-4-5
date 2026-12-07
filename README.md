# Books Scraper – Pages 4 & 5

## Project Overview
This is a Python web scraping project built with **Requests** and **BeautifulSoup** to extract book titles and prices from pages 4 and 5 of the Books to Scrape website.

The scraped data is collected and exported to a CSV file for easy viewing and further analysis.

## Features
- Scrapes book titles from pages 4 and 5
- Extracts book prices
- Collects data from 40 books
- Uses Python Requests to fetch web pages
- Uses BeautifulSoup to parse HTML
- Exports scraped data to a CSV file
- Includes CSV encoding support for readable data

## Technologies Used
- Python
- Requests
- BeautifulSoup
- CSV

## Website
[Books to Scrape](https://books.toscrape.com/)

## Project Output
The scraper collects the following information:

| Field | Description |
|---|---|
| Title | Book title |
| Price | Book price |

The extracted data is saved in:

## Project Screenshot

![Books Scraper Output](book5.png)

## Installation

Install the required Python libraries:

```bash
pip install requests beautifulsoup4
```

## How to Run

1. Clone or download this repository.
2. Install the required libraries.
3. Run the Python scraper:

```bash
python books_scraper.py
```

4. Open the generated CSV file to view the extracted data.

## Learning Objectives
This project demonstrates practical skills in:

- Web scraping with Python
- HTML parsing
- Extracting structured data
- Using loops for pagination
- Working with Python lists
- Exporting data to CSV

## Author
**Abdul Samad**  
Junior Python Web Scraping Developer | Data Extraction Specialist

## Disclaimer
This project is created for educational and portfolio purposes using the Books to Scrape practice website.
