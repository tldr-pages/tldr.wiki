The **tldr-pages** project is participating in the [Season of Docs 2019](https://developers.google.com/season-of-docs/) program. The following are some ideas for potential projects that technical writers can apply to work on. Feel free to reach out to our community chat room on [Gitter](https://gitter.im/tldr-pages/tldr) for any additional information or clarifications.

### Project: Implement new syntax for pages

#### Summary
The main goal of this project is to modernize and properly specify a complete, extensible and unambiguous syntax for tldr-pages. It is expected that this project would build upon the work initiated in [PR #958](https://github.com/tldr-pages/tldr/issues/958).

#### Context / problem statement
The [current syntax](https://github.com/tldr-pages/tldr/blob/master/CONTRIBUTING.md#markdown-format) of tldr-pages entries was decided early on in the project, and all the different [clients](https://github.com/tldr-pages/tldr#clients) have been implemented based on that loose specification. Unfortunately, this results in several setbacks that have prevented the project to evolve to satisfy needs identified by the community. In particular, the current syntax:
- is quite loose and underspecified, which ironically leads to some rigidity and lack of extensibility, because any improvement requires all the clients to be updated individually
- is based on markdown, but not fully compliant with it; this means pages can't be properly rendered by regular markdown processors and produce semantically meaningful output
- fails to adhere to common command line usage description patterns, e.g. the POSIX [Utility Argument Syntax](http://pubs.opengroup.org/onlinepubs/9699919799/basedefs/V1_chap12.html#tag_12_01) and the specification defined by the [docopt](http://docopt.org/) project
- has quirks such as the need for backticks around commands that make both authoring and reading the pages more cumbersome than necessary.

#### Project goals
Successfully completing this project would entail fulfilling the following goals:
- A well-defined syntax should be specified, that resolves all the issues identified so far with the current syntax, or at least reaches reasonable compromises for conflicting requirements, if there are any.
- The authors and contributors to the major clients (node.js, python, ...) should be contacted to make sure the new syntax is supported.
- All existing pages in the repository should be converted to this new syntax
- The syntax linting rules should be updated or rewritten, to allow automatically assessing pull requests against the new page format.

##### Extended goals
- Clients could simultaneously support both the new and the current syntax, during a transition period.
- The content in the old format should remain available for clients that can't be updated, e.g. by publishing an archive of the old-syntax pages.

#### Relevant links
- [CONTRIBUTING.md § markdown format](https://github.com/tldr-pages/tldr/blob/master/CONTRIBUTING.md#markdown-format): the primary specification of the current syntax
- [style-guide.md](https://github.com/tldr-pages/tldr/blob/master/contributing-guides/style-guide.md): a more detailed description of the current syntax
- [Issues labeled "syntax"](https://github.com/tldr-pages/tldr/labels/syntax): proposed enhancements to the current syntax that hopefully could be addressed once this project is complete.
- [PR #958](https://github.com/tldr-pages/tldr/issues/958): a concrete proposal for such a syntax update. The discussion in that pull request contains many relevant points that this project should address.

#### Required skills
Markdown formatting; basic scripting of repetitive tasks; communication with multiple stakeholders in an open, collaborative ecosystem (client authors, PR submitters, project maintainers, etc.).

#### Potential mentors
- [@mebeim](https://github.com/mebeim)

### Project: Completeness — create missing pages

#### Summary
tldr pages are not limited to the tools available in popular systems (either installed by default or available in the software repositories); that said, comparing completeness against well-known collections of CLI tools is a good way to ensure coverage of the needs of most users.

#### Project goals
The main goal of this project is to reach full parity with various popular sets of CLI tools, and is comprised of several sub-goals:
  - Create all missing pages from the GNU Core Utilities (`coreutils`). Tracked in [#2213](https://github.com/tldr-pages/tldr/issues/2213).
  - Create all missing pages from util-linux. Tracked in [#2214](https://github.com/tldr-pages/tldr/issues/2214).
  - Create all missing pages from the _"[Who needs a GUI?](https://www.networkworld.com/article/3091139/who-needs-a-gui-how-to-live-in-a-linux-terminal.html)"_ article. Tracked in [#1162](https://github.com/tldr-pages/tldr/issues/1162).

##### Extended goals
- Create pages for the individual "page request" issues marked with the [help wanted](https://github.com/tldr-pages/tldr/labels/help%20wanted) label.
- Achieve +90% coverage in the compound coverage meter on [this spreadsheet](https://docs.google.com/spreadsheets/d/1d6fWrgbjxdXcGLLuTKeWW032-UtKFe25U2Lq_isOovE/edit#gid=0) (includes the lists above and several others).
- Implement an automated check to test and report coverage against various lists. Tracked in [#1070](https://github.com/tldr-pages/tldr/issues/1070).
- Merge duplicate pages from `linux/` and `osx/` into `common/` (checking not just for availability, but for compatible interfaces as well — e.g. GNU vs. BSD versions of the same tool).

#### Required skills
Interpreting manpages; experimenting with CLI tools (possibly in multiple systems).

#### Potential mentors
- [@sbrl](https://github.com/sbrl)
- [@pxgamer](https://github.com/pxgamer)

---

*Projects listed below are here for reference and not being considered for the 2019 Season of Docs program.*

---

### Project: Merge the lists of clients on the wiki, the README and the website

#### Summary
There are currently three lists of clients, each maintained independently.
We want the client lists to live at a single place, so that the lists won't get out of sync nor outdated.
The goal is to merge the three lists without losing any relevant information, but keeping it readable.
The final list can live at either of the three existing places, or at a new location (e.g. a new `CLIENTS.md` file).
The existing locations should either embed or link to the unified list.<br/>

Links to the existing lists:
  - README: [tldr-pages/tldr:README.md#clients](https://github.com/tldr-pages/tldr/blob/master/README.md#clients)
  - Wiki: [tldr-pages/tldr/wiki/TLDR-clients](https://github.com/tldr-pages/tldr/wiki/TLDR-clients)
  - Website: https://tldr.sh/#installation

#### Required skills
Markdown formatting; collaborative development using git and GitHub.

#### Potential mentors
- [@waldyrious](https://github.com/waldyrious)
- [@mebeim](https://github.com/mebeim)

### Project: Add links to all existing pages

#### Summary
Pages now support adding a link to the tool's homepage, but many are still lacking it.
The goal of this project is to ensure all pages have a link that people can follow to learn more about the tool and explore more comprehensive documentation.

For reference, see the following PRs where multiple links have been added:
- [#2660](https://github.com/tldr-pages/tldr/pull/2660)
- [#2684](https://github.com/tldr-pages/tldr/pull/2684)

#### Required skills
Web research; collaborative development using git and GitHub.

#### Potential mentors
- [@sbrl](https://github.com/sbrl)

----

*See also the [list of projects](https://github.com/tldr-pages/tldr/wiki/Coding-projects) for the coding programs like GSoC or GCI.*