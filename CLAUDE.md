# UBC Supermileage website

This is the public website for UBC Supermileage, a student engineering team at the University of British Columbia. Visitors can explore the vehicles and engineering divisions, take the division quiz, find recruitment information, and learn about sponsorship.

## Local development

The site builds to static HTML with Astro 6, TypeScript, and Tailwind CSS 4. Use Node.js 24 and pnpm 8.14.3. Run commands from the repository root.

| Command | Purpose |
| --- | --- |
| `pnpm install --frozen-lockfile` | Install dependencies from `pnpm-lock.yaml` |
| `pnpm dev` | Start the development server at the URL printed in the terminal |
| `pnpm build` | Generate the static site in `dist/` |
| `pnpm preview` | Serve the latest production build locally |
| `pnpm format` | Run Prettier across the entire `src/` tree |

Edit source files directly. Astro generates `dist/` and `.astro/`. For a focused formatting pass, use `pnpm exec prettier --plugin prettier-plugin-astro --write <file>`.

## Where to make changes

- **Pages** — `src/pages/` uses file-based routing. The homepage is `src/pages/index.astro`. Recruitment and the quiz live under `src/pages/join/`.
- **Shared layout** — `src/layouts/Site.astro` owns page metadata, font imports, the header, mobile menu, footer, and Lenis scrolling. Use `src/components/Banner.astro` for photographic page headers.
- **Team and vehicles** — `src/data/team.ts` supplies statistics, contacts, recruitment status, the sponsorship PDF path, and vehicle records. An empty `team.application` displays closed recruitment. Vehicle IDs link homepage cards to sections on `/vehicles`.
- **Divisions** — `src/data/divisions.json` defines display order, names, IDs, paragraphs, and image paths. Image paths are relative to `public/`. An empty image array renders a text-only section.
- **Quiz** — `src/quiz.js` runs in the browser. Keep division names consistent across the scoring keys, answer weights, and result descriptions. The result link lowercases the winning name and replaces runs of nonletters with hyphens. Check that it matches the corresponding division ID.
- **Sponsors** — `src/data/sponsors.json` groups sponsors by tier. Each key is a filename stem and its value is the accessible sponsor name. For example, `shell` loads `public/logos/shell.webp`. The homepage and sponsor page both use `src/components/Sponsors.astro`. When updating the sponsorship PDF, update both `team.package` and the visible season in `src/pages/sponsors.astro`.

## Styling and assets

Tailwind is configured through the Vite plugin in `astro.config.mjs`. Shared styles and theme tokens live in `src/styles/site.css`. The site supplies its own base styles without Tailwind Preflight. Use Tailwind utilities for layout and font weight, and scoped Astro styles for component-specific rules.

- Use Special Gothic Expanded One for display headings and Space Grotesk for body text. Reuse the team blue, navy, paper, and ink theme tokens.
- Use lowercase, hyphenated image names. Photos and sponsor tiles use WebP. The team wordmark and favicon use SVG.
- Sponsor tiles use a 1000 × 500 white canvas with centred artwork, square corners, and equal display sizes across tiers.
- `src/components/Cursor.astro` handles the GSAP cursor on fine pointers. Respect reduced-motion preferences and keep controls usable with touch and keyboard.

## Checking a change

Run `pnpm build` and check the affected routes in a browser. The project has no dedicated test script.

- Check narrow and wide layouts, the mobile menu, and header contrast at the top and after scrolling.
- Scrollbars are hidden globally. Check for horizontal overflow by comparing `document.documentElement.scrollWidth` and `document.documentElement.clientWidth`.
- For data changes, check the rendered images, anchor destinations, quiz results, and PDF links affected by the edit.
