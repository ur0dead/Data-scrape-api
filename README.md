# Data-scrape-api

# 🧠 Website Data Automation API

A Python-based project built for a client to **scrape and deliver structured data from a specific website** through a REST API.  
The system also handles **image CAPTCHAs** on the source site using **KerasOCR** for automatic recognition and submission.

---

## 🚀 Overview

This project automates the process of:
1. Accessing a target website that requires login and CAPTCHA verification.
2. Extracting required structured data.
3. Cleaning and formatting the data.
4. Providing the data to another internal system via a REST API built with **Flask**.

---

## 🧩 Tech Stack

| Component | Technology |
|------------|-------------|
| Language | Python |
| Scraping | Requests, BeautifulSoup |
| OCR | KerasOCR |
| API Framework | FlaskAPI |
| Data Format | JSON |
| Utilities | Logging, dotenv |

---

## ⚙️ How It Works

1. **Scraper Module**
   - Connects to a specific website using session-based requests.
   - Captures CAPTCHA images when prompted.
   - Uses **KerasOCR** to recognize CAPTCHA text automatically.
   - Submits the recognized text to proceed with the scraping process.
   - Extracts and structures the required data into JSON.

2. **API Module**
   - Built using **Flask** to expose endpoints that return the scraped data.
   - Example Endpoint:


