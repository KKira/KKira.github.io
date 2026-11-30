# 2. CV — design notes

Newest decisions on top.

## 2026-11-30 — 2.1 GitHub and LinkedIn links (design session)

**What exists today**
- `/cv` (`src/pages/cv.astro`) has two buttons, *Download PDF* and *Open in new tab*, above an embedded PDF (hidden on phones).
- The PDF (`public/cv/avega_cv.pdf`) lists GitHub as plain text (not clickable) and has no LinkedIn. It also shows a phone number, a street address and an old Concordia email.
- Site-wide socials live in `src/config/site.ts` (`socials`), shown in the footer of `src/layouts/Base.astro`: GitHub, Twitch, Instagram, Email. No LinkedIn anywhere.
- `simple-icons` (v16) has no LinkedIn logo (removed at LinkedIn's request), so the `Icon` component can't take it from there.

**Decisions**
1. **Links go on the `/cv` page as buttons**, in the existing `.actions` row after the two PDF buttons: `GitHub` and `LinkedIn`, ghost style, brand icon + label, opening in a new tab (`target="_blank" rel="noopener"`). The page works on phones, where the PDF preview is hidden. The PDF is not edited for this item (see 2.3).
2. **LinkedIn joins the site-wide `socials`** in `src/config/site.ts`, after GitHub. The CV buttons read their URLs from `socials` (one source; no URL typed twice).
3. **LinkedIn URL:** `https://www.linkedin.com/in/alberto-vega-04463a86/` (given by the owner; the build session checks it opens the right profile before the PR).
4. **LinkedIn icon:** add a small hand-written `linkedin` entry to `src/components/Icon.astro` (a plain "in" mark, `currentColor`, same 24×24 box as the others) and `'linkedin'` to the `SocialIcon` type. No new package.
5. **The PDF gets its own item** (2.3): a refreshed CV without the phone number and street address (city only), current email, and clickable GitHub, LinkedIn and avega.dev links. The owner re-exports it from the CV's source document.

**Not doing**
- No links inside the PDF in 2.1.
- No LinkedIn badge/embed widget (third-party script, tracking).
