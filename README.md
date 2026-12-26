# Alibi Shokputov - Academic Website

Personal academic website for the 2026–2027 job market.
Deployed via **GitHub Pages** from the repository root.

## Live URL

`https://alibishokputov.github.io/`

(Replace `alibishokputov` with your actual GitHub username if different.)

---

## How to enable GitHub Pages

1. Push this repository to GitHub (name it `alibishokputov.github.io` for a user-root URL, or any other name for a project URL like `alibishokputov.github.io/repo-name`).
2. Go to **Settings → Pages** in the GitHub repository.
3. Under **Source**, select **Deploy from a branch**.
4. Choose **main** (or `master`) branch, **/ (root)** folder. Click **Save**.
5. GitHub will build and publish within ~60 seconds. The URL is shown at the top of the Pages settings screen.

---

## File structure

```
/
├── index.html              # Home: bio, current roles, dissertation, news
├── research.html           # Dissertation, papers, reports, applied work, presentations
├── teaching.html           # Courses
├── cv.html                 # Education, awards, references, embedded CV + download
├── styles.css              # All styles
├── CV_Alibi_Shokputov.pdf  # CV (linked from Home and CV pages)
├── References_Alibi_Shokputov.pdf  # Referee contact sheet (linked from Home and CV pages)
├── photos/alibi-shokputov.jpeg
└── README.md
```

---

## Editing content

Each page is plain HTML. The header and footer are repeated in all four files, so edit nav or contact links in each.

### Update the CV PDF

Replace `CV_Alibi_Shokputov.pdf` with the new file (keep the same filename), then commit and push. The download button and inline viewer will automatically use the new file. Then update the matching text on the pages: education and awards in `cv.html`, papers and projects in `research.html`, courses in `teaching.html` and the dissertation title in both `index.html` and `research.html`.

### Add a new publication

Open `research.html`, find the relevant `<ol class="cites">`, and add a new `<li>` with the citation. Bold your name with `<strong>Shokputov, A.</strong>`.

---

## Local preview

Open `index.html` directly in a browser, or run a local server:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

The PDF embed requires a server (browsers block inline PDF from `file://` on some systems).

---

## Technical notes

- No framework, no build step, no dependencies. Text uses the visitor's system sans-serif font, so nothing is loaded from a CDN.
- Responsive: tested at 375 px (mobile), 768 px (tablet), 1200 px (desktop).
- Accessible: semantic HTML5 landmarks, ARIA labels on interactive elements, sufficient color contrast (accent `#1d4e89` on white passes WCAG AA).
- SEO: `<title>`, `<meta name="description">` and Open Graph tags are set in `<head>`. Update the `og:url` value in `index.html` once you know the final GitHub Pages URL.
