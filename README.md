# @yuyuyuyuyu-dev/html2pdf

[![CI](https://github.com/yuyuyuyuyu-dev/html2pdf/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/yuyuyuyuyu-dev/html2pdf/actions/workflows/ci.yml)
[![CodeQL](https://github.com/yuyuyuyuyu-dev/html2pdf/actions/workflows/github-code-scanning/codeql/badge.svg)](https://github.com/yuyuyuyuyu-dev/html2pdf/actions/workflows/github-code-scanning/codeql)
[![npm publish](https://github.com/yuyuyuyuyu-dev/html2pdf/actions/workflows/npm-publish.yml/badge.svg)](https://github.com/yuyuyuyuyu-dev/html2pdf/actions/workflows/npm-publish.yml)
[![Socket](https://socket.dev/api/badge/npm/package/@yuyuyuyuyu-dev/html2pdf)](https://socket.dev/npm/package/@yuyuyuyuyu-dev/html2pdf)

[![npm version](https://img.shields.io/npm/v/@yuyuyuyuyu-dev/html2pdf)](https://www.npmjs.com/package/@yuyuyuyuyu-dev/html2pdf)
[![npm monthly downloads](https://img.shields.io/npm/dm/@yuyuyuyuyu-dev/html2pdf)](https://www.npmjs.com/package/@yuyuyuyuyu-dev/html2pdf)
[![npm total downloads](https://img.shields.io/npm/dt/@yuyuyuyuyu-dev/html2pdf?label=total%20downloads)](https://www.npmjs.com/package/@yuyuyuyuyu-dev/html2pdf)
[![npm unpacked size](https://img.shields.io/npm/unpacked-size/@yuyuyuyuyu-dev/html2pdf)](https://www.npmjs.com/package/@yuyuyuyuyu-dev/html2pdf)
[![npm last update](https://img.shields.io/npm/last-update/@yuyuyuyuyu-dev/html2pdf?label=last%20published)](https://www.npmjs.com/package/@yuyuyuyuyu-dev/html2pdf)
[![puppeteer-core version](https://img.shields.io/npm/dependency-version/@yuyuyuyuyu-dev/html2pdf/puppeteer-core)](https://www.npmjs.com/package/puppeteer-core)
[![License](https://img.shields.io/npm/l/@yuyuyuyuyu-dev/html2pdf)](https://github.com/yuyuyuyuyu-dev/html2pdf/blob/main/LICENSE)

[![GitHub release](https://img.shields.io/github/v/release/yuyuyuyuyu-dev/html2pdf)](https://github.com/yuyuyuyuyu-dev/html2pdf/releases/latest)
[![GitHub release date](https://img.shields.io/github/release-date/yuyuyuyuyu-dev/html2pdf)](https://github.com/yuyuyuyuyu-dev/html2pdf/releases/latest)
[![Commits since latest release](https://img.shields.io/github/commits-since/yuyuyuyuyu-dev/html2pdf/latest)](https://github.com/yuyuyuyuyu-dev/html2pdf/commits/main)
[![Last commit](https://img.shields.io/github/last-commit/yuyuyuyuyu-dev/html2pdf)](https://github.com/yuyuyuyuyu-dev/html2pdf/commits/main)
[![Commit activity](https://img.shields.io/github/commit-activity/m/yuyuyuyuyu-dev/html2pdf)](https://github.com/yuyuyuyuyu-dev/html2pdf/graphs/commit-activity)
[![Created at](https://img.shields.io/github/created-at/yuyuyuyuyu-dev/html2pdf)](https://github.com/yuyuyuyuyu-dev/html2pdf)

[![Open issues](https://img.shields.io/github/issues/yuyuyuyuyu-dev/html2pdf)](https://github.com/yuyuyuyuyu-dev/html2pdf/issues)
[![Closed issues](https://img.shields.io/github/issues-closed/yuyuyuyuyu-dev/html2pdf)](https://github.com/yuyuyuyuyu-dev/html2pdf/issues?q=is%3Aissue+is%3Aclosed)
[![Open pull requests](https://img.shields.io/github/issues-pr/yuyuyuyuyu-dev/html2pdf)](https://github.com/yuyuyuyuyu-dev/html2pdf/pulls)
[![Closed pull requests](https://img.shields.io/github/issues-pr-closed/yuyuyuyuyu-dev/html2pdf)](https://github.com/yuyuyuyuyu-dev/html2pdf/pulls?q=is%3Apr+is%3Aclosed)
[![Contributors](https://img.shields.io/github/contributors/yuyuyuyuyu-dev/html2pdf)](https://github.com/yuyuyuyuyu-dev/html2pdf/graphs/contributors)
[![Stars](https://img.shields.io/github/stars/yuyuyuyuyu-dev/html2pdf)](https://github.com/yuyuyuyuyu-dev/html2pdf)
[![Forks](https://img.shields.io/github/forks/yuyuyuyuyu-dev/html2pdf)](https://github.com/yuyuyuyuyu-dev/html2pdf/forks)
[![Watchers](https://img.shields.io/github/watchers/yuyuyuyuyu-dev/html2pdf)](https://github.com/yuyuyuyuyu-dev/html2pdf)

[![Top language](https://img.shields.io/github/languages/top/yuyuyuyuyu-dev/html2pdf)](https://github.com/yuyuyuyuyu-dev/html2pdf)
[![Code size](https://img.shields.io/github/languages/code-size/yuyuyuyuyu-dev/html2pdf)](https://github.com/yuyuyuyuyu-dev/html2pdf)
[![Repository size](https://img.shields.io/github/repo-size/yuyuyuyuyu-dev/html2pdf)](https://github.com/yuyuyuyuyu-dev/html2pdf)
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
