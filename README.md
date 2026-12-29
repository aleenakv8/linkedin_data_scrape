# LinkedIn Job Data Scraper

## Project Overview

This Python project uses Selenium and Chrome WebDriver to scrape publicly visible LinkedIn job search listings.

It extracts job titles and job URLs from LinkedIn's job search results and saves the collected information into a CSV file.

## Technologies Used

- Python
- Selenium
- Chrome WebDriver
- CSV
- OS module

## Key Features

- Opens LinkedIn job search pages using Chrome.
- Extracts job titles from search results.
- Collects job application links.
- Displays extracted job details in the terminal.
- Exports job listings to a CSV file.
- Checks Chrome and ChromeDriver version compatibility.

## Project Workflow

1. Configure Chrome and ChromeDriver paths.
2. Initialize Selenium WebDriver.
3. Open a LinkedIn job search URL.
4. Locate the job listing elements using XPath and CSS class names.
5. Extract job titles and job URLs.
6. Save the results in `jobs.csv`.
7. Close the browser session.

## Output

The project extracts two fields:

- Job Title
- Job Link

Example CSV structure:

| Job Title | Job Link |
|---|---|
| Marketing Manager | LinkedIn job URL |
| Marketing Specialist | LinkedIn job URL |

## Installation

Install Selenium:

```bash
pip install selenium
```

Make sure Chrome and a compatible ChromeDriver are installed.

## How to Run

1. Clone or download this repository.
2. Configure the Chrome and ChromeDriver paths.
3. Update the LinkedIn job search URL.
4. Run the Python script:

```bash
python filename.py
```

5. The extracted job listings are saved in `jobs.csv`.

## Learning Outcomes

- Browser automation using Selenium.
- Finding webpage elements using XPath and CSS selectors.
- Extracting information from HTML elements.
- Exporting data into CSV files.
- Managing Chrome WebDriver compatibility.

## Project Details

**Project Name:** LinkedIn Job Data Scraper  
**Category:** Python Automation / Web Scraping  
**Main Libraries:** Selenium, CSV, OS
