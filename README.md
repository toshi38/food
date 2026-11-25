# food

The recipes behind food.toshi38.com: one file per ordered week in `weeks/`, pushed here by
[willys-bot](https://github.com/toshi38/willys-bot)'s publish job, and the site's title and
language in `site.json`.

Every push to `main` builds the site with willys-bot's code and deploys it to GitHub Pages
(`.github/workflows/pages.yml`). Run the workflow by hand to pick up a change to the site's code.
A week whose pickup has passed is never replaced by the publish job, so it can be edited here by
hand.

To run your own: make an empty repository like this one with a `site.json`, copy
`.github/workflows/pages.yml`, set the repository's Pages source to GitHub Actions, and set
`site.repo` in your household's `household.json` to its git URL.
