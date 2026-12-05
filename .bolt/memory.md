# Project memory

## Product intent & audience

- Multilingual (EN/RU/KZ, EN default) personal portfolio for Dilnaz Beisenova, third-year Information Systems student at KBTU (Almaty, Kazakhstan).
- Audience: university reviewers/project defense, recruiters, general visitors. Simple, honest, easy to maintain — no invented facts, no achievements section, no contact form.
- Content scope: Home hero (name + subtitle + KBTU photo), About, Education (KBTU first, High School No. 125 Semey second), subjects (neutral placeholder), exactly two ongoing Fall 2026 university projects (GymFlow, CrunchLab), Interests (Reading/Hiking/Volunteering with user-supplied photos), Contact via GitHub only (`https://github.com/beisen-dilnaz`), privacy statement. No Future Plans section — Interests is followed directly by Contact.
- Static hosting target; no backend, analytics, or tracking.

## Brand personality & voice

- Warm, professional, minimalist editorial; personally designed feel.
- First-person, modest tone; translations must be accurate and natural in EN/RU/KZ including labels and alt text.

## Visual design & UX direction

- Palette: warm cream/beige backgrounds, terracotta accents (View Projects CTA), sage green labels ("In Progress", categories), charcoal text, thin rectangular borders, clean typography, no gradients/heavy shadows/bright colors.
- Hero: two-column; main heading "Dilnaz Beisenova" (~25% smaller than before) with smaller subtitle "Information Systems Student"; right column is a real photograph of the KBTU building in a thin-bordered frame with caption "Kazakh-British Technical University · Almaty, Kazakhstan". No featured project card or numbering on homepage.
- Education: existing timeline/thin-bordered cards layout kept.
- Projects: two equal cards (GymFlow, CrunchLab), kept illustrations and "Learn More" expandable details; sage green "In Progress" status labels added.
- Interests: photos (user-uploaded, stored locally in assets) displayed above headings/descriptions in equal-width/height cards; consistent image containers; object-fit/object-position tuning (bookstore vertical photo cropped toward shelves; group photos avoid cropping people, contain if needed); no stretching, no overlap with text; descriptive alt text.
- Overall compact: reduced vertical spacing so homepage fits one desktop screen; tighter section spacing.
- Responsive 320px+, no horizontal scroll, touch-friendly.
- Accessibility: semantic HTML, skip-to-content, keyboard nav with visible focus, reduced-motion support, dynamic `lang` attribute, sufficient contrast.
- Interactions kept: smooth-scroll nav buttons, expandable project details, language switcher persisting via localStorage.

## Decisions, constraints & rationale

- Implementation: plain HTML5/CSS3/vanilla JS in three source files (index.html, style.css, app.js); no frameworks or extra dependencies. The `.bolt/prompt` JSX/Tailwind/Lucide defaults are overridden by this explicit requirement.
- All images must be genuine user-uploaded photographs stored locally in the assets folder (KBTU building, bookstore, Mountain Kings hike, KBTU volunteering group photo) — never stock/AI replacements.
- Security: `textContent` over `innerHTML`, `rel="noopener noreferrer"` on external links, localStorage stores only language preference.
- Translations in one JS object; project copy updated to ongoing-semester (Fall 2026) framing; education dates corrected (KBTU 2024–Present; school 2022–2024, Semey).
- Verify i18n object validity and asset references in build output on changes; builds/lint kept green.

## Open questions & assumptions

- University subjects: still a neutral placeholder description; replace when user supplies real subjects.
- Contact is GitHub-only; confirm if email/phone ever needed.
- Exact spacing/typography beyond the stated palette remains partly inferred; owner review may refine.
- Uploaded photo files referenced by provided filenames; confirm asset paths/names match after any project restructure.