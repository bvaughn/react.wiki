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
all | L | Support multiple modes better (eg blog post mode, tutorial anchor-tag mode, docs slugify mode). Maybe we should inject things rather than having a bunch of conditionals to account for the different sections.
all | M | Active link should update as you scroll (to stay in sync with anchor) on the Tutorial page.
all | L | ~~Support smaller screen sizes. Joe has created a mockup for this [here](https://cl.ly/1z3t103j0q0C)~~
all | M | ~~Decide if we want to keep sticky behavior (with modifications) or ditch it in favor of independently scrolling left/right content areas.~~
all | M | ~~Resizing the sidebar (expanding/collapsing a group) should cause snapping logic to be re-evaluated. (This is a no-op if we get rid of sticky behavior.)~~ _we removed the sticky behavior_

#### Misc

Owner | Size | Description
:---:|:---:|:---
@bvaughn | M | Some of our blog pages (eg `docs/_posts/2013-06-12-community-roundup.md`) use a syntax that Gatsby doesn't support well. The images either don't get rendered, or are surrounded by an `<a>` tag that links to undefined. Have reached out to Kyle about this but haven't dug into the source code yet as it's likely a couple of plug-ins deep.
  | M | We need to show the search input field on mobile, when you click the search icon
  | M | Have natural capitalisation on the prev/next links. e.g. Currently shows "Introducing Jsx", rather than "Introducing JSX"

#### Pre-deploy checklist (before initial launch)

Owner | Size | Description
:---:|:---:|:---
N/A | M | Basic browser compatibility test
N/A | S | Get Netlify and reactjs.org domains into TypeKit whitelist and re-add TypeKit
N/A | S | Spot-check all current URLs are working in new site as well (including redirects)
@flarnie | S | Accessibility audit. (Flarnie will reach out to someone internally about this.)
@bvaughn | S | Update Netlify to build from the `master` branch

#### Post-deploy checklist (once Jekyll is gone)

Owner | Size | Description
:---:|:---:|:---
N/A | M | Setup reactjs.org domain; Sophie has control of this. We'll need to setup DNS to forward to Netlify and then change the `gh-pages` branch to redirect to reactjs.org once DNS has propagated.
N/A | S | Delete all of the old Jekyll-specific code
N/A | S | Make sure 404 redirects work
N/A | M | Restructure directories to be easier to browse in GitHub (coordinate with Erik Natagawa)
N/A | L | Remove hard-coded HTML/CSS/JS from `index.md`, `installation.md` (eg tabs)
N/A | M | Clean up demo examples in `index.md`
N/A | M | Cleanup sidebar nav entry code
N/A | M | Add Flow type annotations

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