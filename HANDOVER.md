# cv-pending — handover

This branch holds the source for the next publish. **It is not deployed.** The Pages
workflow (`.github/workflows/deploy.yml`) runs only on `push` to `main` (and manual
dispatch), so a push to this branch cannot reach the live site.

## What is here

`portfolio-source.zip` is the complete source of the site as of 18 Dec 2026, including
the changes that are not yet live:

- `src/pages/Cv.tsx` — the /cv page, plus its route in `src/App.tsx` and `/cv` in the
  prerender route list (`scripts/prerender.mjs`).
- `public/cv/gamal-ellithy-cv.pdf` — the CV PDF the page links to.
- `src/data/certificates.ts` — corrected wording:
  - NASA Space Apps result is "Participation with the team"; every mention of the
    Global Nomination stage is gone from the data (result, detail, certificate caption).
  - Delta Hackathon result is "Second place" (the word "tied" is gone).
  - "Led the Link Space team" is still there, pending the user's answer on whether he
    led it or was a member.

## How to publish it in one step, once the user approves

1. Unzip `portfolio-source.zip` into a working copy of the repository on `main`.
2. `npm install && npm run build` (Node 20+). The build runs
   `gen-static → tsc → vite build → preload-fonts → prerender`, and prerenders `/`, `/cv`
   and every `/projects/<slug>`.
3. Replace `site.zip` in the repository root with the contents of `dist/` zipped at the
   archive root (the workflow does `unzip -q site.zip -d public`, so `index.html` must be
   at the top level of the zip, not inside a folder).
4. Commit to `main`. The workflow deploys on that push; the Pages source is GitHub
   Actions, not a branch.
5. Verify from outside, not from the Actions badge: fetch `/` and `/cv/` and a project
   page for 200, confirm the new bundle hash is served and the previous one 404s, and
   confirm `/cv/gamal-ellithy-cv.pdf` returns 200 with `application/pdf`.

## The browser session

Publishing through the GitHub web UI needs a signed-in session on github.com. The saved
profile for config-h was signed in as of 18 Dec 2026, but a new agent must acquire its own
lease (`tools cloud_browser_scheduler acquire --config config-h --save-cookies`) and
re-check that it is signed in before uploading. There is no git credential or token
stored anywhere in the workspace, so `git push` from the sandbox will not work; the web
UI upload page is the route that has worked twice.

## Numbers at this state

CLS 0.0002–0.0003 on the home page, first-load JS 254 KB gzip (the CV page is a lazy
chunk), zero console errors, mobile clean, reduced motion clean.
