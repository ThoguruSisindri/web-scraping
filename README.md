Flipkart Product Review Scraper

A Python script to scrape product reviews from Flipkart and save them into a CSV file. This project uses requests, BeautifulSoup, and pandas to extract product details and reviews dynamically based on user input.

Features

Search for any product on Flipkart by name.

Extract the following details for each review:

Product name

Rating

Comment header

Comment body

Reviewer name

Reviewer location

Time of review

Save the scraped data into a CSV file for easy analysis.

Handles missing or incomplete data gracefully.

Technologies Used

Python 3.x

Requests: To send HTTP requests to Flipkart.

BeautifulSoup (bs4): To parse HTML content.

Pandas: To store and export data in CSV format.

Installation

Clone the repository:

git clone https://github.com/yourusername/flipkart-review-scraper.git
cd flipkart-review-scraper


Install required libraries:

pip install requests beautifulsoup4 pandas

Usage

Run the script:

python flipkart_scraper.py


Enter the product name you want to search for when prompted.

The script will scrape all available reviews and save them as:

<product_name>.csv

Example
Enter product name: iphone13


This will generate a CSV file named iphone13.csv containing all reviews with the following columns:

Search Product

Obtained Product

Rating

Comment Header

Comment Body

Reviewer

Location

Review_ago

Notes

Flipkart’s website structure may change, which can break the scraper. You may need to update the HTML tags in the script if scraping fails.

Make sure to respect Flipkart’s terms of service when scraping data.

License

This project is licensed under the MIT License – see the LICENSE
 file for details.
