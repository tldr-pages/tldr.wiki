_tldr pages are distributed under [MIT license](https://github.com/tldr-pages/tldr/blob/master/LICENSE.md), so you are free to implement clients for any platform. There is already a long [list of clients](https://github.com/tldr-pages/tldr#how-do-i-use-it)._

## Architecture

- The pages should be stored in a [pages](https://github.com/tldr-pages/tldr/tree/main/pages) folder.
- Within that folder, there should be a subfolder for each supported platform.
- Commands common for all platforms are listed in the [common](https://github.com/tldr-pages/tldr/tree/main/pages/common) folder.

Clients should not load pages directly from the GitHub API, which has [rate limits](https://developer.github.com/v3/#rate-limiting). Instead, they should load the page archive and/or page index from the static site https://tldr.sh:
- Pages archive is available at [tldr.sh/assets/tldr.zip](https://tldr.sh/assets/tldr.zip).
- Pages index is available at [tldr.sh/assets/index.json](https://tldr.sh/assets/index.json).

## Recommendations

We recommend that clients follow the same standards.

- It should have installation instructions and setup requirements.
- It should list supported features.
- It should follow the [full client specification](https://github.com/tldr-pages/tldr/blob/master/CLIENT-SPECIFICATION.md).