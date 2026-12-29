# Project portfolio

A static gallery of two academic team projects. Each case separates individual work from team deliverables.

- [Kingdom Hospital](docs/icss.html) covers an IT support proposal.
- [Hospital Data Analysis](docs/analytics.html) covers a synthetic dataset and a Power BI report.

## Preview and maintain

Open `docs/index.html` locally. No build, JavaScript, remote fonts, analytics or package installation is required. The shared stylesheet is `docs/style.css`. Images and project briefs live under `docs/assets/`.

To add a project, duplicate a detail HTML file with a unique lowercase filename. Update the title, navigation, overview, contribution, methods, gallery and downloads. Copy a card in `index.html`, change the destination and use an approved local thumbnail. Keep image dimensions accurate, write accessible captions, and use relative paths for every local resource. Test keyboard focus, zoom and narrow screens.

## Publishing

Use [GitHub Pages branch publishing](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site) from main and /docs. Keep .nojekyll. Enable [Enforce HTTPS](https://docs.github.com/en/pages/getting-started-with-github-pages/securing-your-github-pages-site-with-https). Restrict repository writes to the owner and review the Pages deployment environment. There are no custom workflows.

Before every release, check the entire repository and history for private information. Confirm team permissions, remove hidden links and metadata, and test each destination while signed out. Keep source workbooks and original submissions out of version control.
