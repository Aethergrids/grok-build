# grok-build ZDR documentation

This directory contains the VitePress documentation site for the ZDR-enhanced
grok-build harness.

```bash
npm install
npm run docs:dev
```

Build the production site with:

```bash
npm run docs:build
```

The generated site is written to `.vitepress/dist/`.

Maintainers syncing this fork with upstream should also follow the
[upstream sync checklist](operations/upstream-sync.md). It identifies the ZDR
controls that must be reviewed after upstream refactors and the checks expected
before opening a sync pull request.
