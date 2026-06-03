# AcmeWidgetCorp Balance Sheet

A clean, responsive, and highly accessible financial balance sheet web page built using semantic HTML5 and custom CSS3. This project demonstrates how to structure complex financial data tables while keeping them fully usable for screen readers.

---

## 🚀 Features

* **Semantic Table Structure:** Utilizes `<table>`, `<caption>`, `<thead>`, `<tbody>`, `<tr>`, `th`, and `<td>` for machine-readable financial data.
* **A11y (Accessibility) Focused:** * Uses a strict `.sr-only` (Screen Reader Only) utility class to provide clear contextual data for non-visual users without cluttering the UI.
    * Implements `aria-hidden="true"` on decorative or redundant elements.
* **Sticky Timeline Header:** The year indicator (`#years`) stays fixed to the top of the container during scrolling for an effortless data-to-year comparison.
* **Modern CSS Layouts:** Uses CSS Flexbox for the document header layout and linear-gradient background tricks to separate line items neatly.

---

## 📂 Project Structure

```text
├── index.html   # Main structure containing Assets, Liabilities, and Net Worth tables
└── styles.css   # Custom presentation layer and screen reader utility classes
