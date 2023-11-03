# tldr pages

> Simplified and community-driven manpages

## Usage

View the [live demo](https://tldr.inbrowser.app) or run the command from your terminal.

```shell
tldr tar
```

![tldr tar command output](https://raw.githubusercontent.com/tldr-pages/tldr/main/images/tldr-dark.png)

## Installation

A popular and convenient way to access these pages on your computer is to install the [Node.js client](https://github.com/tldr-pages/tldr-node-client), which is supported by the tldr-pages project maintainers:

```shell
npm install -g tldr
```

Alternatively, you can also use the official [Python client](https://github.com/tldr-pages/tldr-python-client), which can be installed via [pip3](https://pypi.org/project/tldr/).

```shell
pip3 install tldr
```

Or Linux and Mac users can also install the official [Rust Client](https://github.com/tldr-pages/tlrc) using [Homebrew](https://formulae.brew.sh/formula/tlrc):

```shell
brew install tlrc
```

You can also try [[other tldr pages clients|tldr pages clients]].

## Contribute

Fork the project's [GitHub repository](https://github.com/tldr-pages/tldr).

This repository is just that: an ever-growing collection of examples for the most common UNIX / Linux / OSX / SunOS commands.

Just edit any pages from the `pages/` directory and submit a pull request.

Best practices:

- Focus on up to 8 of the most common usages.
- When in doubt, keep new command-line users in mind.
- Introduce examples gradually, from the simplest to more complex ones.
- Don't explain general UNIX concepts.
- Have a look at a few existing pages if you need any help.

Check out the more detailed [Contributing Guidelines](https://github.com/tldr-pages/tldr/blob/main/CONTRIBUTING.md).

## License

[MIT License]({{site.github}}/blob/master/LICENSE.md)