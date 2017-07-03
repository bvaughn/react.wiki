This is a list of work remaining for the React/Gatsby site:

- [x] Setup Gatsby 1.0 beta in 'www' directory
  - [ ] Read data from `../docs/_posts`, `../docs/contributing`, `../docs/tutorial`, `../docs/warnings`
  - [ ] Embed images from `../docs/imgs`
- [ ] Side-nav component
  - [ ] Make into re-usable component
  - [ ] Fix style bugs (eg it currently flows on top of the footer)
  - [ ] Support nesting
  - [ ] Make nested link change as you scroll down the page (to stay in sync with anchor)
- [x] Prism syntax highlighting (including highlighted lines)
- [ ] Make "next" and "previous" article links work?
- [ ] Get "search" functionality working
- [ ] Add tab component for Home page
- [ ] Coordinate with docs translation efforts (reach out to Erik Natagawa?)
- [ ] Setup Netlify for building docs site (like github.com/gatsbyjs/gatsby does)
- [ ] Consider using css-modules instead of global BEM styles
- [ ] Preserve redirect-from functionality of existing site (Dan mentioned this)
- [ ] Add a styled 404 page
- [ ] Follow up with @kyleamathews about remark plugin bug that currently fails on "empty" markdown files in `docs/community`