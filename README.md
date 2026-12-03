# PantherPlanner — US-09 prototype
A static assignment capture feature for the Scrum planning case study. Open `index.html` in a browser (or use `python -m http.server 8000` in this folder). Add an assignment title, valid date, and priority; the assignment appears and persists in browser localStorage. No backend, authentication, or other planned stories are implemented by this demo. Use synthetic test data only.

## Deployment
1. Create a public GitHub repository named `pantherplanner` with a README; default branch `main`.
2. In repository Settings → Pages, set Source to GitHub Actions.
3. Upload `index.html`, `style.css`, `app.js`, `test.cjs` to repository root and commit: `Implement US-09 assignment capture`.
4. Create `.github/workflows/pages.yml` in GitHub using the provided workflow file; commit. Alternatively push all extracted files with Git.
5. Open Actions → PantherPlanner CI and Pages; run workflow if necessary. After green test-and-package and deploy jobs, open the deployment URL in Settings → Pages.
6. Verify the app: enter a sample assignment, refresh the page, confirm it persists. Capture repository, commit, Actions run and live site screenshots.

## Local automated tests
`node --test test.cjs` (Node 22 recommended). Automated tests cover valid input, invalid title/date/priority, persistence, and failed writes. Browser UI checks and GitHub Actions deployment are separate evidence to be performed in your account.
