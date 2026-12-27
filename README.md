# Data-Dashboard

An e-commerce admin dashboard called Shoppy, built with React, Tailwind CSS and Syncfusion charts.

**Live site:** https://kabeerchaturvedi.com/Data-Dashboard/

## Status

- **Working:** the Ecommerce overview (earnings, key figures and a revenue sparkline), the collapsible sidebar and the responsive top bar.
- **Not built yet:** the Orders, Employees, Customers, Calendar, Kanban, Editor, Color-Picker and chart pages, and the cart, chat, notification, profile and settings panels. Their menu entries open placeholders. Sample data for them is already in `admin-dashboard/src/data/dummy.js`.

All figures are sample data.

## Run it locally

You need Node.js 22. The app lives in the `admin-dashboard` folder.

```bash
cd admin-dashboard
npm install
npm start
```

It opens at http://localhost:3000/Data-Dashboard. `npm run build` writes the production files to `admin-dashboard/build`.

If you rename the repository or host the app elsewhere, change `homepage` in `admin-dashboard/package.json`. The router reads its base path from it.

## Deployment

Every push to `main` builds the site and publishes it to GitHub Pages through [`deploy.yml`](.github/workflows/deploy.yml). The repository's Pages source must be set to **GitHub Actions**.
