# Exercise 5: Web Scraping Data

## Aim
To scrape structured data from a website and save it to a CSV file using UiPath.

## Algorithm
1. Start the workflow.
2. Open the target website (`https://books.toscrape.com/`) in a browser.
3. Use `Table Extraction` to extract Book Title and Price into `dtScrapedData`.
4. Save `dtScrapedData` to `ScrapedBooks.csv` using `Write CSV`.
5. Stop.

## Procedure
1. Create a project `Ex05_WebScraping`.
2. Open `https://books.toscrape.com/` in Chrome (with UiPath extension enabled).
3. Click **Table Extraction** on the ribbon and select repeating **Title** and **Price** elements.
4. Confirm the extracted DataTable variable is `dtScrapedData`.
5. Add a **Write CSV** activity:
   - File path: `"ScrapedBooks.csv"`
   - Write from: `dtScrapedData`
   - Include headers: Checked
6. Run the workflow and verify the CSV output.

## Output (`ScrapedBooks.csv`)
```csv
Title,Price
A Light in the Attic,£51.77
Tipping the Velvet,£53.74
Soumission,£50.10
Sharp Objects,£47.82
```

## Result
Thus, web scraping was performed successfully and the extracted data was saved into a CSV file.
