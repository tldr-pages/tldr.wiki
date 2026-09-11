# tldr pages

> Simplified and community-driven manpages

## Usage

View the [live demo](https://tldr.inbrowser.app) or run the command from your terminal.

```shell
tldr tar
```

![tldr tar command output](https://raw.githubusercontent.com/tldr-pages/tldr/main/images/tldr-dark.png)

## How do I use it?

> [!TIP]
> For browsing without installing a client on your computer,
> see the web client at <https://tldr.inbrowser.app> (with offline support using PWA).

A popular and convenient way to access these pages on your computer
is to install the official [Node.js client](https://github.com/tldr-pages/tldr-node-client):

```shell
npm install -g tldr
```

Alternatively, you can also use the official [Python client](https://github.com/tldr-pages/tldr-python-client), which can be installed via [pip3](https://pypi.org/project/tldr/) (or [other package managers](https://github.com/tldr-pages/tldr-python-client#installation)):

```shell
pip3 install tldr
```

Linux and Mac users can also install the official [Rust Client](https://github.com/tldr-pages/tlrc) using [Homebrew](https://formulae.brew.sh/formula/tlrc) (or [other package managers](https://github.com/tldr-pages/tlrc#installation) on other operating systems):

```shell
brew install tlrc
```

Then you have direct access to simplified, easy-to-read help for commands, such as `tar`,
accessible through typing `tldr tar` instead of the standard `man tar`.

If you don't want to install any software,
check out the [PDF version](https://github.com/tldr-pages/tldr/releases/latest/download/tldr-book.pdf).

There are also **various other clients** provided by the community,
both for the command line and for other platforms.
For a comprehensive list of clients, head over to our [Wiki](https://github.com/tldr-pages/tldr/wiki/Clients).

### Browsing tldr pages in a terminal window

#### Using `fzf` and `tldr`

An easy way to browse through all the tldr pages is by setting up an alias in your `~/.bashrc` or `~/.zshrc`. For this, `fzf` needs to be in your `PATH`.

```shell
alias tldrview='tldr --list | fzf --preview "tldr {1} --color=always" --preview-window=right,70% | xargs tldr'
```

You can then run `tldrview` to browse through the tldr pages easily.

![tldrview screenshot](https://raw.githubusercontent.com/tldr-pages/tldr/main/images/tldrview-dark.png)

#### Using `tv` and `tldr`

You will need to have both [tv](https://alexpasmantier.github.io/television/) and `tldr` installed.

```shell
tv update-channels    # update the community channels for television which includes tldr
tv tldr               # view the tldr pages
```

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

## Tutorials to get started

- Watch a [video walkthrough](https://youtu.be/pPD5BIulfdQ) on how to contribute to TLDR.

## License

[MIT License]({{site.github}}/blob/master/LICENSE.md)