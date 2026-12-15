---
name: migrate
description: >-
  Migrate a project (a root) from one version of the Eidos standard to another: "migrate our specs to Eidos 5.3", "we bumped the standard, update the folder", "these specs are on the old format". Migrations are non-sequential: diff the source and target snapshots directly and apply the net change.
---

# Eidos Migrate

A migration is a diff between two standard snapshots, applied to the project. Go straight from the source to the target; never step through intermediate versions.

## Facilitate, don't bulldoze

It is still the owner's folder. Propose the plan, show what will change, and never silently drop content: where the target removes a field or section holding real information, surface it and ask where it goes. Custom properties, the Vocabulary, reshaped templates, every `properties.tools.<tool>` block, every region, and everything under `.eidos/plugins/` are the owner's or a tool's and are carried across untouched.

## What you read

Committed copies in this folder, synced by `scripts/sync-skills.sh`:

- `versions/vX.Y.Z.md`: every released standard. A migration needs both endpoints.
- `versions/MIGRATIONS.md`: the worked hop for each release, newest first. Read the ones spanning your endpoints.
- `versions/README.md`: one line per release, for finding the source by its fingerprint.
- `EIDOS.md`: the current standard, the usual target.
- `seeds/`: for a pre-3.0 project that needs a framework installed.

If a snapshot is missing, say so. Never fabricate a version's contract.

## Procedure

1. **Target.** The current `EIDOS.md` unless told otherwise.

2. **Source.** Read the version from the framework document: `.eidos/Framework.yaml` (5.0.0+), `_eidos/Framework.md` (4.2 to 4.7), `_eidos/Registry.md` (4.1), `.eidos/Registry.md` (3.0 to 4.0). Pre-3.0 projects have no structure directory; fingerprint the files (`last_validated` and `## Behavior` are 1.x; `created`/`modified` with `AC{n}` labels are 2.x) and confirm with the owner. `versions/README.md` has the rest.

3. **Diff the snapshots** across four concerns: the structure layer (its name and files), properties (added, removed, renamed, re-valued), templates (sections renamed, merged, split, added, removed), and layout (the project, folders, generated files). Diffing the endpoints resolves a field renamed twice to its net state on its own.

4. **Write the plan**: each transform per concern, and every point needing a human decision. Show it before touching files.

5. **Apply, in order.**
   - The structure layer first. A project with none gets a seed installed whole (ask which; across a device bridge, send the files with the file-delivery tool in one call, never re-typed or archived). A project with one has its directory and document renamed to the target's names, then only the standard's properties (`core`) rewritten.
   - Each blueprint: map frontmatter onto the target's Properties, drop removed fields after surfacing their content, add newly required ones as stubs, restructure the body to the target variant's template with new sections as flagged empty stubs.
   - Structural changes across the folder (renamed keys, moved folders).
   - Set `eidos_version` in the framework document.

6. **Validate** with the `eidos` pass against the target and report gaps as suggestions.

7. **Report** per file: what changed, what carried over, what still needs a decision.

## Recent hops in one line each

Full detail in `versions/MIGRATIONS.md`.

- **5.17.0**: a project may carry its own `id` in `Framework.yaml`, and a link to another project is `eidos://<id>/<path>`, with that project's name in its text. Set the version; nothing moves. A relative path leaving the project for another may become an `eidos://` link once the other project has an `id`; one naming its own project becomes the relative path.
- **5.16.0**: a Date or Date & time property may carry `stamp` (`created` | `modified`), the date a tool keeps for you. Set the version; a tool's own stamping (the Linter's `on_save`, `eidosmd: { new: today }` on a date) may move onto the row.
- **5.15.0**: settings move under `eidos`; `variant` becomes `eidos.variant`, the page's look (`icon`, `color`) and `header` join it, and `id`, `title`, `summary`, `variant`, `eidos` are reserved. Set the version, rewrite the core block (`eidos` replaces `variant`), move each top-level `variant` into `eidos.variant` changing nothing else; a file holding both with different values and a framework property named after a reserved name are the owner's.
- **5.14.0**: additive; `variant: none` opts a blueprint out of a default, `default_variant: none` a folder, and `none` is never a variant's name. Set the version and rewrite the core block; rename a variant named `none` with the owner.
- **5.13.1**: prose only; bump.
- **5.13.0**: additive; a template is opt-in, so a blueprint with no `variant` and no default conforms and a collection may declare no variants. Set the version; nothing else moves.
- **5.12.0**: mechanical; a collection's folders nest to any depth and a blueprint may sit beside them, and a category is a folder. Move `grouping` to `label`, `folder_property`, and `folders`, writing `loose_files: false` and `undeclared_folders: false` where a collection had a grouping; rewrite the standard properties; the next index build writes `folder` for `group`. A `category` Vocabulary row is the owner's.
- **5.11.0**: additive; a top-level doc may open with frontmatter (`id` and the properties whose `applies_to` names `top_level`), and `all` still means every collection. Set the version; giving the docs ids is the owner's choice.
- **5.10.0**: additive; a `folders` entry, a category, and a variant may carry `title`, and Title Case is deprecated, still valid. Set the version; moving a project off Title Case is the owner's choice, through `eidos configure:naming`.
- **5.9.0**: prose only; a collection's groups are now called categories, the `variant` property's meaning says its category's default, and the seeds' grouping properties say category (the `grouping` and `groups` keys and the index's `group` stay). Bump; rewrite the standard properties; offer the seed's new meanings where a project still carries the 5.8.0 wording word for word.
- **5.8.0**: prose only; the Terms table names the Core, the layout shows `<Project>/` with no default folder, and the prose says standard properties (the `core` key stays). Nothing a project holds changes. Bump.
- **5.7.0**: prose only; a root is now called a project, and nothing a project holds changes. Bump; offer to refresh the seed's comments in `Framework.yaml` where they still read as the 5.6.0 seed wrote them.
- **5.6.0**: additive. Object joins the property types; `options` on one is a fault. A row with a type outside the seven (matched in any case) is now a fault: offer the nearest, Object for a mapping, and ask. Offer `eidosmd: { new: today }` on the date rows of a root that uses the eidos CLI.
- **5.5.0**: a collection with no variant marked `default: true` no longer falls back to its first; mark the first `default: true` in every collection that relied on it. A group may now name its own `default_variant`; nothing sets one. The `.eidos/.gitignore` notes say local where they said personal; offer the new wording, nothing reads it. The framework-owner role leaves the standard; a root that keeps `roles/framework-owner.md`, or a `me.md` naming it, still conforms.
- **5.4.0**: `type` on a folder entry becomes `owned_by`: `type: collection` is `owned_by: "@eidos/collections"` (quoted; `@` cannot start a plain YAML scalar), `type: assets` and `type: other` drop the key and keep the folder as the owner's. A folder a tool manages may name it, `owned_by: "@<tool>/<kind>"`, only when the tool says so; never invent one. Add `plugins/*/local/` to `.eidos/.gitignore` under `plugins/*/local.yaml`.
- **5.3.0**: `collections:` becomes `folders:` with `type: collection` on each entry; a folder may also be `assets` or `other`; every folder and file at the root must be declared; every sub-folder of a collection is a declared group. Rename the key, add the type, then walk the root: offer a declaration or a move for anything undeclared, ask before dropping an entry with nothing behind it.
- **5.2.1**: prose only; bump.
- **5.2.0**: `options` on a property entry (offer to move a `meaning` that lists values); `plugins/*/local.yaml` added to `.eidos/.gitignore`.
- **5.1.0**: regions and `required` on property entries; rewrite the standard properties (`core`) with `id` and `title` required.
- **5.0.0**: `_eidos/` back to `.eidos/`, `shapes/` to `templates/`, `flavor` to `variant`, `Schema` to `Properties`, one `Framework.yaml` with the index inside; `versions` key dropped.
