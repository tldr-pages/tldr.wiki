TL:DR pages are distributed under [MIT license](https://github.com/tldr-pages/tldr/blob/master/LICENSE.md), so you are free to implement client for any platform which supports this. There is already a long [[list of clients|TLDR-clients]].

## Architecture

- The pages are stored in [pages](https://github.com/tldr-pages/tldr/tree/master/pages) folder.
- Each subfolder contains commands available on the given platform.
- Commands common for all platforms are listed in [common](https://github.com/tldr-pages/tldr/tree/master/pages/common) folder.

Client should not load pages directly from Github API, which has [rate limits](https://developer.github.com/v3/#rate-limiting). Instead you should load page archive or page index from a static site [tldr-pages.github.io](http://tldr-pages.github.io/):
- Pages archive is available at [tldr-pages.github.io/assets/tldr.zip](tldr-pages.github.io/assets/tldr.zip)
- Pages index is available at [tldr-pages.github.io/assets/index.json](tldr-pages.github.io/assets/index.json)

## Recommendations

We recommend that clients follow the same standards.

- It should have installation instructions and setup requirements
- It should list supported features