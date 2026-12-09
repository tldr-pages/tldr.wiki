The content of tldr pages is openly available under the permissive MIT License. It can be accessed directly by downloading the [contents of this repository](https://github.com/tldr-pages/tldr/archive/main.zip) (there are regularly updated archives available [here](https://github.com/tldr-pages/tldr/releases/latest)), visiting the command pages individually on github.com — for example, here's [the page for the `tar` command](https://github.com/tldr-pages/tldr/blob/main/pages/common/tar.md) — or downloading the [English PDF version](https://github.com/tldr-pages/tldr/releases/latest/download/tldr-book.pdf) (other language PDF versions are [available here](https://github.com/tldr-pages/tldr/releases/latest)).

For a more convenient access, several dedicated **client applications** have been developed for different platforms:

## Web clients

| Author | Source code | Where to find it | Notes |
|--------|-------------|------------------|-------|
| [@rwv](https://github.com/rwv) | [**tldr.inbrowser.app**](https://github.com/InBrowserApp/tldr.inbrowser.app) | Available online and offline (PWA) at [tldr.inbrowser.app](https://tldr.inbrowser.app/)
| DistroWatch | (unavailable) | Available online at [distrowatch.com/dwres.php?resource=man-pages](https://distrowatch.com/dwres.php?resource=man-pages)
| Linux Command Library | (unavailable) | Available online at [linuxcommandlibrary.com/commands](https://linuxcommandlibrary.com/commands) | The descriptions on this site are generated with an LLM and can be incorrect. It is advised to use other sites to confirm the information.
| [@spikethedragon40k](https://github.com/SpikeTheDragon40k) | [**tldr-docker**](https://github.com/spikethedragon40k/tldr-docker) | Self-hosted Docker image: `docker run -d -p 8080:8080 -p 2222:2222 buck40k/tldr-docker` ([guide](https://spikethedragon40k.github.io/tldr-docker/)) | Web GUI, `curl`, `ssh` (one-shot and interactive) and JSON API from one container. Pages baked in for offline use, verified auto-updates. |

## Console clients

### The original client

The [**Node.js client**](https://github.com/tldr-pages/tldr-node-client) was the client that was originally bundled with the tldr-pages project. It has since been moved to a separate repository but remains actively supported by the maintainers of the tldr-pages project. It is [available on NPM](https://www.npmjs.com/package/tldr) and can be installed by running `npm install -g tldr`.


### Official console clients

| Client | Implementation details | Installation instructions |
|--------|------------------------|---------------------------|
| [tldr-pages / tldr-python-client](https://github.com/tldr-pages/tldr-python-client) | Python | PyPI:```pipx install tldr```<br/>ArchLinux: ```pacman -S tldr```<br/>Fedora: ```sudo dnf install tldr```<br/>Snap Store: ```snap install tldr```
| [tldr-pages / tlrc](https://github.com/tldr-pages/tlrc) | Rust | Instructions on the [README](https://github.com/tldr-pages/tlrc#installation)
| [tldr-pages / tldr-c-client](https://github.com/tldr-pages/tldr-c-client) | C | This client is unmaintained, consider using the other two clients.

### Other console clients

| Client | Implementation details | Installation instructions |
|--------|------------------------|---------------------------|
| [tealdeer-rs / tealdeer](https://github.com/tealdeer-rs/tealdeer) | Rust | Debian: ```apt install tealdeer```<br/>Arch: ```pacman -S tealdeer``` <br/> More instructions on [tealdeer documentation](https://tealdeer-rs.github.io/tealdeer/installing.html)
| [superatomic / tldr-man-client](https://github.com/superatomic/tldr-man-client) | Python | PyPI: ```pip install tldr-man```<br/>Homebrew: ```brew install superatomic/tap/tldr-man```
| [kovmir / tinytldr](https://sr.ht/~kovmir/tinytldr/) | C99 | make install
| [ve-nt / outfieldr](https://gitlab.com/ve-nt/outfieldr) | Zig | AUR: ```yay -S outfieldr```
| [principis / tldr-sharp](https://github.com/principis/tldr-sharp) | C# | [platform packages](https://github.com/principis/tldr-sharp/releases) or instructions in [README](https://github.com/principis/tldr-sharp/)
| [lonr / tldr-ts](https://github.com/lonr/tldr-ts) | Node.js | ```npm install -g tldr-ts```
| [jiripospisil / drtl](https://github.com/jiripospisil/drtl) | Zig | ```paru -Sy drtl-bin```
| [dvinciguerra/tldr-cli](https://github.com/dvinciguerra/tldr-cli) | Ruby | ```gem install tldr-cli```

## Mobile clients

| Client | Platform | Installation instructions |
|--------|----------|---------------------------|
| [freesuraj / TLDR](https://github.com/freesuraj/TLDR) | iOS | [TLDR Man Page in App Store](https://appsto.re/sg/IQ0-_.i)

## Application integration

| Application | Language | Source code | Installation instructions |
|------------ |----------|-------------|---------------------------|
| Discord | Python | [allthingslinux / tux](https://github.com/allthingslinux/tux) | Follow the [DEVELOPER.md](https://github.com/allthingslinux/tux/blob/main/DEVELOPER.md) and invoke with `$tldr command`
| Rust/Coreutils | Rust | [uutils/coreutils](https://github.com/uutils/coreutils/) | Coreutils written in Rust documentations uses tldr for the doc. [example](https://uutils.github.io/coreutils/docs/utils/ls.html#examples)
| [VS Code](https://code.visualstudio.com/) | Typescript | [felipemullen/tldr-panel](https://github.com/felipemullen/tldr-panel) | search for `tldr panel` in IDE or download from [Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=felipemullen.tldr-panel)



## Wall of shame

These websites are using LLMs on TLDR pages without crediting the project. The explanations are often inaccurate and riddled with LLM hallucinations.

| Name | Website |
|--------|---------|
| CommandMasters | https://commandmasters.com/
| Forrest | https://forrestcli.com/tools
| Command Examples | https://commandexamples.com/


## Outdated clients

### Unmaintained

These clients have not been updated in 3 years or more so it's safe to assume they are abandoned.

| Author | Source code | Where to find it |
|--------|-------------|------------------|
| [wlemuel / vim-tldr](https://github.com/wlemuel/vim-tldr) | vim / neovim | Instructions on the [README](https://github.com/wlemuel/vim-tldr#installation)
| [iamgodot/py-tldr](https://github.com/iamgodot/py-tldr) | Python | ```pip install py-tldr```
| [HardDie / myTldr](https://github.com/HardDie/myTldr) | Go | ```go get github.com/HardDie/myTldr``` <br/> (or [platform binaries](https://github.com/HardDie/myTldr/releases)) <br/> (supports custom pages directories)
| [skaji / perl-tldr](https://github.com/skaji/perl-tldr) | Perl | ```cpanm App::tldr```
| [rilut / rust-tldr](https://github.com/rilut/rust-tldr) | Rust | ```cargo install tldr```
| [porras / tlcr](https://github.com/porras/tlcr) | Crystal | ```brew install porras/tap/tlcr```
| [pepa65 / tldr-bash-client](https://github.com/pepa65/tldr-bash-client) | Bash | ```L=/usr/local/bin/tldr; sudo wget -qO $L good4.eu/tldr; sudo chmod +x $L```
| [Phuker / multi-tldr](https://github.com/Phuker/multi-tldr 'Yet another python client for tldr-pages/tldr. View tldr pages in multi repo, multi platform, any language at the same time.') | Python | ```pip install multi-tldr```
| [Yakiyo / tilde](https://github.com/Yakiyo/tilde) | Go | ```go get https://github.com/Yakiyo/tilde``` ([pre-built binaries](https://github.com/Yakiyo/tilde/releases))
| [isacikgoz / tldr](https://github.com/isacikgoz/tldr) | Go | ```go get github.com/isacikgoz/tldr/cmd/tldr```
| [hterkelsen / tldr](https://github.com/hterkelsen/tldr) | Dart | ```pub global activate tldr```
| [tldr-pages / extldr](https://github.com/tldr-pages/extldr) (Archived)| Elixir | Instructions on the [README](https://github.com/tldr-pages/extldr/blob/master/README.md)
| [brainmaestro/tldr-php](https://github.com/BrainMaestro/tldr-php) | PHP | ```composer global require brainmaestro/tldr```
| [@ostera](https://github.com/ostera) | [**tldr.jsx**](https://github.com/ostera/tldr.jsx) (archived) | Available online at [tldr.ostera.io](https://tldr.ostera.io/)
| [@TheAshwanik](https://github.com/TheAshwanik) | [**tldr-Jquery-client**](https://github.com/TheAshwanik/tldr-Jquery-client) | Available online at [blog.ashwani.co.in/tldr-Jquery-client](http://blog.ashwani.co.in/tldr-Jquery-client/)
| [@hill](https://github.com/hill) | [**tldr-chrome**](https://github.com/hill/tldr-chrome) | [Discontinued] Browser extension for Google Chrome
| [@piraces](https://github.com/piraces) | [**tldr-extension-browser**](https://github.com/piraces/tldr-extension-browser) | Browser extension, published in the stores for [Google Chrome](https://chrome.google.com/webstore/detail/tldr-pages/fcccijijdgmmcjnifgdhcmepnkcdingf), [Firefox](https://addons.mozilla.org/es/firefox/addon/tldr-pages/), [Edge](https://microsoftedge.microsoft.com/addons/detail/tldr-pages/hbplonhehblpcghgkhnjepdbohbpkoak) and other Chromium based browsers
| [@duckduckgo](https://github.com/duckduckgo) | [**tldr_pages**](https://github.com/duckduckgo/zeroclickinfo-fathead/tree/master/lib/fathead/tldr_pages) (archived) | Sidebar shown on searches such as ["tldr tar"](https://duckduckgo.com/?q=tldr+tar) on the DuckDuckGo search engine
| [@opoet7](https://github.com/opoet7) | [**tldr-persian**](https://github.com/opoet7/opoet7.github.io/tree/main/tldr-persian) | Available online at [https://opoet7.github.io/tldr-persian/](https://opoet7.github.io/tldr-persian/)
| [@finzzz](https://github.com/finzzz/tldr) | [**finzzz/tldr**](https://github.com/finzzz/tldr) (archived) | Available online at https://tldr.finzzz.net/
| [@manualsrepo](https://github.com/manualsrepo) | (unavailable) | Available online at [https://manualsrepo.com/command](https://manualsrepo.com/command)

| Client | Implementation details | Installation instructions |
|---|---|---
| [accatyyc / tldr-man](https://github.com/accatyyc/tldr-man) | man | Instructions on the [README](https://github.com/joelekstrom/tldr-man/blob/master/README.md)
| [anoopengineer / tldr](https://github.com/anoopengineer/tldr)  | Go | ```go get github.com/anoopengineer/tldr``` <br/> (or [Download binaries for Windows, MacOSX and Linux](https://github.com/anoopengineer/tldr/releases))
| [avih / tldr-fmt](https://github.com/avih/tldr-fmt) | POSIX Shell | ```git clone https://github.com/avih/tldr-fmt```
| [edgurgel / tldr_elixir_client](https://github.com/tldr-pages/tldr_elixir_client) (Archived)| Elixir | binaries not yet available
| [pranavraja / tldr](https://github.com/pranavraja/tldr) (Archived)| Go | ```go get github.com/pranavraja/tldr``` <br/> (or [platform binaries](https://github.com/pranavraja/tldr/releases))
| [psibi / tldr-hs](https://github.com/psibi/tldr-hs) | Haskell | ```stack install tldr```
| [YellowApple / tldrb](https://github.com/YellowApple/tldrb) | Ruby | ```gem install tldrb```
| [marchersimon/tldr-cpp](https://github.com/marchersimon/tldr-cpp) | C++ | ```yay -S tldr-cpp-git```
| [hochata/mt](https://codeberg.org/hochata/mt) | Nim | ```nimble install mt```
| [tldrx / tldrx](https://github.com/tldrx/tldrx) | Rust | ```cargo install tldrx```

| Client | Platform | Installation instructions |
|--------|----------|---------------------------|
| [hidroh / tldroid](https://github.com/hidroh/tldroid) | Android | [tldroid on Google Play](https://play.google.com/store/apps/details?id=io.github.hidroh.tldroid)
| [Techno-Disaster / tldr man-pages](https://github.com/Techno-Disaster/tldr-flutter) | Android | tldr man-pages on  [Google Play](https://play.google.com/store/apps/details?id=wtf.technodisaster.tldr), and [F-Droid](https://f-droid.org/packages/wtf.technodisaster.tldr/)
| [mflint / ios-tldr-viewer](https://github.com/mflint/ios-tldr-viewer) | iOS | [tldr-pages in App Store](https://itunes.apple.com/us/app/tldr-pages/id1071725095?ls=1&mt=8)

| Client | Platform | Installation instructions |
|--------|----------|---------------------------|
| [terenceng2010/tldr-electron](https://github.com/terenceng2010/tldr-electron)| Linux, macOS, Windows| electron-packaged binaries at https://github.com/terenceng2010/tldr-electron

| Application | Language | Source code | Installation instructions |
|------------ |----------|-------------|---------------------------|
| Keypirinha | Python | [keypirinha-tldr](https://github.com/ronan696/keypirinha-tldr) | Follow the installation instructions on the [readme page](https://github.com/ronan696/keypirinha-tldr#install).
| Emacs | Emacs Lisp | [kuanyui / tldr.el](https://github.com/kuanyui/tldr.el) | `tldr.el` is now available on [MELPA](https://github.com/milkypostman/melpa)
| [Alfred](https://www.alfredapp.com) | Go | [konoui / alfred-tldr](https://github.com/konoui/alfred-tldr) | Instructions on the [README](https://github.com/konoui/alfred-tldr/blob/main/README.md)
| [Alfred](https://www.alfredapp.com) | Python | [cs1707 / tldr-alfred](https://github.com/cs1707/tldr-alfred)
| [Dash for macOS](https://kapeli.com/dash) / [Zeal](https://zealdocs.org/) | Python | [cvn / tldr-python-dash-docset](https://github.com/cvn/tldr-python-dash-docset) | open `Preferences > Downloads > User Contributed` and find `tldr pages` in the list
| Telegram | JavaScript | [tldr-telegram](https://github.com/fuerbringer/tldr-telegram) | Add the [bot on Telegram](https://t.me/tldr_pages_bot) or [follow the installation instructions](https://github.com/fuerbringer/tldr-telegram#installing--getting-started).
| Discord | C# | [Epictek/tldr-Discord](https://github.com/Epictek/tldr-Discord)
| [Dendron](https://www.dendron.so/) | JavaScript | [kevinslin/seed-tldr](https://github.com/kevinslin/seed-tldr) | [Install](https://wiki.dendron.so/notes/678c77d9-ef2c-4537-97b5-64556d6337f1/) Dendron (VS Code extension), then follow the [Quickstart](https://wiki.dendron.so/notes/6ff8cbb6-e4b8-449b-a967-277b76e4ecef/#quickstart) to add the `dendron.tldr` vault
| [Raycast](https://www.raycast.com) | TypeScript | [raycast/extensions/tldr](https://github.com/raycast/extensions/tree/main/extensions/tldr) | [Install Extension](https://www.raycast.com/pomdtr/tldr) on Raycast Store

### Currently broken clients and integrations

The following clients are under-maintained and were broken, [when we removed the `master` branch](https://github.com/tldr-pages/tldr/issues/9628). When these clients and integrations have been updated to work again, they can be moved back to the tables above.

| Client / integration | Implementation details | Issue / pull request | Installation instructions
|---|---|---|---
| [RosalesJ / tldr-ocaml](https://github.com/RosalesJ/tldr-ocaml) | OCaml | https://github.com/RosalesJ/tldr-ocaml/pull/4 | ```opam install tldr```
| [lord63 / tldr.py](https://github.com/lord63/tldr.py) | Python | https://github.com/lord63/tldr.py/pull/50 | ```pip install tldr.py```
| [kirillseva / tldrrr](https://github.com/kirillseva/tldrrr) | R | https://github.com/kirillseva/tldrrr/pull/1 | ```devtools::install_github('kirillseva/tldrrr')```
| [karthiks-oss / tldr-java-client](https://github.com/karthiks-oss/tldr-java-client) | Java | None | Instructions in the [README](https://github.com/karthiks-oss/tldr-java-client) |
| [raylee / tldr-sh-client](https://github.com/raylee/tldr-sh-client) | POSIX Shell | https://github.com/raylee/tldr-sh-client/pull/54| installation via ```curl``` or manually saving the script
| [k3mist / tldr](https://github.com/k3mist/tldr) | Go | https://github.com/k3mist/tldr/pull/2 | ```go get bitbucket.org/djr2/tldr``` <br/> (or [Downloads (OSX, Linux, Windows)](https://github.com/k3mist/tldr/tree/master/dist))