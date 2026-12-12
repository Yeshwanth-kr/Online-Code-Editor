# Online Code Editor

A lightweight, browser-based **HTML, CSS, and JavaScript** playground for writing, testing, and previewing front-end snippets in real time without any build tools or server setup.

**Live Demo:** [https://editor.yeshwanth.net](https://editor.yeshwanth.net)

---

## Features

- **Multi-Panel Web Playground:** Dedicated editors for **HTML**, **CSS**, and **JavaScript** paired with a live **Result** `<iframe>` preview.
- **Toggleable Split Workspace:** Show or hide individual language and output panels on demand to maximize screen space.
- **Debounced Live Updates & Manual Run:** Uses `jquery.ba-throttle-debounce` for smooth input handling alongside a dedicated **Run** trigger for instant execution.
- **Zero-Backend Execution:** Runs entirely in the browser sandbox with no external compiler APIs or server round-trips.
- **Responsive Layout:** Adapts cleanly across desktop, tablet, and mobile screens.

---

## Tech Stack

- **Core:** HTML5, CSS3, Vanilla JavaScript (ES6+)
- **Libraries:** jQuery (`v3.6.0`), `jquery.ba-throttle-debounce`
- **Deployment:** Vercel

---

## Project Structure

```text
├── src/
│   ├── jquery-3.6.0.min.js             # Bundled jQuery library
│   ├── jquery.ba-throttle-debounce.js  # Input throttling and debouncing utility
│   ├── script.js                       # Panel toggles and live iframe compilation logic
│   └── style.css                       # Responsive split-pane layout and editor styling
├── index.html                          # Main editor markup and SEO metadata
├── sitemap.xml                         # XML sitemap for search engine indexing
├── robots.txt                          # Crawler directives
├── LICENSE                             # MIT License
└── README.md                           # Project documentation
```

---

## Local Development

### Prerequisites

- A modern web browser (Chrome, Firefox, Edge, or Brave)
- Optional: VS Code **Live Server** extension

### Setup & Run

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/Yeshwanth-kr/Online-Code-Editor.git](https://github.com/Yeshwanth-kr/Online-Code-Editor.git)
   cd Online-Code-Editor
   ```

2. **Launch the editor:**
   Open `index.html` directly in your browser or start it via VS Code **Live Server**.

---

## Deployment

Hosted on **Vercel** at [https://editor.yeshwanth.net](https://editor.yeshwanth.net) with automatic deployments triggered on pushes to `main`.

---

## License

Distributed under the MIT License. See `LICENSE` for more information.

---

## Author

**V Yeshwanth Krishna**  
Portfolio: [https://yeshwanth.net](https://yeshwanth.net)  
GitHub: [@Yeshwanth-kr](https://github.com/Yeshwanth-kr)