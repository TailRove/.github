<p align="center">
  <a href="https://tailrove.com/"><img width="100%" src="https://raw.githubusercontent.com/TailRove/.github/main/profile/images/tailrove.png" alt="TailRove — Remote desktop for Mac. Two monitors illustrate a single editing workspace."></a>
</p>

<p align="center">
  <strong><a href="https://tailrove.com/#install">Download for Mac</a></strong> &nbsp; · &nbsp;
  <a href="https://tailrove.com/watch/product-tour/">Watch the tour</a> &nbsp; · &nbsp;
  <a href="https://tailrove.com/">Website</a> &nbsp; · &nbsp;
  <a href="https://github.com/TailRove/TailRove/releases/latest">Latest release</a>
</p>

**TailRove** is a free, open-source Mac app for controlling another Mac running [TailRemote Server](https://tailremote.com/). Connect over Tailscale or a trusted local network. No TailRove account required.

<p align="center">
  <a href="https://github.com/TailRove/.github/blob/main/profile/images/light-discover.png"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/TailRove/.github/main/profile/images/dark-discover.png">
    <img width="48%" src="https://raw.githubusercontent.com/TailRove/.github/main/profile/images/light-discover.png" alt="Discover lists five example Macs and shows which are available over LAN or Tailscale.">
  </picture></a>
  <a href="https://github.com/TailRove/.github/blob/main/profile/images/light-display.png"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/TailRove/.github/main/profile/images/dark-display.png">
    <img width="48%" src="https://raw.githubusercontent.com/TailRove/.github/main/profile/images/light-display.png" alt="Display settings for streaming quality, virtual display refresh rate, HDR and playback.">
  </picture></a>
  <br>
  <sub>Discover and Display settings in TailRove for Mac, shown with example computers.</sub>
</p>

## Work across two Macs

- **[Use both monitors.](https://tailrove.com/multi-monitor-remote-desktop/)** View remote displays side by side or put each in its own window. If the other Mac has one screen, [add a virtual display](https://tailrove.com/virtual-display/).
- **[Send shortcuts to the other Mac.](https://tailrove.com/remote-desktop-keyboard/)** Turn on keyboard capture to switch remote apps with <kbd>⌘</kbd> <kbd>Tab</kbd>, in a window or full screen.
- **Copy and paste between Macs.** Share text and links in either direction. Turn on file transfers to drag files and folders into the viewer.
- **[Listen here.](https://tailrove.com/remote-desktop-audio/)** Play remote audio on your Mac. To silence the other Mac during playback, install TailRove there too and approve Grab Audio.

## Make your first connection

1. **On the Mac you want to control**, start [TailRemote Server](https://tailremote.com/).
2. **On the Mac in front of you**, [install TailRove](https://tailrove.com/#install). You’ll need Apple silicon and macOS 14 or later.
3. Open **Discover** and double-click the other Mac. For local pairing, paste its Direct Network link or passcode when prompted.

Use Direct Network only on a trusted LAN. It sends the passcode over HTTP. [Compare connection options](https://tailrove.com/security/).

Prefer [Homebrew](https://github.com/TailRove/homebrew-tap)?

```sh
brew install --cask tailrove/tap/tailrove
```

[Setup in eight languages](https://tailrove.com/setup/) · [Feature guides](https://tailrove.com/guides/) · [Other platforms](https://tailrove.com/platforms/) · [Get help](https://tailrove.com/support/)

---

TailRove is an independent project. [Mac source](https://github.com/TailRove/TailRove) · [Website source](https://github.com/TailRove/website) · [Release history](https://github.com/TailRove/TailRove/releases)
