# Green Frames Nursery
Responsive React + Vite plant catalogue for Green Frames Nursery, Kadiyam.

## Features
- 41 suggested ornamental/greenery plants in 7 categories
- Search and category filters
- Quantity selection and multi-plant order list
- WhatsApp pre-filled enquiry to Ravi (+91 95333 25551)
- No customer login, price list, online payment or stock promises

## Run locally
Install Node.js LTS. Open this folder in VS Code, open Terminal and run:

```bash
npm install
npm run dev
```

Open the localhost URL Vite prints (usually http://localhost:5173).

## Before publishing
- Confirm the WhatsApp number in `src/main.jsx` (`WHATSAPP_NUMBER`).
- Confirm the suggested plant catalogue with Ravi. Plant list is an initial catalogue, not live stock data.
- If your GitHub repository name is not `green-frames-nursery`, change `base` in `vite.config.js` to `'/YOUR-REPO-NAME/'`.

## Free GitHub Pages deployment
1. Create a GitHub repository named `green-frames-nursery`.
2. Upload all project files and folders to the repository root (not inside an extra nested folder).
3. Open repository **Settings → Pages** and set **Source** to **GitHub Actions**.
4. Push/commit the files to the `main` branch.
5. Open **Actions** and wait for `Deploy to GitHub Pages` to complete successfully.
6. Site URL: `https://YOUR-GITHUB-USERNAME.github.io/green-frames-nursery/`.

## Order flow
Customer selects plants and quantities, clicks Continue to WhatsApp, then taps Send inside WhatsApp. Ravi receives the enquiry and guides the customer about current prices, availability, delivery options and other queries.

This is a static website: it does not save orders to a database. The customer must send the WhatsApp message for Ravi to receive it.


## Updated order presentation
The customer order review now uses a clear table with plant details, quantity controls, and total quantity. The WhatsApp enquiry message is formatted with a heading, numbered plant details, quantities, and totals for easier reading. WhatsApp messages are text-based, so the outgoing message uses a structured list rather than a true HTML table.

A private Ravi/Srinivas quotation dashboard with price entry and resend controls is a separate backend-enabled phase; it is not included in this static demo.
