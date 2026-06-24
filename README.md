[README__.md](https://github.com/user-attachments/files/29284310/README__.md)
# CodeAlpha Data Analytics Internship — Task 1: Web Scraping

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/)
![Python](https://img.shields.io/badge/Python-3.x-blue)
![BeautifulSoup](https://img.shields.io/badge/BeautifulSoup-bs4-yellow)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Cleaning-150458)

## 📌 Overview
This project covers **Task 1 (Web Scraping)** of the CodeAlpha Data Analytics Internship. The goal was to build a **custom dataset from scratch** by scraping a live website — going beyond a single-page sample to demonstrate real HTML navigation and data engineering skills.

**Target site:** [books.toscrape.com](https://books.toscrape.com) — an official scraping sandbox built specifically for practicing these skills, so the project stays fully legal and ethical while still requiring genuine multi-page, multi-level navigation.

## 🎯 Objective
- Extract data from a live website using `requests` + `BeautifulSoup`
- Handle real HTML structure and pagination/navigation across multiple pages
- Build a clean, analysis-ready custom dataset (CSV) from raw scraped HTML

## 🛠️ Tools & Libraries
| Tool | Purpose |
|---|---|
| `requests` | Fetching page HTML |
| `BeautifulSoup` (bs4) | Parsing HTML, extracting fields |
| `pandas` | Structuring and cleaning the dataset |
| `tqdm` | Progress tracking across ~1000+ requests |
| `matplotlib` / `seaborn` | Quick exploratory charts |

## 🔍 Approach
1. **Category discovery** — scraped the sidebar nav to get all ~50 book categories and their URLs
2. **Catalog scraping** — looped through every category, following the "next page" button until each category was fully exhausted (~1000 books total)
3. **Detail-page enrichment** — visited every individual book's product page to pull UPC, tax breakdown, exact stock count, and number of reviews (true multi-level navigation, not just a listing-page scrape)
4. **Data cleaning** — converted raw text (`"£51.77"`, `"In stock (3 available)"`) into proper numeric types
5. **Quick EDA** — average price by category, rating distribution, just enough to prove the dataset works

## 📊 Dataset
`books_dataset.csv` — **~1000 rows × 13 columns**

| Column | Description |
|---|---|
| `title` | Book title |
| `category` | Genre/category |
| `rating` | Star rating (1–5) |
| `price_gbp` | Display price (£) |
| `price_excl_tax` / `price_incl_tax` | Price before/after tax |
| `tax_gbp` | Tax amount |
| `stock_count` | Exact units available |
| `num_reviews` | Number of reviews |
| `upc` | Unique product code |
| `product_type` | Product type |
| `description` | Book description |
| `detail_url` | Source product page |

## 📁 Files
```
├── CodeAlpha_Task1_WebScraping.ipynb   # Full scraping + cleaning + EDA notebook
├── books_dataset.csv                   # Final custom dataset
└── README.md
```

## ▶️ How to Run
1. Open `CodeAlpha_Task1_WebScraping.ipynb` in Google Colab
2. Run all cells top to bottom (the detail-page enrichment step takes a few minutes — it's making ~1000 polite, rate-limited requests)
3. `books_dataset.csv` is generated at the end, ready for further EDA/visualization

## 🔗 Connect
- **GitHub:** [rohanrajkumar707910-hash](https://github.com/rohanrajkumar707910-hash)
- **LinkedIn:** *(add your post link here)*

---
*Part of my Data Analytics portfolio — CodeAlpha Internship series (Task 1: Web Scraping → Task 2: EDA → Task 3: Data Visualization)*
