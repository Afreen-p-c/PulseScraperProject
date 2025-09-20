# Pulse Coding Assignment: SaaS Review Scraper

## Objective
This project is a backend Python script to **scrape product reviews** for a given SaaS company from multiple sources (G2, Capterra, and TrustRadius) within a specified date range. The script outputs the reviews in a **JSON file** format.

---

## Features
- Scrapes reviews from:
  - **G2**
  - **Capterra**
  - **TrustRadius** (bonus source)
- Filters reviews based on **start and end dates**
- Saves reviews in a **structured JSON format**
- Each review includes:
  - `title`  
  - `review`  
  - `date`  
  - `source`  

---

## Requirements
- Python 3.x  
- Libraries:
  - `requests`
  - `beautifulsoup4`
  - `python-dateutil`

Install dependencies via pip:

```bash
pip install requests beautifulsoup4 python-dateutil

How to Run

The script is run from the terminal and accepts the following inputs:

Argument	Description
--company	Company slug or URL (e.g., zoom)
--start	Start date (YYYY-MM-DD)
--end	End date (YYYY-MM-DD)
--source	Review source: g2, capterra, or trustradius
--output	Name of output JSON file (default: reviews.json)

Example Commands

G2 Reviews:

python scraper.py --company zoom --start 2023-01-01 --end 2025-12-31 --source g2 --output zoom_g2.json


Capterra Reviews:

python scraper.py --company zoom --start 2023-01-01 --end 2025-12-31 --source capterra --output zoom_capterra.json


TrustRadius Reviews:

python scraper.py --company zoom --start 2023-01-01 --end 2025-12-31 --source trustrad

Output

The script generates a JSON file containing an array of reviews.

Each review includes:

title: Review title

review: Review text/content

date: Date of review (YYYY-MM-DD)

source: Website where review was scraped

Sample JSON:
[
  {
    "title": "Great software for meetings",
    "review": "Zoom is reliable and easy to use. Loved the video quality and simplicity.",
    "date": "2023-02-15",
    "source": "g2"
  },
  {
    "title": "Excellent for team collaboration",
    "review": "The platform is stable, and the features like screen sharing are very helpful.",
    "date": "2023-05-05",
    "source": "capterra"
  }
]


Notes

This is a backend project; there is no frontend interface.

To verify the script is working:

Run it in terminal with your desired inputs.

Open the generated JSON file to check the reviews.

If live scraping is blocked, the provided sample_reviews.json can be used as demonstration.

Author

Afreen Zeb
B.Tech in Computer Science, UEM Kolkata