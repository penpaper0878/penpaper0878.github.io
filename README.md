# penpaper0878.github.io

This repository only redirects. Its one job is to answer the addresses on
`penpaper0878.github.io` that no other site does, so nobody lands on GitHub's
"There isn't a GitHub Pages site here" page:

| Address | Goes to |
| --- | --- |
| `penpaper0878.github.io` | the writings |
| `…/instatements/…` (the repository's old name) | the same page under the current name |
| `…/my-writings/…` (wrong capitals) | the same page, spelled correctly |
| anything else unknown | the writings |

`404.html` and `index.html` are the same file. They ask GitHub for the current
name of the writings repository by its id, which never changes, so a future
rename needs no change here.

Before sending anyone on, the page checks that GitHub is actually serving the
writings. If it is not (it stopped once, in November 2026), the page says so,
keeps checking every 20 seconds, and opens the writings — the same piece — as
soon as they are back.

`instatements/sw.js` and `instatements/writings/sw.js` retire the offline
workers browsers still keep for the old address.

`.github/workflows/site-watchdog.yml` checks every three hours that GitHub is
serving this page, and asks GitHub to rebuild it if not. If that fails, GitHub
emails you about a failed run. The writings repository has a watchdog of its
own.

Nothing here needs editing. Do not delete this repository: the old address
would start showing 404 again.
