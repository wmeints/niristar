# Niristar

A barebones shell for the [Niri](https://github.com/niri-wm/niri) window
manager. It currently features a basic launcher, and top bar.

## System requirements

- [Wayland](https://wayland.freedesktop.org/)
- [Niri Window manager](https://github.com/niri-wm/niri)
- [Quickshell](https://quickshell.org/)

:warning: I only tested this on Fedora 43 with the Niri window manager. Your milage may vary!

## Getting started

- Clone this repository to your computer.
- Modify `~/.config/niri/config.kdl` include the line `spawn-at-startup "qs" "-c" "<path-to-repo>"`

You can of course manually start the shell with `qs -c <path-to-repo>`. Once you're done, use `pkill qs` to stop the process.

## Documentation

TODO: Describe how things can be configured.
