Book Market Analytics - Books to Scrape (Data Science 500)
==========================================================
Student: Vysan Chellan | Student number: 402111356 | Semester 2

Contents
  Book_Market_Analytics.ipynb        Full pipeline: scraping -> cleaning -> EDA -> linear regression -> conclusions (executed, with outputs)
  Book_Market_Analytics.html         Same notebook exported to HTML for easy viewing
  Book_Market_Analytics_Report.docx  Professional project report (also provided as PDF)
  Book_Market_Analytics_Report.pdf
  data/books_raw.csv                 Raw scraped dataset (1,000 books, values exactly as shown on the website)
  data/books_clean.csv               Final cleaned, analysis-ready dataset (1,000 books x 19 columns)
  figures/                           All figures produced by the notebook

To reproduce
  pip install requests beautifulsoup4 pandas numpy scikit-learn scipy statsmodels matplotlib seaborn
  Open the notebook and choose "Run All" (the live scrape of 1,000 product pages takes about 5 minutes).
