# Hierarchical Sales Data Visualization

This project visualizes hierarchical product-category sales data using a zoomable Sunburst diagram built with D3.js.

## Features

-   **Interactive Sunburst Chart:** Visualizes sales data across multiple categories (e.g., Global Sales > Electronics > Computers > Laptops).
-   **Zoomable Interface:** Click on any arc (category) to zoom in and see its sub-categories in detail. Click the center circle to zoom out.
-   **Tooltips:** Hover over any section to see the specific category name and its sales value.
-   **Dynamic Data:**
    -   **Randomize Data:** Updates the chart with random sales figures to demonstrate dynamic transitions.
    -   **Reset Data:** Restores the original dataset.

## Project Structure

-   `index.html`: The main entry point containing the HTML structure.
-   `style.css`: Styles for the layout, chart, tooltips, and buttons.
-   `script.js`: The JavaScript logic using D3.js for rendering and interactivity.
-   `hierarchy_data.json`: The JSON dataset representing the sales hierarchy.

## How to Run

Due to browser security restrictions (CORS) regarding loading local files via JavaScript (specifically `d3.json`), you cannot simply open `index.html` directly in your browser. You need to serve the files using a local web server.

### Option 1: Using Python (Recommended)

If you have Python installed, open your terminal/command prompt, navigate to this project's directory, and run:

**For Python 3:**
```bash
python -m http.server 8000
```

**For Python 2:**
```bash
python -m SimpleHTTPServer 8000
```

Then, open your web browser and go to: `http://localhost:8000`

### Option 2: Using VS Code Live Server

If you use Visual Studio Code:
1.  Install the "Live Server" extension.
2.  Open the `index.html` file.
3.  Right-click and select "Open with Live Server".

## User Guide

1.  **Exploring:** The chart starts at the top level ("Global Sales").
2.  **Zooming In:** Click on any colored arc to zoom into that specific category. The chart will redraw with that category as the new center.
3.  **Zooming Out:** Click the white center circle to zoom back up one level.
4.  **Details:** Hover your mouse over any arc to see a tooltip with the exact sales numbers.
5.  **Simulating Data Changes:** Click the "Randomize Data" button to simulate a database update. The chart will animate to reflect the new values. Click "Reset Data" to return to the initial state.
