# SupportHub

A bilingual customer service toolkit built with plain HTML, CSS and JavaScript. No installation, external libraries, paid APIs or backend required.

## Features

- Dashboard with actual local counts and KPI results.
- 24 original English and Arabic response templates. Search by text, language or category.
- Response builder with editable wording, optional name and reference placeholders, live preview and copying.
- Save, edit, search and delete reusable replies. Data is kept in browser local storage.
- Seven KPI calculators: CSAT, DSAT, FCR, QA, AHT, CPH and utilization.
- Responsive layout and persistent dark/light mode.

## Run on your computer

Extract the downloaded ZIP. Keep index.html, style.css and app.js together.
Double-click index.html to open it. If browser clipboard or local storage restrictions apply on local files, use the deployed HTTPS site instead.

## Publish for free using GitHub Pages

1. Sign into GitHub and open https://github.com/Ezoz-15/customer-support-toolkit.
2. On the Code tab, select Add file > Upload files. If the repository is empty, use the **uploading an existing file** link instead.
3. Drag the extracted files (index.html, style.css, app.js, README.md) into the upload area. Do not upload the ZIP itself or the enclosing folder. Keep existing LICENSE if you already created one.
4. Enter a commit message such as "Add SupportHub v1" and commit the changes to the default branch (usually main).
5. Go to Settings > Pages. Under Build and deployment choose Deploy from a branch. Select main (or your actual default branch), /(root), then Save.
6. Wait for the deployment to finish. Check Settings > Pages for the live URL. For the repository above, the expected URL is https://ezoz-15.github.io/customer-support-toolkit/ after publishing.
7. Open your live URL and test the app. To update later, upload replacement source files and commit again.

Official guide: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## How the code works

- index.html: the structure and navigation.
- style.css: colors, themes, layouts and mobile responsiveness.
- app.js: template content, editing, storage and calculations. Change the pairs array to add or edit bilingual templates. The metrics array defines the calculators.

## Important notes

This is a static website, not a chatbot or ticket management system. The builder is template-based, not generative AI. No account, analytics, database or external network calls are included. Saved replies, theme and KPI inputs are local to your browser and can be cleared if browser data is deleted. Use generic placeholders instead of real customer names, order numbers or private company information. The builder saves the reusable text, not its optional name/reference field values.

KPI formulas are generic; use your employer's official definitions for compensation or performance evaluation. FCR here is a resolution rate (higher is better), not a repeat-contact rate (lower is better). AHT input is in minutes and includes all applicable handling time. CSAT and DSAT use survey counts, not total customer contacts.

Review responses against your company's actual policies before sending.

## License

If your repository already has an MIT License, keep it.
