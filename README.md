# CF Industries - Common Stock Shares Outstanding Viewer

This is a single-page responsive web application built with HTML and Tailwind CSS. It fetches and displays the maximum and minimum values of "Entity Common Stock Shares Outstanding" for a specified company from the SEC EDGAR API. The data displayed is filtered for fiscal years (FY) greater than 2020.

## Features

- **Dynamic Data Fetching**: Retrieves financial data directly from the SEC EDGAR API.
- **Responsive Design**: Adapts to various screen sizes using Tailwind CSS.
- **Client-side Rendering**: Updates the page content without a full reload based on URL parameters.
- **Max/Min Analysis**: Clearly highlights the highest and lowest reported shares outstanding within the specified filter.

## How to Use

1.  **Open `index.html`**: Simply open the `index.html` file in your web browser. By default, it will load data for **CF Industries (CIK: 0001324404)**.

2.  **View Data for Other Companies**: To view data for a different company, append a `CIK` query parameter to the URL in your browser's address bar. The CIK (Central Index Key) is a 10-digit identifier for entities filing with the SEC.

    **Example:**
    To view data for Apple Inc. (CIK: 0000320193), you would use a URL similar to this:
    `file:///path/to/your/index.html?CIK=0000320193`
    (Replace `/path/to/your/` with the actual path to where you saved `index.html`).

    The application will automatically fetch and display the relevant data for the specified CIK.

## Data Source

All financial data is sourced from the U.S. Securities and Exchange Commission (SEC) EDGAR API.
Specifically, it queries the `dei/EntityCommonStockSharesOutstanding.json` endpoint for the given CIK.

## Development Notes

-   **User-Agent**: The SEC requests that API requests include a descriptive `User-Agent`. While this is handled automatically by the browser for client-side `fetch` requests, a server-side proxy would be recommended for production environments to ensure proper `User-Agent` handling and potentially bypass browser-specific CORS restrictions or rate limits.
-   **Proxy Usage**: If you encounter CORS issues, you might need to run this page through a local proxy or use a public CORS proxy service (e.g., `https://api.allorigins.win/raw?url=`) in front of the SEC API endpoint. The provided JavaScript code assumes direct access is allowed.