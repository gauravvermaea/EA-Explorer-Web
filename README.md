# EA Explorer: the website

The one-page website for [EA Explorer](https://github.com/gauravvermaea/EA-Explorer), the free, open-source enterprise
architecture platform you run yourself. It is plain HTML and CSS with a few lines of JavaScript: no build, no framework,
nothing to install.

- `index.html`: the home page (its styles and script inside it).
- `stories.html`: the success stories, a page of its own (the same look and theme), opened from "Success stories" in the top bar.
- `brochures.html`: the brochures and pitch decks as PDFs, a page of its own (the same look and theme), opened from
  "Brochures" in the top bar.
- `assets/`: the logo.
- `shots/`: the screens shown at the top of the page (from EA Explorer's documentation, the version line painted out).
- `collateral/`: the marketing PDFs (flyer, brochure, features and capabilities, executive pitch and four pitch decks by
  audience) and a picture of each one's first page, offered on brochures.html.
- `.nojekyll`: tells GitHub Pages to publish the files as they are.

## What is on it

- The top bar, the same on every page and in the same order, the page you are on marked (never removed): Home,
  Get started (a menu: Documentation, Deploy, Managed hosting), Launch the Lab (the one highlighted button, the call to
  action), Success stories, Brochures; at its right a
  small theme picker: the documentation website's themes (EA Explorer's own), High contrast unless the visitor chose
  another there or here (owner, 28 Dec 2026: the menu, and the picker no longer above the top bar).
- A link that leaves EA Explorer's websites (YouTube, LinkedIn, GitHub) shows an outward arrow (↗); the documentation,
  the Lab and the deploy page do not.
- The line at the top: one of eight, picked at random on each visit; › on its right for the next.
- Watch it, three in one line: "EA Explorer in two minutes", the story (Northwind Insurance) and the 30-minute demo
  (youtu.be/N18JiQhTgUY), each played from YouTube only when pressed; one column on phones.
- The twelve cards of What it does: Models; Projects on the ADM; Trade-offs, made in
  the open; Set up the practice; Standards and books; Easy to run; Try it: the Lab; Templates and industry packs; Your
  own AI; Enterprise ready; Hosting options; Connectors.
- Success stories (stories.html, its own page): Djubo, Edumarshal and Citta by name, five unnamed clients (insurance, telecoms, two in pharma,
  a bank), and five cards marked Example (the kind of work EA Explorer supports, not client engagements).
- At the top, beside the opening: the screens with Previous and Next (also the arrow keys and a swipe), each opened full
  screen with a click; then "Watch it", the business case and "For leaders" (outcomes and the cost of owning it).
- What it does: the twelve cards, small, four at a time on a wide screen (each front its title and words; its list when
  opened), arrows on both sides; a card clicked opens larger, turned over and back
  by a click as often as wanted, ✕ to put it away (owner, 28 Dec 2026).
- Three cards in one line: "Want to know more?" (Documentation, YouTube, Brochures), "Managed service and hosting" and
  "Let's talk" (Connect, LinkedIn).
- "More to read" at the end: only what the page does not already link above (install, the latest release, How do I,
  tutorials, printed guides, every video, the videos as files, the GitHub repositories). "What it costs to own" says what
  AGPL-3.0 asks of an organisation (your data is never covered; running it unchanged asks nothing).

It works on phones: one column below 640 pixels wide.

## Publishing it on GitHub Pages

1. Push this folder to a GitHub repository.
2. On GitHub: the repository's **Settings › Pages**, **Source: Deploy from a branch**, branch **main**, folder **/ (root)**,
   **Save**.
3. A minute or two later it is at `https://<owner>.github.io/<repository>/`.

Later, for eaexplorer.com: add a `CNAME` file holding `eaexplorer.com`, point the domain's DNS at GitHub Pages, and tick
**Enforce HTTPS** in the same settings.

## Licence

This website is CC0 1.0 (see LICENSE): free to copy and reuse without asking. EA Explorer itself is AGPL-3.0. ArchiMate and TOGAF are registered trademarks of The Open Group.
