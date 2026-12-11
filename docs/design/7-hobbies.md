# 7. Hobbies — design notes

Newest decisions on top.

## 2026-12-11 — 7.1 Improve the Food page (design session)

**What exists today**
- There is no Food page: food is the "A spice of nom" section (`#food`) at the bottom of `/hobbies` (`src/pages/hobbies.astro`).
- It shows a square grid of 27 photos from `src/assets/food/`. 21 follow a hard-coded `order` list, and the other 5 (curried-shrimp, garbanzo-masala, indian-fusion, indian-potatoes, peditos) are added at the end by name.
- Each caption is the file name with dashes turned into spaces ("fancy 1", "sandwich 3", "xmas"). There are no dish names, notes, cuisine or dates.
- Clicking a photo does nothing.
- `*-make` photos (only `banana-truffle-make.jpg`) are filtered out.

**Decisions**
1. **Food gets its own page, `/food`.** `/hobbies` keeps a short strip of 4–6 dishes and a "See all food" link to `/food`. The top nav is unchanged.
2. **One Markdown file per dish**, in a new `food` content collection at `src/content/food/<dish>.md`:
   - Frontmatter: `title` (the real dish name), `photo` (an image in `src/assets/food/`), and optional `cuisine`, `date` and `order`.
   - The body is the dish's story, in Markdown. The story is optional, and a dish can start with only a name.
   - A dish can also have an optional recipe: an `## Ingredients` list and an `## Steps` numbered list in the same file. Dishes without a recipe show the story only.
   - Adding a dish means adding a photo plus one `.md` file. `/food` lists the collection, not the image folder.
   - Order: by `order`, then name, the same as the current hand-written list. That keeps today's order, and the 5 extra photos get places in it too.
3. **Tap a photo to open the dish viewer.**
   - Desktop: the photo is shown large on one side, with the name, cuisine, date and story/recipe in a panel beside it.
   - Phone: a full-screen view with the photo on top and the text scrolling underneath.
   - Arrows (and swipe on phones) move to the previous or next dish. ×, Esc, a click outside and the browser's Back button all close it.
   - The grid stays usable without JavaScript: each photo is a link to its dish's `#id`.
4. **Each dish has a shareable link**, `/food#<dish>` (the file name). Opening a dish sets the hash, and loading a URL with a hash opens that dish. There are no separate pages per dish.
5. **Writing the names and stories is the owner's part (7.4).** The build session creates one stub `.md` per existing photo, with a name taken from the file name for the owner to correct, and no story.

**Not doing (for now)**
- No cuisine filter chips, no newest-first ordering and no making-of photos (the owner chose only click-to-enlarge from the extras).
- No page per dish (`/food/<dish>`).
- No photo re-shoots or re-crops in this feature.

**Items** (7.1 is split into 7.1–7.4)
- 7.1 `/food` page with the `food` collection and stub files, plus the strip on `/hobbies`.
- 7.2 Dish viewer (lightbox with a side panel, phone layout, arrows, swipe and Esc).
- 7.3 `#dish` links (needs 7.2).
- 7.4 The owner writes real dish names and stories/recipes (needs 7.1).
