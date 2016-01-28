_TL;DR pages are distributed under [MIT license](https://github.com/tldr-pages/tldr/blob/master/LICENSE.md), so you are free to implement clients for any platform. There is already a long [[list of clients|TLDR-clients]]._

## Architecture

- The pages should be stored in a [pages](https://github.com/tldr-pages/tldr/tree/master/pages) folder.
- Within that folder there should be a subfolder for each supported platform.
- Commands common for all platforms are listed in [common](https://github.com/tldr-pages/tldr/tree/master/pages/common) folder.

Client should not load pages directly from the Github API, which has [rate limits](https://developer.github.com/v3/#rate-limiting). Instead they should load the page archive and/or page index from the static site [tldr-pages.github.io](http://tldr-pages.github.io/):
- Pages archive is available at [tldr-pages.github.io/assets/tldr.zip](tldr-pages.github.io/assets/tldr.zip)
- Pages index is available at [tldr-pages.github.io/assets/index.json](tldr-pages.github.io/assets/index.json)

## Recommendations

We recommend that clients follow the same standards.

- It should have installation instructions and setup requirements
- It should list supported features