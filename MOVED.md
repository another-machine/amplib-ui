# Moved

This is no longer the canonical source. It now lives in the public-library
monorepo alongside every other `@amplib/*` package, and is published as
**`@amplib/ui`**:

    public-library/packages/amplib-ui/

The stylesheets were renamed on the way, because the package scope already
carries the `amplib` half and Parcel consumers have to spell the filename out
(`@import "npm:@amplib/ui/ui.css"`):

| here                 | there        |
| -------------------- | ------------ |
| `amplib-ui.css`      | `ui.css`     |
| `amplib-docs.css`    | `docs.css`   |
| `amplib-gallery.css` | `gallery.css`|

Do not edit the files here — changes will not reach any consumer. This
directory is kept only so the five commits of history stay reachable; archive
the GitHub repo when you are ready.

*(This file was added as a tombstone. Delete it if you would rather archive the
repo untouched.)*
