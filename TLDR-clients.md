TLDR pages database is available on MIT License. Therefore it allows all sorts of clients to work with it.

## Web clients

| Client | Installation instructions |
|--------|---------------------------|
| [ostera / tldr.jsx](https://github.com/ostera/tldr.jsx) | See it live on [tldr.ostera.io](https://tldr.ostera.io/) |
| [TheAshwanik / tldr-Jquery-client](https://github.com/TheAshwanik/tldr-Jquery-client) | See it live on [blog.ashwani.co.in/tldr-Jquery-client/](http://blog.ashwani.co.in/tldr-Jquery-client/) |
| [DuckDuckGo](https://github.com/duckduckgo/zeroclickinfo-fathead/tree/master/lib/fathead/tldr_pages) | Search for a page, e.g. [tldr tar](https://duckduckgo.com/?q=tldr+tar&atb=v33-7__&ia=about&iax=1) |
| [hill / tldr-chrome](https://github.com/hill/tldr-chrome) | Install on the [Chrome Web Store](https://chrome.google.com/webstore/detail/tldr-chrome/nnmlddkpgoecicoallmimonoboialpap) |

## Console clients

[Node.js client](https://github.com/tldr-pages/tldr-node-client) is historically the first one, and it still remains actively supported. 

| Client | Implementation details | Installation instructions |
|--------|------------------------|--------------|
| [anoopengineer / tldr](https://github.com/anoopengineer/tldr)  | Go Lang | ```go get github.com/anoopengineer/tldr``` <br> (or [Download binaries for Windows, MacOSX and Linux](https://github.com/anoopengineer/tldr/releases)) |
| [dbrgn / tealdeer](https://github.com/dbrgn/tealdeer) | Rust | ```cargo install tealdeer``` |
| [hterkelsen / tldr ](https://github.com/hterkelsen/tldr) | Dart | ```pub global activate tldr``` |
| [kirillseva / tldrrr](https://github.com/kirillseva/tldrrr) | R | not available yet |
| [k3mist / tldr](https://github.com/k3mist/tldr)  | Go Lang | ```go get bitbucket.org/djr2/tldr``` <br> (or [Downloads (OSX, Linux, Windows)](https://github.com/k3mist/tldr/tree/master/dist)) |
| [lord63 / tldr.py](https://github.com/lord63/tldr.py) | Python | ```pip install tldr.py``` |
| [porras / tlcr](https://github.com/porras/tlcr) | Crystal | ```brew install porras/tap/tlcr``` |
| [pranavraja / tldr](https://github.com/pranavraja/tldr)  | Go Lang | ```go get github.com/pranavraja/tldr``` <br> (or [platform binaries](https://github.com/pranavraja/tldr/releases)) |
| [raylee / tldr](https://github.com/raylee/tldr) | Portable /bin/sh | installation via ```curl``` or manually saving the script |
| [RosalesJ / tldr-ocaml](https://github.com/RosalesJ/tldr-ocaml) | OCaml | ```opam install tldr``` |
| [rilut / rust-tldr ](https://github.com/rilut/rust-tldr) | Rust | ```cargo install tldr``` |
| [shoichikaji / perl-tldr](https://github.com/shoichikaji/perl-tldr) | Perl | ``` cpanm -nq App::tldr ``` |
| [edgurgel / tldr_elixir_client](https://github.com/tldr-pages/tldr_elixir_client) | Elixir | binaries not yet available |
| [tldr-pages / tldr-cpp-client](https://github.com/tldr-pages/tldr-cpp-client) | C++ | Brew: ```brew install tldr```<br>Macports: ```port install tldr-cpp-client``` |
| [tldr-pages / tldr-node-client](https://github.com/tldr-pages/tldr-node-client) | Node.js | ```npm install -g tldr``` |
| [tldr-pages / tldr-python-client](https://github.com/tldr-pages/tldr-python-client) | Python | ```pip install tldr``` |
| [YellowApple / tldrb ](https://github.com/YellowApple/tldrb) | Ruby | ```gem install tldrb``` |
| [accatyyc / tldr-man ](https://github.com/accatyyc/tldr-man) | man | not available yet |
| [brainmaestro/tldr-php](https://github.com/BrainMaestro/tldr-php) | PHP | ```composer global require brainmaestro/tldr``` |
| [principis / tldr-sharp](https://github.com/principis/tldr-sharp) | C# | installation via script |
| [isacikgoz / tldr](https://github.com/isacikgoz/tldr)  | Go Lang<br> (interactive) | ```go get -u github.com/isacikgoz/tldr``` <br> (or [Download binaries for Windows, MacOSX and Linux](https://github.com/isacikgoz/tldr/releases)) |

## Mobile clients

| Client | Platform | Installation instructions |
|--------|----------|---------------------------|
| [gianasista / tldr-viewer](https://github.com/gianasista/tldr-viewer)| Android  | [tldr-viewer on Google Play](https://play.google.com/store/apps/details?id=de.gianasista.tldr_viewer) |
| [hidroh / tldroid](https://github.com/hidroh/tldroid) | Android  | [tldroid on Google Play](https://play.google.com/store/apps/details?id=io.github.hidroh.tldroid) |
| [freesuraj / TLDR](https://github.com/freesuraj/TLDR) | iOS  | [TLDR Man Page in App Store](https://appsto.re/sg/IQ0-_.i) |
| [mflint / ios-tldr-viewer](https://github.com/mflint/ios-tldr-viewer) | iOS  | [tldr-pages in App Store](https://itunes.apple.com/us/app/tldr-pages/id1071725095?ls=1&mt=8) |

## Desktop clients
| Client | Platform | Installation instructions |
|--------|----------|---------------------------|
| [terenceng2010/tldr-electron](https://github.com/terenceng2010/tldr-electron)| Linux,Mac,Windows| electron-packaged binaries at https://github.com/terenceng2010/tldr-electron  |

## Docker clients

| Client | Platform | Installation instructions |
|--------|----------|---------------------------|
| [tldr-docker](https://github.com/nutellinoit/tldr-docker) | [Docker](https://hub.docker.com/r/nutellinoit/tldr) | `alias tldr='docker run --rm -it -v ~/.tldr/:/root/.tldr/ nutellinoit/tldr'` |

## Application integration

| Application | Repo | Installation instructions |
|-------------|------|---------------------------|
| [Alfred](https://www.alfredapp.com) | [cs1707 / tldr-alfred](https://github.com/cs1707/tldr-alfred) | |
| [Dash for OSX](https://kapeli.com/dash) | [Moddus / tldr-python-dash-docset](https://github.com/Moddus/tldr-python-dash-docset) | open `Preferences` / `Downloads` / `User Contributed` <br> find `tldr pages` in the list |
| Emacs       | [kuanyui / tldr.el](https://github.com/kuanyui/tldr.el) | `tldr.el` is now available on [MELPA](https://github.com/milkypostman/melpa) |
| [Zeal](https://zealdocs.org/) | [Moddus / tldr-python-dash-docset](https://github.com/Moddus/tldr-python-dash-docset) | |

## Bots

| Platform | Language | Repo | Installation instructions | 
|----------|----------|------|---------------------------|
| Slack    | Rust     | [tldr-slack-bot](https://github.com/ex0dus-0x/tldr-slack-bot) | Add a [bot user](https://api.slack.com/bot-users) to workspace, obtain API key, compile repository with `cargo` and execute. |
| Telegram    | JavaScript     | [tldr-telegram](https://github.com/fuerbringer/tldr-telegram) | Add the [bot on Telegram](https://t.me/tldr_pages_bot) or [follow the installation instructions](https://github.com/fuerbringer/tldr-telegram#installing--getting-started). |