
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

