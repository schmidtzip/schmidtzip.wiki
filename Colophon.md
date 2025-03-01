[schmidt.zip](http://schmidt.zip/) is my personal website. After countless iterations I ended up with a simple link tree design.

I did stop blogging. Instead I will in the future focus on creating selected side projects (on GitHub) and link to them on the link tree. Additionally the website features a section with current topics I am up to.

# Design Details
- Minimalistic and type focused.
- Monochromatic color scheme.
- OS Native font family.
- Inspired by sites like: TBA

# Coding Details
- Created in pure HTML, CSS, JS and JSON+LD.
- Uses a custom WebComponent to implement a re-usable layout (page-body).
- Uses a custom WebComponent to implement page metadata (page-head).
- Uses one dedicated CSS and JS file per pagetype (page-index).
- These CSS files import shared stylesheets with base styles, tokens and utility classes.
- Uses cascading styles and custom properties to harmonize design across the site.
- I am working on templating the entire site with dedicated WebComponents for each [Schema.org](http://schema.org/) content type used on the page. In the long term I only want to edit JSON+LD to fill the linktree with up to date information.

# Tooling Detials
- Code repository available on GitHub.
- Website directly hosted on GitHub Pages.
- Meta pages available on GitHub Wiki.
- Deployment workflow is implemented via a simple GitHub Action.
- Website is coded entirely in the browser via GitHub Codespaces, GitHub Web and GitHub Mobile.