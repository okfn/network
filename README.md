# OKFN Network Website

Website create in Hugo + TailwindCSS to show OKFN Global Directory of specialists and Projects from the Network.

## Install

 1. You need to instal [Hugo](https://gohugo.io/getting-started/installing/) version higher or equal to 0.92.2+extended
 2. Install nvm 18 or higher with `nvm install 18` + `nvm use 18`
 3. Install TailwindCSS and other npm modules running `npm i` ir `yarn`. You need to use Node version higher or equal to 14.20.1. This step is required: Hugo compiles the CSS through `postcss` from `node_modules`.
 4. Generate the per-specialist and per-project pages: `python3 create-specialists-pages.py` and `python3 create-projects-pages.py`. Their output under `content/specialist/` and `content/project/` is gitignored, and CI runs the same scripts before every build. (`extract-projects-categories.py` is also in the workflow, but nothing reads its output locally.)
 5. Run the website locally running: `hugo serve`

The site has no homepage: `/` renders an empty page. Open http://localhost:1313/specialist/ (Global Directory) or http://localhost:1313/project/ (Project Repository) directly.

## Deploy

The website is automatically build and deployed to Github Pages using this [workflow](https://github.com/okfn/okfn_network_website/blob/main/.github/workflows/gh-pages.yml).
