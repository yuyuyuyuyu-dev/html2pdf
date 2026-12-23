# @yuyuyuyuyu-dev/html2pdf

[![CI](https://github.com/yuyuyuyuyu-dev/html2pdf/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/yuyuyuyuyu-dev/html2pdf/actions/workflows/ci.yml)
[![npm publish](https://github.com/yuyuyuyuyu-dev/html2pdf/actions/workflows/npm-publish.yml/badge.svg)](https://github.com/yuyuyuyuyu-dev/html2pdf/actions/workflows/npm-publish.yml)
[![npm version](https://img.shields.io/npm/v/@yuyuyuyuyu-dev/html2pdf)](https://www.npmjs.com/package/@yuyuyuyuyu-dev/html2pdf)
[![npm last update](https://img.shields.io/npm/last-update/@yuyuyuyuyu-dev/html2pdf?label=last%20published)](https://www.npmjs.com/package/@yuyuyuyuyu-dev/html2pdf)
[![puppeteer-core version](https://img.shields.io/npm/dependency-version/@yuyuyuyuyu-dev/html2pdf/puppeteer-core)](https://www.npmjs.com/package/puppeteer-core)
[![License](https://img.shields.io/npm/l/@yuyuyuyuyu-dev/html2pdf)](https://github.com/yuyuyuyuyu-dev/html2pdf/blob/main/LICENSE)
[![Last commit](https://img.shields.io/github/last-commit/yuyuyuyuyu-dev/html2pdf)](https://github.com/yuyuyuyuyu-dev/html2pdf/commits/main)
[![Top language](https://img.shields.io/github/languages/top/yuyuyuyuyu-dev/html2pdf)](https://github.com/yuyuyuyuyu-dev/html2pdf)
[![Checked with Biome](https://img.shields.io/badge/checked_with-Biome-60a5fa?logo=biome)](https://biomejs.dev)
[![Renovate enabled](https://img.shields.io/badge/renovate-enabled-brightgreen?logo=renovate)](https://docs.renovatebot.com)
[![Conventional Commits](https://img.shields.io/badge/Conventional%20Commits-enabled-fe5196?logo=conventionalcommits)](https://www.conventionalcommits.org)

`@yuyuyuyuyu-dev/html2pdf` converts HTML to PDF using Chromium.

## Prerequisites

Node.js, Chromium

**e.g.**

```bash
pkg install -y x11-repo
pkg install -y nodejs chromium
```

## Usage

```bash
npx @yuyuyuyuyu-dev/html2pdf --chromium-path {Chromium path} --src {Source HTML file path} --dest {Destination PDF path}
```

**e.g.**

```bash
npx @yuyuyuyuyu-dev/html2pdf --chromium-path "$(type -p chromium-browser)" --src ~/storage/downloads/index.html --dest ~/storage/downloads/output.pdf
```

## License

MIT License
