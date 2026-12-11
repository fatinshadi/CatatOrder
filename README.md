# CatatOrder

A simple order, receipt and payment tracker for student sellers.

CatatOrder started as an entry for the ILMUcode Jom Bina hackathon. I missed the submission window, so instead I kept building it — first for my MPU3222 group assignment, then for myself. It is free, open source, and works entirely on your device.

**Live link:** [catat-order.netlify.app](https://catat-order.netlify.app/)

**Screenshot:**

<img width="1300" height="760" alt="CatatOrder landing page" src="https://github.com/user-attachments/assets/640f7174-4a1e-423f-af85-579572e4a807" />

## Features

- Five simple tabs: Today, Sell, Orders, Money and More
- Four languages: English, Bahasa Melayu, Chinese and Tamil
- Tap-to-add product tiles with a type-any-number field for bulk orders, plus a bottom bar that always shows the running total
- Orders list with search, Paid/Unpaid filters, delete with undo and a 30-day Recently deleted bin
- Receipts as text, image or PDF, and sharing to WhatsApp, in the language you choose
- Payment proof attachments (photos and PDFs), compressed and kept on the device
- Expenses, financial summary and a "What to prepare" list
- Advanced EOQ calculator with reorder-point guidance for stock planning
- Copy all records as tab-separated text for Excel or Google Sheets
- Backup download and safe restore (with a safety copy before restoring)
- Accessibility menu (reduce motion, larger text, high contrast, dark mode)
- Responsive and works on phones, tablets and desktop browsers
- Works offline, with a small on-device helper that answers questions about your sales

## How to use it

**Locally:** just open `index.html` in any browser. Everything runs in the page.

**Deploy:** drag the whole folder (including `sw.js`) onto [app.netlify.com/drop](https://app.netlify.com/drop) for a free live link. No build step is needed.

## EOQ calculator

The advanced EOQ calculator estimates the most economical order size using `EOQ = √(2DS ÷ H)`, where `D` is demand, `S` is the cost of placing an order, and `H` is annual holding cost per unit. It also provides reorder-point guidance using expected sales during the supplier lead time and a safety buffer.

## Backups

All data (orders, products and attachments) is stored in your browser — localStorage for the small data and IndexedDB for attachments. Nothing is uploaded anywhere, which also means a cleared browser is a wiped app: download a backup regularly from the Backup section and keep the file private (it contains customer names and payment photos, unencrypted).

## Privacy

Data stays on this device only and is not synced automatically between devices. The app sends nothing to a server — no analytics, no tracking, no cookies. The only outside request is the Poppins font from Google Fonts. Anyone who can open the browser can see the orders, so keep your device locked.

## Accessibility

CatatOrder aims to meet WCAG 2.2 Level AA. If something is hard to use, please report it in the [GitHub issues](https://github.com/fatinshadi/CatatOrder/issues). See [ACCESSIBILITY.md](ACCESSIBILITY.md) for what was checked and known gaps.

## Recent updates

- Added the five-tab navigation and multilingual interface
- Added expenses, financial summaries, stock preparation guidance and the EOQ calculator
- Added receipt export options, payment-proof attachments and safer backup restore
- Improved keyboard navigation, focus visibility, reduced-motion support and display preferences

## Credits

Built with ILMUcode. Font: Poppins, SIL Open Font License.

## License

[MIT](LICENSE) — Copyright (c) 2026 Fatin Shadi

---

Made by Fatin S. — [GitHub](https://github.com/fatinshadi) · [LinkedIn](https://www.linkedin.com/in/fatin-shadi)
