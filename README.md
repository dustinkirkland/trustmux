# Trustmux

**Your terminal, in your pocket.**

Trustmux lets you monitor and interact with your [tmux](https://github.com/tmux/tmux) and [Byobu](https://byobu.org) sessions from any phone browser — privately, over your [Tailscale](https://tailscale.com) network. No relay server. No cloud. Your data stays between your devices.

## Website

**[trustmux.dev](https://trustmux.dev)**

## Install

```bash
# pip
pip install trustmux

# Ubuntu / Debian (via Byobu PPA)
sudo add-apt-repository ppa:byobu/ppa
sudo apt update && sudo apt install byobu

# Homebrew
brew tap dustinkirkland/trustmux
brew install trustmux
```

## The daemon (open source)

The Trustmux daemon lives inside the [Byobu](https://github.com/dustinkirkland/byobu) repository under [`mobile/`](https://github.com/dustinkirkland/byobu/tree/feature/byobu-mobile/mobile). It is open source under the GPL-3.0 license.

## Mobile app (coming soon)

A native Flutter app for iOS and Android is in development, adding full session, window, and pane switching across all your machines.

## Built on

- [tmux](https://github.com/tmux/tmux) — terminal multiplexer
- [Byobu](https://byobu.org) — text window manager and tmux wrapper
- [Tailscale](https://tailscale.com) — secure private networking

## Author

[Dustin Kirkland](https://github.com/dustinkirkland) — maintainer of [Byobu](https://byobu.org)
