# CatatOrder

A simple order, receipt and payment tracker for student sellers.

CatatOrder started as an entry for the ILMUcode Jom Bina hackathon. I missed the submission window, so instead I kept building it — first for my MPU3222 group assignment, then for myself. It is free, open source, and works entirely on your device.

<!-- TODO: add live link here once deployed -->
**Live link:** _https://catat-order.netlify.app/_

<!-- TODO: add a screenshot here -->
**Screenshot:** <img width="1300" height="760" alt="catatorder landing page" src="https://github.com/user-attachments/assets/640f7174-4a1e-423f-af85-579572e4a807" />



## Features

- Product list with prices (RM) — add and remove products
- New order form with tap-to-add tiles, +/− buttons and a type-any-number field for bulk orders
- Live order total, "Already paid" checkbox, and validation before saving
- Orders list with Paid/Unpaid tags, delete with undo, and a 30-day Recently deleted bin
- Plain-text receipt with Copy, Save as image, Save as PDF and Share (WhatsApp) options
- Payment proof attachments (photos and PDFs), compressed and stored on the device
- Dashboard with order count, total paid and total unpaid
- "What to prepare" summary of total quantities per product
- Copy all orders as tab-separated text for Excel or Google Sheets
- Backup download and safe restore (with a safety copy before restoring)
- Privacy notice, Terms, offline support and a service worker

## How to use it

**Locally:** just open `index.html` in any browser. Everything runs in the page.

**Deploy:** drag the whole folder (including `sw.js`) onto [app.netlify.com/drop](https://app.netlify.com/drop) for a free live link. No build step is needed.

## Backups

All data (orders, products and attachments) is stored in your browser — localStorage for the small data and IndexedDB for attachments. Nothing is uploaded anywhere, which also means a cleared browser is a wiped app: download a backup regularly from the Backup section and keep the file private (it contains customer names and payment photos, unencrypted).

## Privacy

Data stays on this device only. The app sends nothing to a server — no analytics, no tracking, no cookies. Anyone who can open the browser can see the orders, so keep your device locked.

## Accessibility

CatatOrder aims to meet WCAG 2.2 Level AA. If something is hard to use, please tell me at [GitHub issues/contact — placeholder] and I will try to fix it. See [ACCESSIBILITY.md](ACCESSIBILITY.md) for what was checked and known gaps.

## Credits

Built with ILMUcode. Font: Poppins, SIL Open Font License.

## License

[MIT](LICENSE) — Copyright (c) 2026 Fatin Shadi

---

Made by Fatin S. — [GitHub](https://github.com/fatinshadi) · [LinkedIn](https://www.linkedin.com/in/fatin-shadi)
