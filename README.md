# Yelp B2B Leads Scraper Pipeline

A modular, production-ready QA and Automation script using Python and Playwright to extract B2B leads from Yelp search results. Built as a portfolio project to demonstrate automated browser lifecycle management, bot-evasion strategies, dynamic DOM wait patterns, and multi-page pagination handling.

---

## 🛠️ Tech Stack
- **Python 3.x**
- **Playwright (Sync API)**: Headless browser automation and event loop controls.
- **pandas**: Structured data loading, cleaning, and CSV serialization.

---

## 📐 Architecture & Browser Lifecycle
```mermaid
graph TD
    A[Start Pipeline] --> B[Launch Headless Chromium Browser]
    B --> C[Create Browser Context with User-Agent & Viewport]
    C --> D[Open Page & Navigate to Yelp Search URL]
    D --> E[Wait for Listing DOM elements to render]
    E --> F[Introduce random human delay 1-3s]
    F --> G[Extract Business Name, Rating, Reviews, Category, & URL]
    G --> H[Locate Next Page Button]
    H -- "Found & Page = 1" --> I[Click Next Page Button & Wait for Navigation]
    I --> E
    H -- "Not Found or Page = 2" --> J[Close Browser & Page Instances]
    J --> K[Convert all records to pandas DataFrame]
    K --> L[Export to yelp_b2b_leads.csv]
    L --> M[End Pipeline]
```

1. **Browser Lifecycle Management**: Launches Chromium headlessly, configuring a standard desktop viewport (`1280x800`) and a real user-agent string to mimic natural browser profiles.
2. **Dynamic Waiting & Mimicry**:
   - Explicitly waits for the search result containers (`div[data-testid="serp-ia-card"]` or item list rows) to load.
   - Employs randomized reading time delays (1 to 3 seconds) before parsing items to bypass automated request signatures.
3. **Robust Lead Parsing**: Gracefully parses fields without crashing if individual listings are missing phone contacts or ratings.
4. **Pagination Flow**: Automatically navigates from Page 1 to Page 2 by identifying and clicking the pagination "Next Page" arrow button, waiting for the navigation event, and collecting the second batch of leads.
5. **CSV Serialization**: Compiles data from both pages into a unified schema and exports it to `yelp_b2b_leads.csv` without DataFrame row indexes.

---

## 🚀 How to Run
1. **Install Python dependencies**:
   ```bash
   pip install playwright pandas
   ```
2. **Install Playwright browsers**:
   ```bash
   python -m playwright install chromium
   ```
3. **Run Scraper**:
   ```bash
   python scrape_yelp.py
   ```

---

## 📊 Dataset Preview Sample
| Business Name | Rating | Review Count | Business Category | Yelp Page URL |
| :--- | :--- | :--- | :--- | :--- |
| Magic Plumbing | 4.8 | 622 | Plumbing, Water Heater Installation | [Link](https://www.yelp.com/biz/magic-plumbing-san-francisco...) |
| SF Plumbing & Rooter | 4.7 | 94 | Plumbing, Drain Cleaning | [Link](https://www.yelp.com/biz/sf-plumbing-and-rooter...) |
