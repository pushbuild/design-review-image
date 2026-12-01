# design-review-image

Source of `ghcr.io/pushbuild/design-review`, the Docker image behind the [design-review](https://github.com/pushbuild/design-review) Claude Code plugin (ui-audit, pagemetrics, optional mockups). The plugin repo holds only Markdown and JSON; the code lives here.

Push to `main` builds `:main` and `:sha-<short>`; a `v1.2.3` tag builds `:1.2.3` and `:latest`.

One-time, by an org owner in the UI (GitHub has no API for it): the package was first published from `pushbuild/design-review`, so give this repo write access at
https://github.com/orgs/pushbuild/packages/container/design-review/settings → Manage Actions access → Add repository → `design-review-image` → Write.
Until then the image workflow here fails with 403 on push; the published tags (1.1.8 and earlier) are unaffected.
