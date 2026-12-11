---
title: Default image pinned to Tenzir v6
type: change
authors:
  - zedoraps
prs:
  - 11
created: 2026-12-11T10:47:06.504981Z
---

The chart now defaults `image.tag` to `v6` instead of `latest`, and the chart's `appVersion` follows. Tenzir v7 no longer ships `tenzir-node`, so an install that tracks `latest` would pull an image this chart cannot run once v7 becomes the newest release. The `v6` tag keeps following the newest Tenzir v6 release, so you still receive v6 patch releases. If you set `image.tag` yourself, keep it on a v6 version.
