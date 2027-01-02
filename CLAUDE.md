# Notes for AI assistants working in this repository

- This repository is Rami Albatal's personal website only (`index.html`, `images/`, `llms.txt`).
- The trackers (called clocks until January 2027) are separate open projects, each in its own repository and served at the
  same address: `co2-emissions-tracker`, `renewable-energy-tracker`, `global-warming-tracker`, `unemployment-tracker`,
  `peace-tracker`, with shared code in `ramialbatal/data-story-kit` (developer notes in its `docs/` folder). Don't add their
  code here.
- Folders named after an old clock (`jobs-clock/`, `emissions-clock/` and so on) hold one small page that sends old links and embedded copies to the
  project's new address. GitHub Pages uses it only because no repository has that name any more: never create one again.
- Writing style: no em dashes or en dashes anywhere (text, comments, images). Professional but approachable.
- Don't add an email address to any page.
- Keep the `google-site-verification` meta tag in `index.html`: it verifies the Google Search Console property for the
  whole site (homepage and all trackers). Keep `robots.txt` and `sitemap.xml`, and add the sitemap of any new project served here (trackers, Forest and Fire) to `robots.txt`.
- GitHub Pages serves `main`; work on a branch and merge with a pull request.
- `index.html` carries a schema.org `ProfilePage` / `Person` block and share-card tags, and `llms.txt` is a plain
  summary for AI tools. Keep both in step with the page text when it changes (role, profiles, projects).
- Site name: "AI for things that matter" (homepage `WebSite` structured data, and `og:site_name` on the homepage and
  every tracker). Google shows one name and one icon (`favicon.ico`, `favicon.svg`) for all of ramialbatal.github.io.
- Layout: a sidebar (photo, name, menu, profile links) and one section at a time in the centre (`section.panel`:
  `#bio`, `#projects`). Projects has jump buttons and groups (`h3.group` with a count: `#agent-skills`,
  `#auto-research`, `#open-data`), each a list of `article.project` cards (`#promptvet`, `#mapper-builder`, `#autozip`, `#forest-and-fire`, one per tracker, and `#data-story-kit`) with a small logo from
  `images/` and a date; a new skill is one more card under Agent skills (update both counts); an address naming a project opens Projects there. To add a section, such as
  writing, add a menu link and a `section.panel`. Without JavaScript every section shows in order.
