# food

The recipes behind food.toshi38.com: one file per ordered week in `weeks/`, pushed here by
[willys-bot](https://github.com/toshi38/willys-bot)'s publish job, and the site's title and
language in `site.json`.

Netlify builds the site from this repository with willys-bot's code (`netlify.toml`), so a pull
request here gets a deploy preview. A week whose pickup has passed is never replaced by the
publish job, so it can be edited here by hand.

To run your own: make an empty repository like this one with a `site.json`, copy
`netlify.toml`, point a Netlify site at it, and set `site.repo` in your household's
`household.json` to its git URL.
