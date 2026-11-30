# FAIZ TECH — Digital Tools Hub

A static website designed for GitHub Pages. It does not require a backend or a database.

## Publish on GitHub Pages

1. Sign in to GitHub and open your repository.
2. Upload **all files inside this ZIP** (not the ZIP itself) to the repository root.
3. Commit the files to the `main` branch.
4. Open **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Select branch `main` and folder `/ (root)`, then click **Save**.
7. Wait for GitHub Pages to publish the site. The URL appears in Settings → Pages.

Use a public repository for the standard free GitHub Pages plan. GitHub Pages is static hosting; it does not run Node.js, backend code, or a database.

## Admin / site management

The site owner manages the website by signing in to GitHub and editing files in the repository. There is deliberately no fake admin login inside the public website. Repository access is the real admin permission.

## Important limitations

- Language, theme, color and quick notes are saved in the visitor's own browser (`localStorage`); they do not sync between devices.
- This site does not collect visitor identities, login times, or central visitor records.
- The QR generator loads a small third-party library from a CDN and needs internet.
- GitHub Pages is static hosting and has usage/eligibility terms. Check GitHub's current Pages terms before using it for a commercial business website.
- Never put passwords, API keys, or private information in this repository.

## Files

- `index.html` — website structure
- `style.css` — design and responsive layout
- `app.js` — tools, language switching, settings and interactions
