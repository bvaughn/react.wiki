## Fixes needed for the new Gatsby Docs site

#### All Pages

Owner | Size | Description
:---:|:---:|:---
- | S | Ensure that "#algolia-doc-search" has ARIA child-role "textbox"
- | ? | Ensure that "#algolia-doc-search" has 'aria-labelledby' that references something which doesn't exist.
- | ? | On any page with code samples - some of the colors don't provide enough contrast.

#### Home Page

Owner | Size | Description
:---:|:---:|:---
- | S | Need more contrast between font color and background in 'Result' header on examples.

#### Docs Page

Owner | Size | Description
:---:|:---:|:---
- | S | On "Docs > Installation" tab buttons need more contrast between font color and background.

#### Community Page

**Note:** Community page also has an issue with videos not showing up. See checklist item on [main Gatsby checklist](https://github.com/bvaughn/react/wiki/Gatsby-check-list).

Owner | Size | Description
:---:|:---:|:---
- | M | On "Community > Where to get support" the "twitter-timeline" link renders with no text content. Needs some text content.
- | S | On "Community > Conferences" there somewhere is a link that says "React.js Conf 2015 Keynote - Introducing React Native" with low contrast.
- | S | On "Community > Conferences" there is an iframe that needs a title.
- | S | On "Community > Videos" all video title links need more color contrast.
- | S | On "Community > Videos" all video iframes need a title attribute.
- | S | On "Community > Videos" image under "Going big with React" needs alt text.
- | M | On "Community > Videos" there are three links with no text - hard to see where 2/3 are.


#### N Page

Owner | Size | Description
:---:|:---:|:---
- | S | Ensure that *.netlify.com and reactjs.org are added to the Typekit domains whitelist for "vqa1hcx"
- | S | Accessibility audit. (Flarnie will reach out to someone internally about this.)