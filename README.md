# Business Law Tutor

A static multi-page educational website for a Business Law course.

## Files
- `index.html` — home/dashboard
- `study.html` — course study library
- `quiz.html` — interactive quiz with instant feedback
- `flashcards.html` — flip-style legal vocabulary cards
- `cases.html` — hypothetical case studies with revealable analysis
- `progress.html` — locally stored progress dashboard
- `styles.css` — visual design
- `app.js` — interactive functionality

## Run locally
Open `index.html` in a browser. For best results, use a local static server or VS Code Live Server.

## Deploy to Cloudflare Pages using Git integration
1. Create a GitHub repository named `business-law-tutor` (or use the repository required by your instructor).
2. Upload all files in this folder to the repository root. Make sure `index.html` is at the root, not inside an extra nested folder.
3. Sign in to Cloudflare and open **Workers & Pages**.
4. Choose **Create application** → **Pages** → **Connect to Git**.
5. Authorize GitHub and select your repository.
6. Configure the project:
   - Production branch: `main` (or your repository's default branch)
   - Framework preset: `None`
   - Build command: leave blank
   - Build output directory: `/` (repository root)
7. Select **Save and Deploy**.
8. After deployment, open the `*.pages.dev` URL and test every navigation link and interactive feature.
9. Submit the live Cloudflare Pages URL and GitHub repository URL in Canvas.

## Important
The quiz scores and progress use browser localStorage. This means progress is saved on the same browser/device and is not synced between devices or users. The content is introductory educational material, not legal advice. Confirm legal rules against your course materials and jurisdiction.
