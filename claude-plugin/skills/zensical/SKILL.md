---
name: zensical
description: Organize and maintain Zensical documentation, including nested navigation, section landing pages, Markdown links, assets, and local build validation.
---

# Zensical

Find the project's configuration and pinned Zensical version before editing.
Read `docs_dir`, `nav`, and the enabled theme features, then use the project's existing build command.
Select the intended configuration with `-f` when the repository builds multiple sites.

## Navigation and page paths

- Without an explicit `nav`, Zensical derives the sidebar from the source tree.
  When `nav` is explicit, add nested sections there and write paths relative to `docs_dir`.
  Grouping existing entries can improve the sidebar while preserving every source path and incoming link.
- To make a section name open its overview, add `navigation.indexes` to the existing theme features and put that section's `index.md` first in its navigation list.
  `README.md` can also serve as a section index.
  Check other sections with existing index pages, since the feature applies site-wide and is incompatible with `toc.integrate`.
- Use relative Markdown source links such as `../setup.md#install` and relative image paths such as `assets/empty-state.png`.
  Keep topic-specific figures and prototypes near their page and link to shared assets at their existing source.
  If paths change, check incoming and outgoing links, anchors, image references, navigation entries, and consumers outside Markdown.

## Verify locally

Build with the pinned version and inspect warnings, even if the build exits successfully.
Use strict mode when the project expects a warning-free build.
Open the affected pages in the rendered site and verify sidebar grouping, landing page targets, links, and assets.
If a second reader also renders these files, check it separately.

In the tuile repository, `zensical.toml` builds the local internal wiki from `docs/`.
Use `mise run docs-build` for the local build with its catalog and diagram prerequisites.
Check navigation in the tuile wiki as well as the static preview.
The public guide uses `guide.zensical.toml` and `docs/guide/`.
Keep the internal wiki local and use the guide configuration for public guide changes.

Official references include [Navigation](https://zensical.org/docs/setup/navigation/), [Markdown links](https://zensical.org/docs/authoring/markdown/#linking-between-pages), and [Build validation](https://zensical.org/docs/setup/validation/).
