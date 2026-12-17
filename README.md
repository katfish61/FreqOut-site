# FreqOut

FreqOut is an RF spectrum survey app for iPhone and iPad, made for production
sound on film, TV and theatre. Plug an RTL-SDR dongle into a Raspberry Pi or
Mac running `rtl_tcp` and FreqOut sweeps the UHF band (470–1000 MHz). It shows
what's already transmitting at the venue, so you can pick clear radio-mic
frequencies before you deploy.

**[Get FreqOut on the App Store](https://apps.apple.com/app/id6780006435)**. It's free.

## Features

- **Sweeps:** the full 470–1000 MHz band or any range within it, with a
  spectrum trace, max hold, a waterfall and a per-channel summary on the UK
  DTT channel grid
- **Frequency planning:** checks your planned frequencies for spacing,
  intermodulation, excluded channels, transmitter tuning range and signals
  found in the last sweep, and can auto-assign clear ones
- **Transmitter library:** Lectrosonics, Sennheiser ew G3/G4 and Shure
  ULX-D/QLX-D, plus your own custom ranges
- **Monitor mode:** re-measures your planned frequencies on a loop, or watches
  a live span of about 1.6 MHz in real time
- **Export:** scan files (CSV) for Wireless Workbench and other coordination
  tools

## This repository

This is the source of the FreqOut website, served by GitHub Pages at
**https://katfish61.github.io/FreqOut-site/**.

| Page | What it is |
|---|---|
| [Home](https://katfish61.github.io/FreqOut-site/) | What FreqOut does and how to get it |
| [User Manual](https://katfish61.github.io/FreqOut-site/user-manual.html) | Setup, sweeps, reading the display, frequency coordination |
| [Support](https://katfish61.github.io/FreqOut-site/support.html) | Common issues and contact |
| [Privacy Policy](https://katfish61.github.io/FreqOut-site/privacy.html) | FreqOut collects no personal data |
| [Donate](https://katfish61.github.io/FreqOut-site/donate.html) | Optional support for development |

The app's own source code is kept private.

© 2026 Keith Tunney
