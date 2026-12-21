# Online Code Editor

A lightweight, zero-dependency, browser-based **HTML, CSS, and JavaScript** playground for writing, testing, and previewing front-end snippets in real time without any build tools or server setup.

**Live Demo:** [https://editor.yeshwanth.net](https://editor.yeshwanth.net)

![Online Code Editor Preview](og-preview.png)

---

## Features

- **Multi-Panel Web Playground:** Dedicated editors for **HTML**, **CSS**, and **JavaScript** paired with a live **Result** `<iframe>` preview.
- **Toggleable Split Workspace:** Show or hide individual language and output panels on demand to maximize screen space.
- **Live & Manual Execution:** Smooth client-side preview updates alongside a dedicated **Run** button for instant execution.
- **Zero-Backend Sandbox:** Runs completely in the browser with no external compiler APIs, build steps, or server round-trips.
- **SEO & Agent Ready:** Includes Open Graph/Twitter Card previews, JSON-LD structured data, `sitemap.xml`, `robots.txt`, `llms.txt`, and an ARD v0.91 manifest (`/.well-known/ard.json`).
- **Containerized & Automated:** Ships with a hardened `nginx:stable-alpine` Dockerfile, Trivy security scanning, Vercel CLI deployment, and Lighthouse CI checks.

---

## Tech Stack

- **Core:** HTML5, CSS3, Vanilla JavaScript (ES6+)
- **Library:** jQuery (`v3.6.0`)
- **Containerization:** Docker (`nginx:stable-alpine`) & Docker Compose
- **CI/CD & Security:** GitHub Actions, Trivy, Dependabot, Lighthouse CI
- **Hosting:** Vercel (`https://editor.yeshwanth.net`)

---

## Project Structure

```text
├── .github/
│   ├── workflows/
│   │   └── devops.yml                  # Validation, Docker build, Trivy scan, deploy & Lighthouse
│   └── dependabot.yml                  # Automated GitHub Actions & Docker updates
├── .well-known/
│   └── ard.json                        # Agentic Resource Discovery (ARD v0.91) manifest
├── src/
│   ├── jquery-3.6.0.min.js             # Bundled jQuery library
│   ├── script.js                       # Panel toggles and live iframe compilation logic
│   └── style.css                       # Responsive split-pane layout and editor styling
├── index.html                          # Main editor markup, SEO, OG, and JSON-LD metadata
├── favicon.ico                         # Multi-resolution site favicon (16/32/48px)
├── favicon-96x96.png                   # High-resolution PNG favicon
├── apple-touch-icon.png                # iOS home screen icon (180x180)
├── web-app-manifest-192x192.png        # Web app icon (192x192)
├── web-app-manifest-512x512.png        # Web app icon (512x512)
├── og-preview.png                      # Social preview banner (1200x630)
├── robots.txt                          # Crawler directives
├── sitemap.xml                         # XML sitemap for search engine indexing
├── llms.txt                            # Machine-readable summary for AI agents
├── vercel.json                         # Vercel routing and security headers
├── Dockerfile                          # Production Nginx container configuration
├── docker-compose.yml                  # Local container runner
├── .dockerignore                       # Docker build context exclusions
├── LICENSE                             # MIT License
└── README.md                           # Project documentation
```

---

## Local Development

### Option 1: Open Directly in Browser

No Node.js or build step is required.

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Yeshwanth-kr/Online-Code-Editor.git
   cd Online-Code-Editor
   ```

2. **Launch the editor:**
   Open `index.html` directly in your browser (Chrome, Firefox, Edge, or Brave) or serve it using the VS Code **Live Server** extension.

### Option 2: Run with Docker Compose

Test the exact production Nginx environment locally on port `8080`:

```bash
docker compose up --build -d
```

Then visit [http://localhost:8080](http://localhost:8080). To stop and remove the container:

```bash
docker compose down
```

---

## Deployment & CI/CD

Hosted on **Vercel** at [https://editor.yeshwanth.net](https://editor.yeshwanth.net).

Git-based auto-deployments are disabled in `vercel.json` so that deployments run strictly through the **GitHub Actions** pipeline (`.github/workflows/devops.yml`) on every push to `main`:

1. **Validate Static Site:** Verifies all required HTML, SEO, ARD, and icon assets exist.
2. **Docker Build & Trivy Scan:** Builds the production Nginx image and scans for `CRITICAL`/`HIGH` vulnerabilities.
3. **Deploy to Vercel:** Deploys to production via the Vercel CLI using repository secrets (`VERCEL_TOKEN`, `VERCEL_ORG_ID`, `VERCEL_PROJECT_ID`).
4. **Lighthouse Check:** Audits the live site at `https://editor.yeshwanth.net/` after deployment.

---

## License

Distributed under the MIT License. See `LICENSE` for more information.

---

## Author

**V Yeshwanth Krishna**  
Portfolio: [https://yeshwanth.net](https://yeshwanth.net)  
GitHub: [@Yeshwanth-kr](https://github.com/Yeshwanth-kr)