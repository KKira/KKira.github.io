# Backlog

Numbered, grouped by section. Mark an item done with the version or pull request that shipped it: `N.M Done (vX): ...`.
Add items with `/backlog <idea>` and start work on one with `/startb <number>` in the avega.dev - Backlog session.

## 1. Site & design
- 1.1 Partly done: rebuild the site with Astro. In progress on branch `astro-redesign` in the Main live session.
- 1.2 Custom 404 page.
- 1.3 Done (PR #16): Dark mode button in the site header (`src/layouts/Base.astro`). Starts from the device setting, remembers the choice, and doesn't flash the wrong theme on reload (inline script in `<head>`). `global.css` already supports `data-theme` light/dark.
- 1.4 Version badge: a small `vX.Y.Z` pill in the header next to the dark mode button, taken from `package.json` (the site has no version yet).
- 1.5 Release notes popup: clicking the version badge opens the notes per version, newest first; closes with ×, Esc or a click outside. Notes live in one file in the repo, and `/mp` updates it on each release. Reference: Ekeko's `#ver` button and popup.

## 2. CV
- 2.1 LinkedIn in the site-wide socials: add `https://www.linkedin.com/in/alberto-vega-04463a86/` to `socials` in `src/config/site.ts` (after GitHub), a hand-written `linkedin` icon in `src/components/Icon.astro` (simple-icons has none) and `'linkedin'` in `SocialIcon`. Check the URL opens the right profile. Design: `docs/design/2-cv.md`.
- 2.2 GitHub and LinkedIn buttons on `/cv`: ghost buttons with brand icon in the `.actions` row after the PDF buttons, opening in a new tab, URLs read from `socials` (needs 2.1). Design: `docs/design/2-cv.md`.
- 2.3 Refresh the CV PDF: remove the phone number and street address (city only), update the old Concordia email, and make GitHub, LinkedIn and avega.dev clickable links. The owner re-exports it from the CV's source document; the session swaps `public/cv/avega_cv.pdf`.

## 3. Portfolio
- 3.1 Make the Portfolio page.

## 4. Games

## 5. Dance
- 5.1 Dance page: add dance videos, hosted on YouTube or Vimeo and embedded.

## 6. Music
- 6.1 Music page: add tracks (SoundCloud, Spotify or YouTube embeds, or audio files).

## 7. Hobbies (food, manga, streaming)
- 7.1 Own `/food` page: move the "A spice of nom" gallery off `/hobbies` into `src/pages/food.astro`, fed by a new `food` content collection (`src/content/food/<dish>.md`: `title`, `photo`, optional `cuisine`, `date`, `order`; the body is an optional story with an optional `## Ingredients` / `## Steps` recipe). Create one stub file per existing photo, keeping today's order. `/hobbies` keeps a strip of 4–6 dishes with a "See all food" link. Design: `docs/design/7-hobbies.md`.
- 7.2 Dish viewer on `/food`: tapping a photo opens it large with the name, cuisine, date and story/recipe beside it (on phones, photo on top and text below). Previous/next arrows, swipe on phones, and close with ×, Esc, a click outside or Back. Works as plain links without JS (needs 7.1). Design: `docs/design/7-hobbies.md`.
- 7.3 Shareable dish links: opening a dish sets `/food#<dish>`, and loading that URL opens the dish (needs 7.2). Design: `docs/design/7-hobbies.md`.
- 7.4 Owner content: real dish names, and stories and recipes where wanted, in the `src/content/food/*.md` stubs (needs 7.1).

## 8. Journal

## 9. Hosting & SEO
- 9.1 Done (PR): Videos slimmed down. The 7 journal clips (tutorial screen recordings, ~12 MB) were removed; the Casualties Report trailer stays self-hosted (school project with copyrighted material, which YouTube could take down), re-encoded from 21 MB to 2.9 MB. New `Video` component (`src/components/Video.astro`) embeds YouTube links or IDs through youtube-nocookie for future videos, and still plays files from `/public`. The old files stay in git history.
- 9.2 Partly done: Netlify deploy previews for pull requests and branches. Pull request previews work (Netlify posts the link on each pull request, noindexed) and are documented in the README and `netlify.toml`. Left: switch on branch deploys in the Netlify dashboard (Branch deploys: All); the owner does that.

## 10. Project tooling
- 10.1 Bug: `/mp` posts the "Tested by the owner … (merged anyway)" comment at step 2, before merging `master` in and building, so a failed build or stopped merge leaves a comment saying it was merged, and a rerun posts a second one. Post it just before the fast-forward, and say "merged anyway" only once the merge has happened. Also, when `/mp` is given a branch name, look up its PR number (`gh pr list -R KKira/KKira.github.io --head <branch> --state open --json number`) so the test-results and merged-check steps still run.
- 10.2 Bug: `/pr` step 6 says to `gh pr edit <n>` when a PR is already open but never says how to find `<n>`, which invites a bare `gh pr view` that guesses from the folder. Find it with `gh pr list -R KKira/KKira.github.io --head <branch> --state open --json number,headRefName` and confirm `headRefName` before editing. Also, `/mp` step 1 still says to check the branch out locally, which fails while the item session's worktree holds it: use `git checkout --detach origin/<branch>` and push with `git push origin HEAD:refs/heads/<branch>`.
