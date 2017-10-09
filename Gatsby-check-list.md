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