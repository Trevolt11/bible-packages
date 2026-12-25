# Bible packages

Public-domain Bible versions packaged for the reader app. Each release holds
`catalog.json` and one compressed package per version
(`<id>-<revision>.sqlite.zlib`: a SQLite file compressed with zlib/DEFLATE).
The app reads the catalog from the latest release, checks each download's
size and SHA-256, and installs it.

| ID | Version | Language | Source | License |
|----|---------|----------|--------|---------|
| rvr1909 | Reina-Valera 1909 | es | [eBible.org spaRV1909](https://ebible.org/spaRV1909/) | Public domain |
| bes | La Biblia en Español Sencillo | es | [eBible.org spabes](https://ebible.org/spabes/) (AudioBiblia.org) | Public domain |
| web | World English Bible | en | [eBible.org](https://ebible.org/) | Public domain |
| bsb | Berean Standard Bible | en | [eBible.org engbsb](https://ebible.org/engbsb/) (BSB Publishing) | Public domain |
| kjv | King James Version | en | [eBible.org](https://ebible.org/) | Public domain |
| asv | American Standard Version | en | [eBible.org eng-asv](https://ebible.org/eng-asv/) | Public domain |
| ylt | Young's Literal Translation | en | [eBible.org engylt](https://ebible.org/engylt/) | Public domain |

Packages are built with `bible-pack` (`bible-pack catalog --previous` keeps
the revision and URL of unchanged packages, so a new release only adds what
changed).
