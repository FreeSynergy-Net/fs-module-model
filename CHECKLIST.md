# Checklist: fs-module-model

The module `model`: a kind SHEET (host-served words, no Rust service). `Model` first, then `Character`. Owner C15. Plan: `.scratch/ideas/CUT-galleries-3d-viewer.md` (Model, order) and `CUT-3d-games-and-makers.md` (Character, repertoire). Local first.

- [ ] Repo set-up: the CI callers as a sheet module: `fs-release repo-init --kind module` still makes a Cargo crate (against S-12) and `--git`/module data mode are not on the tool main yet (c7, in progress): wait, do not make a crate around data; licence files, CHANGELOG "working version"; the preapproved entry goes to c7 (Strategy tells him)
- [ ] PRIORITY (user, 23.12.) and DRAFT 3 (CUT-3d-games-and-makers.md): CHARACTER BUILDING first. This module's part is slice M4: `Character` = Model + facet `rigged@1` + a repertoire of standard move names (with fallbacks through `fs-data-moves`), after M1 (`fs-lib-maker`) and M3 (`fs-module-3d-figure`: the stored Figure whose Model becomes a Character when its skeleton maps to the standard move names); the GLB writer via `gltf-json` (a figure becomes a stored Model) comes with M4
- [x] (22.12.2026, `commands.toml` + `texts/en.mf2`, local; the generated catalog is not committed; host test and the host-side parent check still open below) `Model` sheet: `Model extends MediaObject` (released, fs-types), served by the host; only the difference to the parents; names `name`; delete human_only with expect required, as the sound sheet; no crate around data, no committed generated file (S-12): wait for module data mode / read_sheet, a sheet-only module has no code
- [ ] The host must resolve `MediaObject` as a parent: the same card as AudioObject/ImageObject at fs-kernel-types; test through the host before any tag
- [ ] Bytes only through the host's `content()` by reference; every glTF goes through the sealed runner's model gate (fs-lib-scene-bevy, runner landed at 309b31f4, no tag); the engine reads plain .glb (Draco converted first by fs-format-gltf-draco, C8)
- [ ] The licence of a model stays inside the object (the parent `licence`); a missing licence is recorded as none, never an open default; CC0 assets keep their licence line
- [ ] Sample works as DATA at the sheet level (`data/samples.toml`, source `model.sample`, CC0 only: verify every file's licence line); never seeded; two CC0 characters from the shared rig come with the Character slice
- [ ] The `scene` block (C14) builds the `scene.model` node from a Model record; the galleries frontend `galleries-3d` (fs-galleries, mine) asks `Variants::show(Medium = model-3d)` and gets ONE content reference
- [ ] Second slice G2: `Character` = Model + facet `rigged@1` (a bone map: VRM humanoid names or the shared rig's names) + a repertoire of standard move NAMES with fallbacks through the data repo `fs-data-moves`; the facet names are checked by c7
- [ ] Security profile and review before any tag (untrusted 3D files); limits as profile data with floors
- [ ] Platforms: data only; keep WASM/WASI/macOS compile in sight (CLAUDE.md 4)
- [ ] The user's four open questions (gentle fights, VRM avatars, draughts first, book maker first) are NOT decided here

Prepared with the help of an AI assistant (Claude).
- [ ] VRM 1.0 avatars (user YES 23.12., Advisor4): an imported VRM becomes a `Character` (Model + `rigged@1` + repertoire) through the SAME `Rigger` object as the glTF and the maker path (the Rigger is part of `fs-lib-maker`), never a second rigging code; the creator's licence and terms fields are KEPT and SHOWN, never blocked (avatar-kit rule); import goes ONLY through C8's runner model gate in split mode (VRM adds `VRMC_vrm`/`VRMC_springBone` to the USED allow-list); lead for the maker slices M1-M5 is C15 (fs-lib-maker with MakeModel + FigureGenerator + Rigger, fs-lib-maker-symbios, fs-module-3d-figure, Character + fs-data-moves, fs-lib-maker-human)
- [ ] `labels` uses the basic `keywords` (Advisor4 card)
- [ ] The allowed content media types of a Model (`model/gltf-binary`) as data on the sheet (Advisor4 card)
- [x] (22.12.2026, `texts/de.mf2`, local branch c15/model-de) German texts (`texts/de.mf2`, Haiku translation) (Advisor4 card)
