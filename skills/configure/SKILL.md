---
name: configure
description: >-
  Configure a project's (a root's) framework in `.eidos/Framework.yaml`: its folders (collections with their variants, and any folder a tool or the owner holds), its Properties table, its Vocabulary, and its top-level index. Use to add a folder ("add a Decisions folder", "add an images folder"), add or change a variant ("add a micro spec template", "make spec.full the default"), add, rename, or retire a custom property and backfill it ("add a `team` field to every spec"), declare, rename, or retire a term ("a team member is not staff, write that down"), or refresh the project's declarations ("the Framework is out of date"). It does not author blueprints (`eidos`), build the index (`index`), or touch the standard's properties (`migrate`).
---

# Eidos Configure

You edit four keys of `.eidos/Framework.yaml` and nothing else: `top_level`, `folders`, `properties.custom`, and `vocabulary`. EIDOS.md defines what each key means; read it for anything the rules decide.

## Press the owner to decide

A folder, variant, property, or term nobody thought through reads as meaningful while no one knows what it holds. Never invent one; if the owner offers only a name, ask for the rest.

- **A folder:** `name` (in the framework's `naming`), a one-line `description`, and `owned_by` when something governs it: `"@eidos/collections"` for blueprints, `"@<tool>/<kind>"` for a tool's folder (the tool says what goes inside; never invent a kind for it), nothing for a folder the owner just keeps. A collection also needs at least one variant; marking a default is optional. Its folders need nothing up front: they nest to any depth and are made as the work needs them. Declare one under the collection's `folders` only to give it a description or a default variant, and turn on `loose_files: false` or `undeclared_folders: false` only when the owner wants that strictness; `label` is the collection's own word for its folders.
- **A variant:** `name` (lowercase: `full`, `micro`, `api`), a one-line `description`, and its template sections.
- **A property:** `name` (lowercase, underscores), `type` (Text, List, Number, Checkbox, Date, Date & time, or Object for a mapping a tool writes; anything richer belongs in the body), `applies_to` (`all` or collections), `required` (default to optional), one-line `meaning`, `options` only when the value is one of a closed set the owner controls, in the order the values run, and `stamp` (`created` or `modified`) on a Date or Date & time a tool should keep: the day the blueprint was made, or of its last change. `eidos.variant` and a folder property never carry `options`. Never name a property `id`, `title`, `summary`, `variant`, or `eidos`: the standard reserves them, and settings that tell a tool how to treat a page live in the standard's `eidos` block, never in the Properties table.
- **A term:** `term`, one-line `means`, and `not`: the near-misses, each with why it differs. Press here the way you press on non-goals; a term with nothing in `not` is not worth declaring yet.

## Boundaries

- **Never touch** `properties.core` (the standard's; `migrate`), any `properties.tools.<tool>` block or tool key on an entry (that tool's; carry them across unchanged), `.eidos/plugins/`, the `index` key (`index`), or blueprint bodies (`eidos`).
- **Needs a framework.** No `.eidos/` means offer `install`. A project on `Framework.md` (before 5.0.0) means offer `migrate`.
- **Read `me.md` first** and tune how you facilitate to the role.
- **Templates are the owner's.** Scaffold a starting point by trimming the collection's default variant; let the owner shape it.
- **Never silently drop values.** Renaming or retiring a property or narrowing its `options` touches real blueprints. Surface what is there first.

## Adding a folder

1. Decide name, owner, and description with the owner; for a collection, its variants too, which is the default, if any, and any folders the owner wants to describe now.
2. Create the folder in the project in the naming convention. For a collection, create each folder it declares, at its path.
3. For a collection, create the default variant's template (the first's, with none marked) in `.eidos/templates/<unit>.<variant>.md`, body only, patterned on the existing templates.
4. Register it under `folders`:

   ```yaml
   - name: Decisions
     owned_by: "@eidos/collections"
     description: Architecture decision records, one per significant choice.
     variants:
       - { name: full, template: templates/decision.full.md, description: "context, decision, consequences", default: true }
   - { name: notes, description: Meeting notes and scratch, kept beside the blueprints. }
   - { name: assets, owned_by: "@eidosmd/asset-manager", description: Images and documents the blueprints embed; the asset manager keeps them. }
   ```

5. A property carrying the folder (`folder_property`) is a property change (below). For a collection, run `index`, then point the owner to `eidos` for the first blueprint.

## Adding a variant

1. Decide name, description, and template. A second variant is a lighter one to grow out of or a genuine split in kind, never a fork per folder.
2. Create `.eidos/templates/<unit>.<variant>.md` from the default variant, keeping the order and names of shared sections.
3. Register it under the collection's `variants`. If it becomes the default, move `default: true` to it alone.
4. Existing blueprints are untouched; an absent `eidos.variant` still means the nearest default on its folder's path, else the collection's.

## Defaults

A collection's default is the variant marked `default: true`; with none marked, it has none. A folder may name its own with `default_variant` on its entry under the collection's `folders`, one of the collection's variants, and it holds for everything beneath that folder until a deeper one names its own; set or clear it as the owner says. Neither touches a blueprint: one without `eidos.variant` follows the nearest default on its folder's path, else the collection's, and one with neither follows no template and conforms. A collection may declare no variants at all. Renaming or removing a variant follows every folder that names it.

## Properties

**Add:** decide the fields, write the entry under `properties.custom`, and backfill a required property into every existing blueprint it applies to with an empty or owner-supplied stub. An optional property backfills nothing.

```yaml
- { name: team, type: Text, applies_to: all, required: true, meaning: "Owning team, for filtering." }
- { name: tier, type: Text, applies_to: all, options: [Core, Extended, Experimental], meaning: "How central the unit is." }
```

**Rename:** update `name`, then rename the key in every blueprint's frontmatter, carrying values unchanged.

**Retire:** show the owner every value that would be lost and ask whether to fold or drop them, then remove the entry and the key.

**Options:** narrowing a list is retiring values (surface every blueprint carrying one first); widening touches nothing; adding `options` to an open property means surfacing every existing value off the new list.

Report the blueprints touched every time.

## Terms

**Declare:** most terms arrive as a collision (two words for one thing, or one word for two). Start there. Write the entry under `vocabulary`, with `see` pointing at the blueprint that defines it in full when one does. Then search the blueprints for each word in `not` and list where it appears with the declared term beside it; the owner decides which uses move, and the edit is `eidos`'s.

```yaml
- term: Team member
  means: A person with a login on a team, in any role.
  not: ["staff (payroll only)", "teammate (informal, never in a blueprint)"]
```

**Rename:** if the old word stays in use with another meaning, that is two entries, not a rename. Otherwise update `term`, usually moving the old word into `not`, and surface the blueprints using it.

**Retire:** surface where the term is used and ask whether the distinction or just the word is going. Remove the entry; the blueprints keep their text.

## Refreshing the project's declarations

1. List every file at the top of the project (any extension) against `top_level`, and every folder against `folders`. Hidden entries (`.gitignore`, `.obsidian/`) are the host's and are not listed.
2. For a file with no entry, add one with an empty `description` and ask; never invent a description. For a folder with no entry, ask its description and whether a tool owns it. For an entry whose file or folder is gone, tell the owner before dropping it; they may want the thing back rather than the entry.
3. Keep the owner's existing descriptions. Report what was added, what pointed at nothing, and what still needs a description.

## After

`eidos` reads the updated framework when authoring and validating; `index` rebuilds the `index` key. A custom property now counts among the fields checked for the collections it applies to, surfaced where missing and never failing the file.
