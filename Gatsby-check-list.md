The Gatsby site can be run locally by checking out the [`gatsby` branch](https://github.com/bvaughn/react/tree/gatsby) and running the following commands:

```sh
$ cd www
$ yarn install
$ yarn run dev
$ open http://localhost:8000
```

# Version 1.0
This tracks the remaining work to be done:
- [x] **Blog section**
  - [x] Blog template should show (linked) author and date
  - [x] Default `/blog.html` route should show most recent blog post
  - [x] Blog sidebar should show 10 most recent blog posts, sorted by date
  - [x] `blog/all.html` page should list all blog posts, sorted by date
  - [x] `pages/blog.html.js` should be a redirect to the latest post in template(https://github.com/gatsbyjs/gatsby/pull/1394))
- [x] **Code highlighting (Prism)**
  - [x] Line highlights should extend fully left-to-right (outside of padding)
  - [x] Don't break horizontal scroll for header (as is done on the current site)
  - [x] Maybe change the current CSS `:before` approach by plugin-generating different Prism HTML?
  - [x] Short-term solution: Remove the `:before` "Code" header and just add that header into the live-editor.
  - [x] Line highlights disappear when page is reloaded (eg `/docs/state-and-lifecycle.html`) ([1486](https://github.com/gatsbyjs/gatsby/issues/1486), [22](https://github.com/FormidableLabs/react-live/issues/22))
- [x] **Live code editor**
  - [x] Find a better solution for global variables (eg `React`, `ReactDOM`, and `Remarkable`)
- [x] **Glamor**  
  - [x] Fix `content: url(...)` styles on pages like `/community/support.html` (see [Glamor issue #295](https://github.com/threepointone/glamor/issues/295))
  - [x] Re-add styles for nested elements on blog pages
  - [x] Fixed home page styles/layout
- [ ] **Sidebar component** (Flarnie owns this)
  - [x] Tutorial page scroll-to-anchor is a bit hacky, especially for first link (jump-to-top)
  - [ ] Fix sidebar links for Community page
  - [ ] Support multiple modes better (eg blog post mode, tutorial anchor-tag mode, docs slugify mode). Maybe we should inject things rather than having a bunch of conditionals to account for the different sections.
  - [ ] Active link should update as you scroll (to stay in sync with anchor) on the Tutorial page.
  - [ ] Support smaller screen sizes. Joe has created a mockup for this [here](https://cl.ly/1z3t103j0q0C)
  - [ ] Decide if we want to keep sticky behavior (with modifications) or ditch it in favor of independently scrolling left/right content areas. (Currently leaning toward yes.)
  - [ ] Resizing the sidebar (expanding/collapsing a group) should cause snapping logic to be re-evaluated.
  - [ ] URL generation for eg Contributing and Docs or Community is janky. (And started failing after [a recent Gatsby upgrade](https://github.com/bvaughn/react/pull/6).) Probably to move to absolute paths.
- [ ] **Misc**
  - [ ] Merge PR to remove ugly 'spellcheck' dotted line from code editor (https://github.com/FormidableLabs/react-live/pull/31/commits/036281440054728a695d400c3448ad664c15b8ae)
  - [ ] Implement `blockquote` styles for "notes" (eg Using Prop-Types page)
  - [ ] Properly handle tabbed content on `/docs/installation.html`
  - [ ] Make sure helmet title and metadata is working correctly
  - [ ] Figure out why home page loads so much slower than other pages. (Is it react-live? The `ReactDOM` rendering in `componentDidMount`? Something else?)
  - [ ] Some blog pages missing image resources (eg `/blog/2017/05/18/whats-new-in-create-react-app.html`, `../docs/imgs`, external links on "Community" sidebar)
  - [ ] Make sure `yarn flow` checks the website directory and has no errors.
  - [x] Upgrade Gatsby to the latest version once [issue #1849](https://github.com/gatsbyjs/gatsby/issues/1849) has been resolved.
  - [x] Make sure Prettier is formatting everything in `www`. Make sure `gatsby-node` and `gatsby-config` aren't broken by it. (Add custom rules like Dan has done in the past if things like trailing commas break it.)
  - [x] Fixed all lint errors in `www` and make sure `yarn lint` checks the website directory.
  - [x] Add page favicon
  - [x] Check out [how `react-live` does "scope"](https://github.com/FormidableLabs/react-live#liveprovider-) to see if there's a cleaner way to expose React/ReactDOM/Remarkable to code examples.
  - [x] Replace JIT date formatting with query-based formatting (eg `date(formatString: "MMMM DD, YYYY")`)
  - [x] Markdown anchor links (on `<h3>`) are getting clipped so the left-aligned anchor icon isn't visible.
  - [x] Add error message handling page `/docs/error-decoder.html?invariant=109&args[]=Foo` (blocking on [this issue](https://github.com/gatsbyjs/gatsby/issues/33#issuecomment-317108919))
  - [x] Verify that current approach for "next" and "previous" article links works in all cases
  - [x] Display current React version in header and link to releases page.
  - [x] Migrate remaining global styles to css-modules where possible (eg this can't be done for Prism)
  - [x] Add a styled 404 page
  - [x] Decide what to do about hard-coded colors in `algolia.css` (assuming Algolia is still around)
- [ ] **Pre-deploy checklist (before initial launch)**
  - [ ] Basic browser compatibility test
  - [ ] Setup CI hooks for Netlify to build Gatsby site for PRs (look at Yarn or Gatsby integration)
  - [ ] Spot-check all current URLs are working in new site as well (including redirects)
  - [ ] Accessibility audit. (Flarnie will reach out to someone internally about this.)
  - [ ] Setup reactjs domain
- [ ] **Post-deploy checklist (once Jekyll is gone)**
  - [ ] Delete all of the old Jekyll-specific code
  - [ ] Make sure 404 redirects work
  - [ ] Restructure directories to be easier to browse in GitHub (coordinate with Erik Natagawa)
  - [ ] Remove hard-coded HTML/CSS/JS from `index.md`, `installation.md`
  - [ ] Clean up demo examples in `index.md`
  - [ ] Cleanup sidebar nav entry code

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