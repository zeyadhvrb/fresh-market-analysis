# Fresh Market Dashboard: Power BI built with HTML, CSS and JavaScript

Joint project with a friend.

A five-page sales dashboard for a grocery business, built in Power BI. Each page is a single DAX measure that returns a complete HTML page (HTML, CSS and JavaScript), shown inside a visual that can run scripts. There are no Power BI slicers and no external libraries: the charts, filters, drill-down and map are hand-written SVG and vanilla JavaScript.

![The landing page](screenshots/01-landing.png)

## Pages

Each page is one DAX measure in `Dashboard.pbix`.

| Page | What is on it |
| --- | --- |
| Landing page | Animated KPI cards (sales, orders, profit, margin, products), brand header, light and dark switch |
| Sales Overview | KPIs; sales by year with drill, by ship mode as a donut, top 5 products, top 10 customers |
| Customer Performance | Top-customer cards with generated SVG avatars, segment, city and country tags, orders, quantity, profit, a progress bar and a sparkline, country flag reveal, a Sales/Profit/Orders switch, pagination |
| Product Performance | Treemap, sales and profit combo chart, a Category > Sub-Category > Product decomposition tree, interactive city map |
| Category Performance | Profit waterfall, summary table, and a Category x Year matrix with expand and collapse, sortable columns, in-cell SVG icons, bars, rings and sparklines |

## Features

| Feature | How it works |
| --- | --- |
| JavaScript filter system | A slide-in filter panel with a blurred veil, multi-select chips for year, region and category, and staged filters: nothing changes until Apply is clicked. Active filters show as removable chips and a Reset clears everything. |
| Cross-filtering | Clicking a bar, slice, point, tile, node, map bubble or state filters the rest of the page. |
| Drill down and up | On the overview line chart: year to quarter to month. |
| Interactive vector map | US state outlines with city bubbles, state shading, zoom, pan and click to filter. The geography is embedded in the code, so it needs no internet connection. |
| Tooltips | Every chart element, card, table cell and icon has one. |
| Animation | Count-up numbers, growing bars, drawn lines, staggered card entrances and shine effects. |
| Light and dark mode | A pure CSS toggle over a shared set of theme variables. |
| Fixed 1280x720 stage | The layout scales to fit whatever size the visual is. |

## How it works

1. A DAX measure builds text variables from the model: dictionaries for years, regions and categories, and one compact row per order line, written as indexes plus sales and profit in cents.
2. The measure then returns a single HTML string with that page's CSS, markup and JavaScript, with the data embedded in it.
3. The visual renders the HTML. The JavaScript parses the embedded data, applies filters and selections in memory, and redraws the charts as SVG.

Because the data lives inside the page, interactions like staged filters, custom drill-down and the map work without any Power BI slicers.

## The data model

The report expects these tables and columns:

| Table | Columns used |
| --- | --- |
| `'Sales Fact'` | `Order ID`, `Total Sales`, `Total Profit`, `Quantity`, `Ship Mode` |
| `'Product Dim'` | `Category`, `Sub-Category`, `Product Name` |
| `'Customer Dim'` | `Customer Name`, `Region`, `City`, `State`, `Country`, `Segment` |
| `'Date Dim'` | `Order Date` |

The landing page also uses these measures:

```dax
T_Sales = SUM('Sales Fact'[Total Sales])
Total orders = DISTINCTCOUNT('Sales Fact'[Order ID])
Total Profit = SUM('Sales Fact'[Total Profit])
Profit Margin = DIVIDE([Total Profit], [T_Sales])
Total product with names = COUNTA('Product Dim'[Product Name])
```

All dimension tables are related to `'Sales Fact'`. If your tables or columns are named differently, the references are all at the top of each measure.

## How to open it

1. Open `Dashboard.pbix` in Power BI Desktop.
2. The five pages are already built, each with its HTML visual on the page. Use the page tabs at the bottom, and the Filters button and light/dark switch inside the visual.
3. The HTML visual is a custom visual that runs scripts. If you rebuild a page from scratch, the visual has to be one that executes JavaScript; the default HTML Content visual strips `<script>` tags.

Tip: turn off the visual header icons (Format visual, General, Header icons) so they do not overlap the filter buttons.

## Notes and limitations

- **Data size:** the whole dataset is embedded as text, one row per order line. That works well for a few thousand order lines; much larger data should be aggregated further before embedding.
- **Map locations:** the source data has no latitude or longitude, so the map uses a built-in list of the 1,800 largest US cities. Cities not in the list are placed near their state's centre and marked as an approximate location in the tooltip.
- **Drill levels:** drilling into a quarter or month changes the line chart only; it does not filter the other charts.
- **Fonts:** the pages use the system font stack, with no web fonts, so everything stays offline.

## Files

| File | What it is |
| --- | --- |
| `Dashboard.pbix` | the whole report: five pages, the model, the theme, the background image and the HTML visual |
| `screenshots/` | the pages as they look |

## Screenshots

| Sales Overview, light | Sales Overview, dark |
| --- | --- |
| ![Overview light](screenshots/02-overview-light.png) | ![Overview dark](screenshots/03-overview-dark.png) |

| Customer Performance | Product Performance |
| --- | --- |
| ![Customer Performance](screenshots/04-customer-performance.png) | ![Product Performance](screenshots/05-product-performance.png) |

![Category Performance](screenshots/06-category-performance.png)
