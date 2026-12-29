# Asmita Paygude — portfolio redesign
Static, GitHub Pages–ready portfolio. No Node modules, build process, paid tools, external fonts, server or API keys are required.

## Preview on Windows
1. Extract the ZIP.
2. Open the extracted folder in PowerShell (it contains index.html).
3. Run `py -m http.server 8000`, then open http://localhost:8000 in your browser.
   You can also double-click index.html; browser restrictions may prevent the clipboard action in file mode.

## Publish to the existing GitHub Pages URL
The original repo could not be cloned, so this is a standalone replacement built using the supplied portfolio text and project files. It has not been pushed online. Preserve previous source files and deployment settings.

1. On your computer, open your existing asmita-portfolio repository (or clone it using Git).
2. Check the Git status. Commit or back up existing uncommitted changes first. Make a backup branch, then return to the current branch:
   ```powershell
   git status
   git branch portfolio-before-redesign
   ```
3. Check GitHub > repository > Settings > Pages. Determine whether the published source is the root of main, /docs, or a workflow. Copy **index.html, styles.css, app.js, .nojekyll and assets/** from this package into the published source directory. Keep other files until you have checked whether they are needed. If a build workflow is configured, adapt the deployment to serve this static folder, or use your existing Antigravity workflow.
4. Preview locally and confirm the project URLs, contact email, and resume chooser. In particular, verify the exact repository names for AirStream, AirCast, DocuMind and ResolveAI.
5. From your existing repo:
   ```powershell
   git status
   git add index.html styles.css app.js assets .nojekyll
   git commit -m "Redesign portfolio and add software, data and AI projects"
   git push
   ```
   If the Pages source is /docs, stage the corresponding files in docs instead. Don't force push or replace the repository history.
6. Check the Actions tab, then open https://asmitav9.github.io/asmita-portfolio/ and hard-refresh.

## Content and privacy
- Seven new projects are featured, with additional live/client and educational work. Older work is retained in a collapsible section. Selected historical dashboard descriptions are retained; older images and original source were unavailable.
- Actual project charts and screenshots from the supplied project packages are labeled. Workflow diagrams are illustrations, not fabricated screenshots.
- Seven existing resumes are included as public copies with the phone number removed. Original resumes are unchanged. Review these copies and other public details before publishing.
- AirStream screenshot and GrowthLens charts use synthetic data. AirCast example evaluation image is from the project documentation; the text references the later local model run with its persistence-baseline caveat.
- Hospital ER record count is not stated because existing portfolio and resume counts differ. Confirm it before adding a numeric claim.
- All contact links and project URLs use supplied profile information or intended repository names; external links have not been independently verified.

## Tests performed
- JavaScript syntax checked using Node.
- Project search, filters, case-study dialog, empty-state reset, theme persistence handler, mobile menu handler, PDF chooser and clipboard handler exercised using a minimal simulated DOM. Not a full visual browser test.
- Internal HTML anchors, assets and project image references checked.
- Seven PDF files checked for two pages each and removal of the phone number.
- Full visual/browser layout could not be verified because the environment lacked a functioning browser executable. Preview on your computer before publishing.
