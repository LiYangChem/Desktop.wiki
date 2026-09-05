# UI Modernization & Flamingo Internals

Knowledge accumulated during the 2026-09 UI modernization pass (branch
`win11-ui`): the Docear UI scaling architecture, the Flamingo ribbon/icon
mechanics discovered while rebuilding it, and the verification techniques
that caught the non-obvious bugs. Read together with the README section
*UI modernization*.

## 1. Docear UI scaling architecture

The fork adds a self-contained scaling layer under
`freeplane/src/org/freeplane/core/ui/`:

| Class | Role |
|---|---|
| `DocearUiTokens` | Design tokens: `UNIT`, `GAP_*`, `CONTROL_HEIGHT`, `ROW_HEIGHT`, `ICON_SIZE` (all unscaled base values). |
| `DocearUiMetrics` | `scale(v)` multiplies a token by the global `fontScale()`. **All** new UI code must go through it — never hardcode pixel values. |
| `UiFontScale` | Parses `-Ddocear.ui.fontscale=<x>` and persists the user choice. |
| `DocearUiDefaults` | Scales every `*.font` key in `UIManager`, plus `Table.font` etc. Re-applied on runtime look&feel refreshes. |
| `DocearUiInstaller` | Startup funnel: `install()` → install Win11 skin → resolve LAF → install metrics → install ribbon UI. Runtime refreshes go through `reapplyOnEdt()`-style paths. |

Consequences worth remembering:

- `UIManager.getFont("Table.font")` is already scaled — code that reads it
  (e.g. JabRef `MainTable.updateFont`) inherits the global scale for free.
- Scaling must be **re-applied** when the ribbon rebuilds; a one-shot install
  at startup is lost on every ribbon refresh (`RibbonBuilder.applyRibbonScaling`).

## 2. Flamingo icon pipeline: the "only downscale" bug

Flamingo 6.3's `ImageWrapperIcon.renderImage()` computes
`scale = max(srcW / reqW, srcH / reqH)` and **only resizes when
`scale > 1.0f`**. A 16 px source asked for 32 px keeps rendering the original
16 px image; `paintIcon()` then centers it in the 32 px box
(`dx = (32-16)/2`).

Symptom that cost the most time: **everything looked correct from the
outside** — `icon.getIconWidth()` reported 32, `customDimension` was 32, the
button preferred size was right — yet the screen showed a 16 px glyph with
empty margins. The icon *object* size says nothing about what is *painted*.

Fix: `SmoothScalingResizableIcon` (in `.../core/ui/ribbon/`) implements
`ResizableIcon` and always draws the source scaled to exactly the requested
box, bilinear, up *and* down. `RibbonActionContributorFactory.getActionIcon()`
wraps every action icon in it.

Lesson: **verify painted pixels, not object geometry.** A geometry probe that
prints `getIconWidth()` validates the wrong thing.

## 3. Taskbar layout: row height is imposed from above

`BasicRibbonUI$TaskbarLayout` (Flamingo internal) forces every taskbar
`AbstractCommandButton` to exactly `getTaskbarHeight()` — default 24 px,
independent of the button's preferred size. Larger icons are silently
cropped.

Fix in `DocearRibbonUI`:

```java
public int getTaskbarHeight() {
    return Math.max(DocearUiMetrics.scale(BASE_TASKBAR_HEIGHT),
                    getScaledTopBarIconSize() + 8);
}
```

The 8 px padding keeps hover/selection borders from touching the glyph.

## 4. Band width allocation and resize policies

How ribbon bands get their width (`BasicRibbonUI.BandHostPanel.layoutContainer`):

1. Each band reports the **preferred width of its current resize policy**
   (`getPreferredWidth(availableHeight, gap)`).
2. If the sum exceeds the available width, bands are demoted **round-robin,
   one policy step at a time** until everything fits (or all are collapsed).
3. Flow bands then lay out their children by *actually granted* width —
   `BasicFlowBandControlPanelUI$FlowControlPanelLayout` re-wraps rows and
   clamps row height by **row count**, which is why a two-row wrap in a band
   designed for one row overflows vertically.

Resize policy notes:

- `CoreRibbonResizePolicies.Mirror` (used by every XML-defined band) shrinks
  buttons **in place** — never wraps, so those bands never overflow. The only
  flow bands in the whole app are Font (`FlowThreeRows`) and Zoom.
- There is **no** one-row policy for flow bands in
  `CoreRibbonResizePolicies`. `FlowOneRowResizePolicy` (fork addition)
  sums children's preferred widths + gaps and installs nothing; chain it as
  `[FlowOneRowResizePolicy, FlowTwoRows, IconRibbonBandResizePolicy]` for a
  "one row in wide windows, two rows when narrow, collapse when tiny" band.
- `FlamingoUtilities.checkResizePoliciesConsistency` requires policies to be
  ordered by strictly decreasing preferred width.
- Button display states still **count text width** even in `SMALL` /
  `FIT_TO_ICON` — shrinking the display state alone does not shrink a band.

## 5. Icon sources: resolution strategy

- Quick-access taskbar icons are **48 px PNG sources** (drawn 8× supersampled,
  LANCZOS down). 48 px covers the 32 px default taskbar rendering and the 2×
  font-scale 64 px request; 16 px strip / menu renderings downscale cleanly.
- Menus: `MenuBuilder.addMenuItem` is the single funnel for action menu items.
  It now wraps every `ImageIcon` in a fit-to-`ICON_SIZE` scaling icon,
  preserving aspect ratio. Without this, a hi-res source inflates menu row
  heights (`setPreferredSize` on an icon is ignored by `JMenuItem` layout).
- Popup ribbon menu buttons (`JCommandMenuButton` / toggle) must be **excluded**
  from top-bar icon scaling, or their dropdown glyphs balloon.
- PIL/Pillow gotcha for icon generators: `polygon()`, `rectangle()`,
  `ellipse()` default to `fill=None` — they draw *nothing*. Always pass
  `fill=` explicitly.

## 6. Verification techniques that actually worked

- **Pixel-measure screenshots**: search the captured taskbar image for the
  accent-blue pixels and print the bounding box per icon segment. Cheap and
  decisive for "is the glyph really 32 px wide?".
- **Robot capture inside the app** (`new Robot().createScreenCapture(...)`
  around the button's screen rect, dumped to PNG by a temporary probe): gives
  the ground truth of what Swing actually painted, bypassing window
  compositing.
- **Probe placement**: startup paths differ from runtime refresh paths
  (`install(String)` vs `install()`); a probe attached to the wrong one never
  fires. Fire it on a Swing `Timer` several ticks after the window shows —
  early ticks catch half-laid-out UI.
- **`javap -c`** on the built class to confirm the compiler actually emitted
  what the source says (caught a stale-jar confusion during the Zoom band
  work).
- **Real success criteria**: a fix is done when the *user-visible artifact* is
  correct at 1.0x *and* 2.0x font scale — not when the button geometry probe
  prints expected numbers.

## 7. Build quick reference

```
# full dist (Windows, JDK8 + Ant 1.10)
JAVA_HOME=<jdk8> java -cp <ant>/lib/ant-launcher.jar org.apache.tools.ant.launch.Launcher \
  -f docear_framework/ant/build.xml -Dskip_remote_client=true -Dskip_remote_server=true dist
```

- Outputs: `docear_framework/dist/docear_windows.zip` (portable binzip),
  `docear_framework/build/` mirrors the runnable layout
  (`core/org.freeplane.core/lib/*.jar`, `plugins/*/lib/plugin.jar`,
  `framework.jar`, `freeplanelauncher.jar`).
- A portable install can be updated by copying `docear_framework/build/`
  over it (keep `runtime/`, `*.exe`, `*.xargs`, user files).
- Ant logs are GBK on a Chinese Windows console; redirect to a file and read
  with `encoding='utf-8', errors='replace'` before grepping.
