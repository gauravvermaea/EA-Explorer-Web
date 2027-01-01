# EA Explorer: the website

The one-page website for [EA Explorer](https://github.com/gauravvermaea/EA-Explorer), the free, open-source enterprise
architecture platform you run yourself. It is plain HTML and CSS with a few lines of JavaScript: no build, no framework,
nothing to install.

- `index.html`: the home page (its styles and script inside it), at the site's root.
- `success-stories/`: the success stories, a page of its own (the same look and theme), at `/success-stories/`.
- `industries/`: one card per industry, each in its own shade (17): the twelve industry packs (what the industry is, how
  EA Explorer supports it, its starter pack and invented worked example), Banking, Insurance and Digital business (their
  starter packs, built in), and Education and Hospitality technology from the success stories; each links its stories, and each story its industry. A call for a
  walkthrough ends it and the success stories.
- `brochures/`: the brochures and pitch decks as PDFs, each with a line on what it is, its pages and who it is for, at
  `/brochures/`.
- `stories.html`, `brochures.html`: the old addresses, each sending you on to its new one, so links shared before keep
  working.
- `sitemap.xml`, `robots.txt`: for search engines. Each page has its own title, description, canonical address, social
  cards (Open Graph, Twitter) and structured data (schema.org), and one heading 1 (owner, 28 Dec 2026: "make the pages
  SEO friendly"). GitHub Pages reads robots.txt only at a domain's root, so submit the sitemap in Google Search Console.
- `assets/`: the logo.
- `shots/`: the screens shown at the top of the page (from EA Explorer's documentation, the version line painted out).
- `collateral/`: the marketing PDFs (flyer, brochure, features and capabilities, executive pitch and four pitch decks by
  audience) and a picture of each one's first page, offered on brochures.html.
- `.nojekyll`: tells GitHub Pages to publish the files as they are.

## What is on it

- The top bar, the same on every page and in the same order, the page you are on marked (never removed): Home,
  Success stories, Industries, Brochures, Connect (the one highlighted button, the call to action: LinkedIn), Get started at the end
  (a menu: Documentation, Launch the Lab, Deploy, Managed hosting); at its right a
  small theme picker: the documentation website's themes (EA Explorer's own), Corporate (muted) unless the visitor chose
  another there or here (owner, 28 Dec 2026: the menu, and the picker no longer above the top bar).
- Every link that leaves this website shows an outward arrow (↗): the documentation, the Lab and the deploy page too.
- The line at the top: one of eight, picked at random on each visit.
- Watch it, three in one line: "EA Explorer in two minutes", the story (Northwind Insurance) and the 30-minute demo
  (youtu.be/N18JiQhTgUY), each played from YouTube only when pressed; one column on phones.
- What you get, one showcase (owner, 1 Jan 2027, 12:40 to 12:51; was What it does): eight pills across the top (Practice
  Setup, Enterprise Ready, Your Own AI, TOGAF ADM, Models, Standards & Packs, Connectors, Trade-offs); the one chosen shows
  its headline, summary, the details and its links on the left, and an infographic of its own on the right, drawn in the
  page (no screenshots: the screens are at the top). Every panel is in the page, those not chosen hidden, so search
  engines read them all; the pills work as tabs (arrow keys, Home, End), and #what-ai (and the like) opens one. Without a
  script, every panel is shown.
- Success stories (its own page): Djubo, Edumarshal and Citta by name, and five unnamed clients (insurance, telecoms,
  two in pharma, a bank). Real work only: the five example cards were taken out (owner, 28 Dec 2026).
- At the top, beside the opening: the screens with Previous and Next (also the arrow keys and a swipe), each opened full
  screen with a click; then "Watch it", the business case and "For leaders" (outcomes and the cost of owning it).
- "Take the next step", three cards in one line: "Want to know more?" (Documentation, YouTube), "Managed service and hosting" and
  "Let's talk" (Connect, LinkedIn).
- "More to read" at the end: only what the page does not already link above (install, the latest release, How do I,
  tutorials, printed guides, every video, the videos as files, the GitHub repositories). "What it costs to own" says what
  AGPL-3.0 asks of an organisation (your data is never covered; using it unchanged, inside or for clients, asks nothing).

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
