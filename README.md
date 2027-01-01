
# Conference Ticket Booking

A frontend web application for generating and booking conference tickets, built with vanilla HTML, CSS, and JavaScript.

## Repository Structure

- `index.html` — Page layout, form inputs, and ticket markup
- `styles.css` — Styling, layout, and responsive rules
- `script.js` — Form validation, avatar/file handling, and ticket generation logic
- `headimage.jpg` — Header/banner artwork
- `BK-3.jpg` — Background/ticket visual asset
- `cloudupload.png` / `cloudupload (1).png` — Upload UI reference/preview assets

## Getting Started

1. Clone or download the repository:
   ```bash
   git clone [https://github.com/Venkatesh-Web-dev01/Conference-ticket-generator.git](https://github.com/Venkatesh-Web-dev01/Conference-ticket-generator.git)


## Styling & CSS (`styles.css`)

The visual layer uses CSS custom properties (variables), backdrop blur, and responsive rules anchored to the repository assets:

- **Background & banner:** `BK-3.jpg` (full-viewport backdrop and ticket card texture) and `headimage.jpg` (header banner).
- **Upload dropzone:** `cloudupload.png` / `cloudupload (1).png` with dashed border states and drag-over feedback.
- **Responsive layout:** Switches the generated ticket card from a horizontal split to a stacked mobile layout below `540px`.

### CSS Source

```css
:root {
  --bg-overlay: rgba(12, 10, 28, 0.78);
  --card-bg: rgba(25, 22, 52, 0.82);
  --card-border: rgba(255, 255, 255, 0.14);
  --text-main: #f7f6ff;
  --text-muted: #b7b3d6;
  --accent: #f57463;
  --accent-hover: #e16050;
  --focus-ring: rgba(245, 116, 99, 0.45);
  --radius-md: 12px;
  --radius-lg: 18px;
}

body {
  margin: 0;
  min-height: 100vh;
  color: var(--text-main);
  background:
    linear-gradient(var(--bg-overlay), var(--bg-overlay)),
    url("./BK-3.jpg") center / cover no-repeat fixed;
}

.ticket-form {
  background: var(--card-bg);
  backdrop-filter: blur(12px);
  border: 1px solid var(--card-border);
  border-radius: var(--radius-lg);
}

.ticket-card.is-visible {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

@media (max-width: 540px) {
  .ticket-card.is-visible {
    flex-direction: column;
    align-items: flex-start;
  }
}
