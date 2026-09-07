# Fixes on master (ChemDraw clipboard, metadata, dialog UX)

This page documents the fixes accumulated on the `master` branch of the LiYangChem fork, on top of the Docear-Mod 1.2.2 baseline (`bdcdf8a4`).

## Commit chain

```
bdcdf8a4  Docear-Mod 1.2.2 baseline (Win11 UI, metadata, version 1.2.2)
  └─ 19e1c97   ChemDraw clipboard transparent-PNG fix (6 files)
       └─ 2bcc8714  Metadata completeness (3 sources + full metadata lib)
            └─ 298b45f  Metadata extractor dialog: larger size + size persistence
                 └─ 3352fdb  Entry text stays black when selected
```

## 1. ChemDraw clipboard fix (`19e1c97`)

Copying a chemical structure from ChemDraw and pasting it into Docear now exports/saves as a **white-background, high-resolution PNG** (previously the background turned black at high zoom).

Key changes:

* `freeplane/src/org/freeplane/features/clipboard/EmfClipboardRenderer.java` — EMF metafile rasterization at the current display scale (`getLastDisplayWidth()`), painted onto a white-filled canvas before encoding.
* `freeplane/src/org/freeplane/features/clipboard/mindmapmode/MClipboardController.java` — image paste pipeline uses the renderer with explicit `setZoom`, so the saved PNG resolution matches the on-screen display width.
* Updated `freeplane/lib/jna.jar` and `freeplane/lib/platform.jar` for reliable EMF/GDI access.
* Regression test: `freeplane_uitest/junit-core-test/.../ClipboardImageTransparencyTest.java`.
* Analysis notes: `docs/clipboard-image-transparency-analysis.md`.

## 2. Metadata completeness (`2bcc8714`)

The initial 1.2.2 sync to GitHub was missing 4 metadata files, which broke compilation of `docear_plugin_bibtex`. Master now includes:

* `docear_metadata/.../extractors/GoogleScholarExtractor.java`
* `docear_metadata/.../extractors/HtmlDataExtractor.java` (defines `CommonConfigKeys.PROXY_MODE/HOST/PORT`)
* `docear_metadata/.../net/MetadataNetworkConfig.java` (+ `Mode` enum)
* `docear_plugin_bibtex/lib/docear-metadata-lib-0.0.1.jar` — full build (943 KB, contains `BibMetaData`, `MetadataCandidate`, `CandidateScorer`, `TextNormalizer`, `BibliographicMetadata`, `MetadataNetworkConfig`).

Note: an older 889 KB version of the same jar does **not** contain these classes — if compilation fails in `MetadataCandidateAggregator`, check the jar size first.

## 3. Metadata extractor dialog UX (`298b45f`)

The "Create or update reference" wizard dialog (class `MetaDataExtractorPage`) had two problems: the **Lookup button was pushed out of view** and the entry result lists were too short.

Root causes and fixes:

* The page hard-coded `setPreferredSize(720, 550)`, while the search-row column spec `min(300dlu;pref):grow` enforces an incompressible minimum width — at 720 px the FormLayout cannot shrink, so the Lookup button (last column) was clipped off the right edge.
* The undecorated wizard window resizes only via the `WizardMouseAdapter` border sensors; the **left/top sensors are commented out upstream** and the sense band is 5 px on the right/bottom only. A window taller than ~85% of the screen makes those borders unreachable.

Changes:

* `MetaDataExtractorPage` now restores a persisted dialog size on open: default `1040×760`, clamped to 90% width / 85% height of the screen (min 640×480) so the resize borders always stay reachable.
* `Wizard.getDialogSize()` exposes the real dialog bounds.
* `MetaDataAction.showDialog()` persists the final size (including manual drags) via `ResourceController` keys `docear_metadata_extractor_dialog_width/height` — the size survives restarts and is restored on next open.

## 4. Entry selection readability (`3352fdb`)

In the same dialog, the entry text turned white (the LaF selection foreground inherited from `DefaultListCellRenderer`) when a row was selected, which was unreadable on the highlight background.

Fix in `BibtexEntryListCellRenderer` (single renderer serves both the fetched-results list and the XMP list):

* the preview HTML is wrapped in `<html><body style="color:black">` so the HTML rendering layer always paints black text, including the `<b>`-prefixed preview layout content;
* `label.setForeground(Color.BLACK)` as a component-level safeguard.

The selection highlight background itself is unchanged.

## Build

Toolchain and build steps are documented in [Build, Runtime and Architecture](Build,-Runtime-and-Architecture). The release build (`docear-dist`) was verified with a clean rebuild: **BUILD SUCCESSFUL**, version `1.2.2.24_devel_build298`.
