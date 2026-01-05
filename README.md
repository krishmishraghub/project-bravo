# NEST Cluster Website Prototype

## What I Built
A responsive single-page website for NEST Cluster, IIT Guwahati featuring a header with navigation menu, about section, activities showcase with three event cards, and a footer. The design is clean, readable, and fully responsive for both desktop and mobile devices.

## Tools Used
- HTML5 for structure
- CSS3 for styling and responsive design (media queries)
- CSV file for data management (compatible with Excel/Google Sheets)

## Data Management Approach
To ensure data remains updated and consistent on the website, I would implement a simple workflow: maintain the CSV/Google Sheet as the single source of truth, and create a lightweight script (Python/Node.js) that periodically reads the sheet and updates the HTML content. Alternatively, for a more scalable solution, integrate Google Sheets API to dynamically fetch and render event data, ensuring real-time synchronization without manual HTML edits.

## One Improvement
If given more time, I would add a simple JavaScript function to dynamically load event data from the CSV/Google Sheet, eliminating the need for manual HTML updates and ensuring the website always reflects the latest information automatically.

