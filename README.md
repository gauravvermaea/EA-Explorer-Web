# EA Explorer: the website

The one-page website for [EA Explorer](https://github.com/gauravvermaea/EA-Explorer), the free, open-source enterprise
architecture platform you run yourself. It is plain HTML and CSS with a few lines of JavaScript: no build, no framework,
nothing to install.

- `index.html`: the whole page (its styles and script inside it).
- `assets/`: the logo and the screenshot.
- `.nojekyll`: tells GitHub Pages to publish the files as they are.

## What is on it

- The top bar: Launch the Lab, Deploy, Managed hosting (LinkedIn), and the skin picker (Midnight, Daylight, Forest,
  Sunset, Graphite; the choice is kept in the visitor's browser only).
- Six cards that turn over when clicked or tapped (or with Enter): Models; Projects on the ADM; Easy to run; Hosting and
  the Lab; Templates and industry packs; Your own AI.
- Managed service and hosting, "Want to know more?" (the main website) and "Let's talk" (LinkedIn).
- Every link: the Lab, the deploy page, the documentation, How do I, tutorials, printed guides, videos, YouTube and the
  GitHub repositories.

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
