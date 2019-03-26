The following are some ideas for potential projects to submit to the [Season of Docs](https://developers.google.com/season-of-docs/) program.

# Content projects

### Move duplicate pages from `linux/` and `osx/` into `common/`
- **Summary**:
- **Required skills**:
- **Difficulty**:
- **Potential mentors**: [@pxgamer](https://github.com/pxgamer)?

### Implement new syntax for pages
- **Summary**: (WIP) see [#958](https://github.com/tldr-pages/tldr/issues/958)
- **Required skills**:
- **Difficulty**:
- **Potential mentors**: [@waldyrious](https://github.com/waldyrious)

### Merge the lists of clients on the wiki, the README and the website
- **Summary**:
  - README: https://github.com/tldr-pages/tldr/blob/master/README.md#clients
  - Wiki: https://github.com/tldr-pages/tldr/wiki/TLDR-clients
  - Website: https://tldr.sh/#installation
- **Required skills**:
- **Difficulty**:
- **Potential mentors**: [@waldyrious](https://github.com/waldyrious)

### Completeness: create missing pages
- **Summary**:
  - [#2213](https://github.com/tldr-pages/tldr/issues/2213) (GNU Core Utilities);
  - [#2214](https://github.com/tldr-pages/tldr/issues/2214) (util-linux);
  - [#1162](https://github.com/tldr-pages/tldr/issues/1162) ("Who needs a GUI?" article)
  - individual "page request" issues marked with the [help wanted](https://github.com/tldr-pages/tldr/labels/help%20wanted) label. Potential scope for writing code to check coverage against lists (#1070), but this is not required.
- **Required skills**:
- **Difficulty**:
- **Potential mentors**: [@sbrl](https://github.com/sbrl)

# Coding projects

### Implement multi-language support for clients
- **Summary**: The node client does not have the ability to show pages from different languages. We already have the translated pages in our repo. The client just needs to consume the language info and show the correct page. Please see https://github.com/tldr-pages/tldr/blob/master/CLIENT-SPECIFICATION.md#language for more info on how to consume this information.
- **Required skills**: Node, JS
- **Difficulty**: Easy
- **Potential mentors**: [@agnivade](https://github.com/agnivade) for node client

### Convert the linter from lex/yacc to ____
- **Summary**: Convert our current unmaintainable into something that's more maintainable and understood by more people. It is suggested that [this npm package](https://www.npmjs.com/package/nearley) be investigated as a starting point, but using Javascript is not required.
- **Required skills**: knowledge of lexing/parsing (very useful)
- **Difficulty**: challenging
- **Potential mentors**: [@sbrl](https://github.com/sbrl)

