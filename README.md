# rotmgskinslib

A curated library of **1,385 Realm of the Mad God (RotMG) character skin sprites** in PNG format.

---

## Overview

`rotmgskinslib` organizes RotMG character skin assets in a consistent, predictable directory structure so they can be easily referenced, indexed, or served in web apps, bots, and community tools.

## Features

- **1,385 PNG Assets** — Ready-to-use transparent character skin sprites under `skins/`.
- **Consistent Naming Convention** — Files follow the `<id>-<class>-<skin-name>.png` format (for example, `10081-warrior-cyber-cop.png`, `10085-knight-cyber-cop.png`) for straightforward programmatic lookup.
- **Static Hosting Ready** — Lightweight repository structure suitable for GitHub Pages, CDNs, or direct raw URL referencing.

## Tech Stack

- **Assets:** PNG sprite sheets/icons (`skins/`)
- **Web Entry:** Static HTML (`index.html`)

## Setup & Installation

```bash
# Clone the repository
git clone https://github.com/TammyIsStuckInMyOven/rotmgskinslib.git
cd rotmgskinslib
```

## Usage

Reference individual sprites directly from the `skins/` directory using their `<id>-<class>-<skin-name>.png` filename:

```text
skins/
├── 10081-warrior-cyber-cop.png
├── 10083-paladin-cyber-cop.png
├── 10085-knight-cyber-cop.png
└── ... (1,385 files total)
```

You can also serve the directory with any static file server or reference files directly via raw GitHub URLs in Discord bots, wikis, or web tools.
