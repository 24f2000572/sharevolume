# SEC Company Share Data Viewer

This is a single-file, responsive web application built with HTML, CSS (Tailwind CSS CDN), and JavaScript. It fetches and displays the maximum and minimum common stock shares outstanding for a given company, based on data from the SEC EDGAR API.

## Features

- **Dynamic Data Fetching**: Retrieves company share data directly from the SEC EDGAR API.
- **CIK Parameter Support**: Load data for any 10-digit CIK by passing it as a URL parameter (e.g., `index.html?CIK=0001018724`).
- **Responsive Design**: Adapts to different screen sizes using Tailwind CSS.
- **Real-time Updates**: Updates the page content without a full reload when a new CIK is provided via the URL.
- **Data Filtering**: Filters data to show shares outstanding for fiscal years after 2020.

## How to Use

1.  **Save the file**: Save the `index.html` content to a file named `index.html`.
2.  **Open in Browser**: Open `index.html` in your web browser.

    By default, it will display data for **APA Corporation (CIK: 0001841666)**.

3.  **View Data for Other Companies**: To view data for a different company, append `?CIK=<your_10_digit_CIK>` to the URL in your browser's address bar and press Enter. For example:
    `file:///path/to/index.html?CIK=0001018724`

    The application will automatically fetch and display the new company's data.

## Technical Details

-   **HTML**: Provides the structure of the web page.
-   **Tailwind CSS**: Used for styling, included via CDN for simplicity and single-file deployment.
-   **JavaScript**: Handles data fetching, processing, and DOM manipulation.
    -   Fetches data from `https://data.sec.gov/api/xbrl/companyconcept/CIK<CIK>/dei/EntityCommonStockSharesOutstanding.json`.
    -   A CORS proxy (`https://api.allorigins.win/raw?url=`) is used to bypass potential browser CORS restrictions when fetching from the SEC API from the client-side, as directly setting `User-Agent` headers in client-side `fetch` requests is not permitted.
    -   Filters share data to include only entries where the fiscal year (`fy`) is greater than 2020 and the value (`val`) is a number.
    -   Calculates and displays the maximum and minimum `val` and their corresponding `fy`.

## Data Structure

The application internally processes data into a structure similar to:

```json
{
  "entityName": "APA Corporation",
  "max": {
    "val": 345000000,
    "fy": "2022"
  },
  "min": {
    "val": 300000000,
    "fy": "2021"
  }
}
```

## Development

No build tools are required. Simply open `index.html` in a web browser.
