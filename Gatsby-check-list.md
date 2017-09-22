The Gatsby site can be run locally by checking out the [`gatsby` branch](https://github.com/bvaughn/react/tree/gatsby) and running the following commands:

```sh
$ cd www
$ yarn install
$ yarn run dev
$ open http://localhost:8000
```

# Version 1.0
This tracks the remaining work to be done:

#### Sidebar Component

Owner | Size | Description
:---:|:---:|:---
— | L | Support multiple modes better (eg blog post mode, tutorial anchor-tag mode, docs slugify mode). Maybe we should inject things rather than having a bunch of conditionals to account for the different sections.
— | M | Tutorial: Active link should update as you scroll (to stay in sync with anchor) on Desktop layout
Flarnie | S | Tutorial: Clicking an anchor tag should auto-close mobile nav
— | S | Clean up `layoutHasSidebar` conditional in layout/template

#### Misc

Owner | Size | Description
:---:|:---:|:---
Brian / Kyle | M | Some of our blog pages (eg `docs/_posts/2013-06-12-community-roundup.md`) use a syntax that Gatsby doesn't support well. The images either don't get rendered, or are surrounded by an `<a>` tag that links to undefined. Have reached out to Kyle about this but haven't dug into the source code yet as it's likely a couple of plug-ins deep.
— | S | IE11 renders this redbox https://cl.ly/0l410E1N0I1N
— | M | Fix odd markdown/code block formatting in blog post(s) - example at http://localhost:8000/blog/2017/09/08/dom-attributes-in-react-16.html (@flarnie saw this on a branch, need to confirm not fixes on master)
— | S | 'Prev' and 'Next' links in footer on docs pages are 404ing (@flarnie saw this on a branch, need to confirm not fixed on master)
— | S | Consider adding [`gatsby-plugin-nprogress`](https://github.com/gatsbyjs/gatsby/tree/master/packages/gatsby-plugin-nprogress) based on Kyle's suggestion

#### Pre-deploy checklist (before initial launch)

Owner | Size | Description
:---:|:---:|:---
— | M | Basic browser compatibility test
— | S | Get Netlify and reactjs.org domains into TypeKit whitelist and re-add TypeKit
— | S | Spot-check all current URLs are working in new site as well (including redirects)
Flarnie | S | Accessibility audit. (Flarnie will reach out to someone internally about this.)
Brian | S | Update Netlify to build from the `master` branch

#### Post-deploy checklist (once Jekyll is gone)

Owner | Size | Description
:---:|:---:|:---
— | M | Setup reactjs.org domain; Sophie has control of this. We'll need to setup DNS to forward to Netlify and then change the `gh-pages` branch to redirect to reactjs.org once DNS has propagated.
— | S | Delete all of the old Jekyll-specific code
— | S | Make sure 404 redirects work
— | M | Restructure directories to be easier to browse in GitHub (coordinate with Erik Natagawa)
— | L | Remove hard-coded HTML/CSS/JS from `index.md`, `installation.md` (eg tabs)
— | M | Clean up demo examples in `index.md`
— | M | Cleanup sidebar nav entry code
— | M | Add Flow type annotations

# Version 1.1

- [ ] **Localization**
  - [x] Coordinate with docs translators (via Erik Natagawa)
  - [ ] Agree on localization folder structure (eg markdown, YAML files, etc) Look to Jest for an example of how they handled the sidebar.
  - [ ] Add localization toggle to header
  - [ ] Integrate with Crowdin (crowdin.com/project/react) to download localized content
  - [ ] Generate localized URLs using said content
- [ ] **Search**
  - [x] Basic Algolia integration
  - [ ] Support offline; replace Algolia with pre-built Lunr (or js-search) index and custom Gatsby plug-in
  - [ ] Filter search based on current locale
- [ ] **Misc**
  - [ ] Flow type all components instead of using 'PropTypes'.
  - [ ] Add back support for a 'non-JSX' view of interactive code samples.
  - [ ] Natural capitalization on the prev/next links. e.g. "Introducing JSX" rather than "Introducing Jsx"

## Notes from localization discussion with Eric Nakagawa

Plan on using the following APIs:
* [Crowdin](https://crowdin.com/project/react) for translation
* [Netlify](https://www.netlify.com/) for building preview

Notes to self:
* Netlify (or Circle CI) could download the data from Crowdin
* Brian reached out to Kyle about this and will sync up
* Eric is happy to work with Netlify and Crowdin to try and speed up syncing process
  * It would be nice if this is fast enough that we can still generate site-previews for PRs
* What is fallback for non-localized content? Crowdin serves English as fallback. Will just work.
* How can site consume list of active locales? Is there a Crowdin API?
* We will probably launch the Gatsby site initially without localization and then add it.
* How does this impact urls (eg `/docs/<file>`, `/docs/<lang>/<file>`)?
* Eric will take a pass at creating a proposal for folder structure for content.