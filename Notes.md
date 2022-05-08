# Universal

## TODO

* The bash scripts should intelligently determine where they are in the repository using `git rev-parse --show-toplevel`
* We should probably clone source repos for certain things, like [neovim](https://github.com/neovim/neovim)
  * especially if we are periodically pulling the nightly build
* vim trim whitespace? script to do it? (e.g. fix whitespace errors when committing)
* "what's installed" should probably be a configuration, even for sub-installations like extension
  * [example for Visual Studio Code](https://github.com/bodil/vscode-init-script)
    * example [use-package](https://github.com/bodil/vscode-use-package) semantics
  * this *could* depend on [Rust](https://www.rust-lang.org/) if we force it to be installed as a baseline
    * curious what file formats it can parse by default
    * this could make some installation steps common

## Backlog

* Background images? Should we sub-module [vdoer.github.io](https://github.com/vdoer/vdoer.github.io)?
* have some kind of online/offline switch?
* hit GitHub API to make an access token for grip automation?
* ~~install VSCodium from source~~
  * this is not a thing, you can build vscode from source, though
  * install neovim plugin from source (maybe, likely not necessary)
    * at that point we should be installing nvim from source, too

# Windows

## TODO

- [x] make sure neovim config loading isn't broken (check `link_files.ps1`)
- [x] symlink settings.json for Windows like we're now doing for Linux

## Backlog

- [ ] Can we commit our Ctrl+Shift+T shortcut file to [Windows Terminal](https://docs.microsoft.com/en-us/windows/terminal/) in here? Can we create it on the fly maybe?
- [x] Install other system dependencies like Slack, Discord, Firefox, Chrome, VLC, Audacity
- [ ] Automate WSL install(s) and initial VM
- [ ] Windows settings controlled here?
- [x] symlink Windows Terminal profile

# Linux

## Backlog

* install + switch to desired graphical environment and login manager
* perform initial system tweaks (e.g. things done currently in GNOME Tweak Tool)

## Drivers

* Linksys WUSB6300 V2 (according to `lsusb`)
  * https://forums.linuxmint.com/viewtopic.php?t=365733 -> https://forums.linuxmint.com/viewtopic.php?p=2114786#p2114786