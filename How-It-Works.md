# How It Works

This project has two main components:

## 🥣 1. Web Scraping with BeautifulSoup

* Sends a GET request to Zillow using custom headers.

* Parses the HTML and extracts:

>  * Address

>  * Price

>  * Link

## 🧠 2. Google Form Automation with Selenium

* Opens your Google Form in Chrome.

* Automatically inputs each property’s:

>  * Address

>  * Price

>  * Link

Submits the form and repeats for all listings.

Once complete, your form responses can be viewed in a connected Google Spreadsheet for analysis.