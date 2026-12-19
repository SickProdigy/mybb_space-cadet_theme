# Portfolio screenshots: Space Cadet MyBB Theme

Screenshot capture work is tracked in [issue #73](/sickprodigy/mybb_space-cadet_theme/issues/73).

## What the cover should show

A wide themed forum index with representative forum rows and useful navigation, showing the theme rather than setup or login.

Use a wide **1440×900 or 1600×900** browser viewport with meaningful public or
synthetic example data. Keep the useful product interface readable on a small
portfolio card. Avoid login/install/settings screens, empty dashboards and very
long full-page captures as the primary cover. Show only implemented features.

## Supporting views

`thread.png`: a themed thread/post view with representative demo content. `mobile.png`: an optional phone view as a secondary image. Review the existing `screenshots/space-cadet-index.png`; reuse only if its real capture date/context are known, otherwise recapture.

Keep secondary views purposeful; mobile screenshots belong in the gallery.

## Where images and labels belong

Store the main cover as `docs/screenshots/overview.png` and feature images beside
it. Add relative image links to the README and maintain
`docs/screenshots/manifest.json`. Each entry needs:

- `file`: path relative to the manifest folder.
- `alt`: meaningful description of the actual interface shown.
- `kind: "screenshot"`, actual `captured` ISO date and honest `source_label`
  identifying public-site capture or synthetic local preview.
- Actual `width`, `height` and `sha256` of the committed image bytes.
- `public: true` only after reviewing the image for public use.
- Exactly one approved overview with `primary: true`; supporting images have
  `primary: false`.

The manifest selects the card cover; filenames alone do not. When replacing an
image, update its checksum, dimensions and actual capture date in the same
commit. Never publish credentials, real member sessions, private/customer data
or provider payloads. Do not invent interface states or claim that a synthetic
preview proves live integrations. Generated artwork uses `kind: "illustration"`
and an optional `created` date, never a screenshot capture date.

Document the actual repeatable local browser capture command, fixed viewports,
fully-loaded UI waits and approved demo fixtures when implementing the captures.
Do not add empty or placeholder manifests for images that do not exist.

The [portfolio repository](/sickprodigy/sickprodigy-projects),
`docs/screenshots.md`, contains the canonical schema, templates and importer
commands. Its weekly Monday **06:00 UTC** refresh validates approved files at one
pinned source revision and opens a review PR. README edits alone do not publish
a new image. Keep capture work scoped to this repository; do not deploy or change
public-asset approval merely to satisfy a screenshot issue.
