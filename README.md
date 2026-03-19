# Book Scraper (BooksToScrape)

A simple web scraping project that extracts book data (title and price) from books.toscrape.com using Python, Requests, and BeautifulSoup.

# Features (Current)

 - Fetches HTML content from the website

 - Parses data using BeautifulSoup

 - Extracts:

 - - Book titles

 - - Prices

 - Saves data into a CSV file

# Tech Stack

 - Python 3

 - requests

 - beautifulsoup4

 - csv

📂 Project Structure
bookScrape/
│
├── main.py
├── booksToScrape.csv
├── pyproject.toml
├── uv.lock
└── README.md

# How to Run
1. Install dependencies (using uv)
`uv sync`
2. Run the script
`uv run main.py`

# Sample Output
A Light in the Attic - £51.77
Tipping the Velvet - £53.74
...

CSV file:

Title,Price
A Light in the Attic,51.77
...

# Future Improvements

This project will be extended with:

## Pagination

 - Scrape all pages instead of just the first page

## More Data Extraction

 - Rating

 - Availability

 - Product links

## Data Cleaning

Convert price to numeric format

Standardize rating values

## Deeper Scraping

 - Visit individual book pages

 - Extract:

 - Description

 - Category

## Data Analysis

Use pandas for:

 - Price analysis

 - Rating distribution

 - Insights & trends

## Visualization

 - Charts using matplotlib/seaborn

# Goal

To build a complete data pipeline:

Web Scraping → Data Cleaning → Analysis → Insights

⚠️ Disclaimer

This project is for educational purposes only.
Always respect a website’s robots.txt and terms of service before scraping.

👨‍💻 Author

Siddharth Tanwar

Inspiration: CodeHead [video link](https://youtu.be/hHQlcnubuFI?si=AX44rKxPF1kq5byF)

# Code Explanation:
The code starts by fetching a webpage using `requests.get(url)`. That returns a `response` object, and printing `response.status_code` lets you quickly see whether the request succeeded (e.g., `200` for OK). The commented-out `print(response.text)` would have dumped the full HTML source, but it’s disabled to keep output manageable.

Next, the HTML body from the response is fed into `BeautifulSoup` with the `"html.parser"` backend. This builds a navigable parse tree. The code then locates all `<article>` elements with `class="product_pod"`—each one represents an individual book on the page—by calling `soup.find_all("article", class_="product_pod")`.

Inside the first loop, it iterates over the found book elements. For each book, it pulls the title from `book.h3.a["title"]` (the anchor’s `title` attribute) and the price from the `<p class="price_color">` element’s text. It prints each title-price pair in a readable format.

Finally, the code writes the same data into a CSV file. It opens `booksToScrape.csv` for writing with `newline=""` (to avoid blank lines on Windows) and `encoding="utf-8"` (to handle any non-ASCII characters). It creates a CSV writer, writes a header row `["Title", "Price"]`, then loops through the books again to write each title and price as a separate row in the CSV.