# Changelog

All notable changes to `qalainau/filament-warp-painter` are documented here.

## [1.7.2] - 2026-12-30

Run `php artisan filament:assets` after this update.

### Fixed

- Saving right after **Done** no longer saves the form without the picture. This happened only on a page whose form has no Filament save button, such as a page of your own with a plain submit button. Filament's save button already waited for the picture.
- The picture you edited now stays in the field until the edited one has been uploaded. Before, when that upload failed, the field was left without the picture. The editor now stays open until the edited picture has taken its place. When that fails you can try again, and when you cancel or close the editor instead, the picture from before stays.

## [1.7.1] - 2026-12-30

Run `php artisan filament:assets` after this update.

### Fixed

- The **Blurred photo** backdrop of a frame is now made from the picture after blurring or covering parts of it with the **Blur** tool. Pictures with both that were saved or downloaded with 1.7.0 should be made again from the original.
- On a phone or a tablet (up to 1024px wide), the bar at the top no longer makes the editor wider than the screen, which put **Done** out of reach. The bar now wraps there.
- On a phone, the picture is fitted again when the bar above it grows. Part of it could stay behind the tools at the bottom.
- Saved develop presets and the copied look are now kept for each signed-in user and tenant. In 1.7.0 the next person on a shared computer could see their names. The ones saved with 1.7.0 are removed; save them again.

## [1.7.0] - 2026-12-29

Run `php artisan filament:assets` after this update.

### Added

- **3D LUT color grading** (`.cube` file import + 6 built-in cinematic looks: `Cinema`, `Warm film`, `Classic chrome`, `Noir`, `Pastel`, `Cyber neon` with adjustable strength), **Split Toning** (separate highlight/shadow tint and balance), and deterministic **Film Grain** in the single-pass WebGL2 GPU develop shader (with Canvas 2D fallback).
- **Local adjustment masks** (`Linear` and `Radial` gradients with spread, angle/position, invert, and local brightness/warmth/saturation/sharpness) inside `adjust`.
- **Cutout refine mask brush** (`Restore` / `Erase` strokes with adjustable brush width and clear) inside `Remove BG` to touch up tricky edges non-destructively.
- **Banner & thumbnail typography**: custom **Text Outline** (`tstroke` color + `tsw` thickness) on any text style and **Curved / Arch text** (`-100` to `+100`).
- **SNS & EC studio framing**: one-click output aspect **Ratio presets** (`16:9`, `OGP`, `1:1`, `4:5`, `9:16`), multi-orb **Mesh Gradients**, and **Blurred photo backdrop** (`blur-bg`) inside `frame`.
- **Outer Glow** (`glow` color + size), **5 additional blend modes** (`darken`, `lighten`, `soft-light`, `color-dodge`, `difference`), and **Copy/Paste look** plus **Save custom develop presets** inside `adjust`.

## [1.6.0] - 2026-12-29

Run `php artisan filament:assets` after this update.

### Added

- **WebGL2 GPU shader develop pipeline** (`resources/js/core/webgl.js`, with automatic Canvas 2D fallback) executing white balance, tone/color grading, 6-band HSL mixer, dehaze, tone curves, vignette, sharpness, and tilt-shift blur in a single GPU pass.
- **HSL Color Mixer** (`Red`, `Orange`, `Yellow`, `Green`, `Blue`, `Purple` hue/saturation/luminance bands), one-click **White Balance (`WB`) eyedropper**, and **Tilt-Shift focus blur** (`Linear` / `Radial`) inside the `adjust` tool.
- **Cutout edge defringe** (background color spill removal) and true alpha-contour **Cutout drop shadow** (`S` / `M` / `L`) inside `Remove BG`.
- **Device & Browser Mockup frames** (`macOS`, `Browser`, `Phone`) and **3D Perspective Tilt** (`-25°` to `+25°`) inside the `frame` tool.
- Optional **Spot Healing Brush** (`heal` in `Painter::OPTIONAL_TOOLS`, shortcut `J`): drag over dust, wires, or blemishes to remove them automatically using surrounding pixels without picking a source.

## [1.5.1] - 2026-12-29

Run `php artisan filament:assets` after this update.

### Fixed

- Creating a blurred area (rectangle or polygon) now keeps it at the top of the layer stack instead of dropping it below earlier drawings or to the bottom on a blank canvas, so the blur takes effect right away without moving the layer up.

## [1.5.0] - 2026-12-29

Run `php artisan filament:assets` after this update.

### Added

- Optional `magnifier`, `spotlight`, `measure`, `eraser`, `frame`, `clone` and `stamp` tools (`->tools([...Painter::TOOLS, 'magnifier', 'spotlight', 'measure', 'eraser', 'frame', 'clone', 'stamp'])`): circular zoom loupe with draggable source point and zoom selector, surrounding dim spotlight (rectangle or ellipse with corner radius and dimming slider), dimension line with T-ticks and configurable units/scale/label (`px`, `mm`, `cm`, `m`, `in`), object eraser protecting locked layers and the base photo, non-destructive studio framing (backdrop gradients/colors, padding, rounded corners, and elevation shadow), non-destructive clone stamp / healing brush, and vector symbols plus tilted double-border rubber stamps (`->stamps(...)`).
- Four-corner **Perspective** deskew mode inside Crop (`Perspective` button): drag four corners onto any tilted document, receipt, or whiteboard to rectify it cleanly via homography warp.
- Real-time RGB/luminance **Histogram** sparkline plus **Highlights**, **Shadows**, and **Sharpness** sliders in the `adjust` tool (and sharpened `Document` scan preset).
- **Tiled diagonal watermark** via `->watermark('CONFIDENTIAL — {user} {date}', opacity: 0.16, angle: -30, color: '#ffffff', clock: 'server')` and server-side `Painter::watermarkFile()`.
- **Smart shape** auto-recognition toggle on the `pen` tool (converts rough hand-drawn lines, rectangles, and circles/ellipses into crisp vector shapes), **Blend modes** (`normal`, `multiply`, `screen`, `overlay`) on layers, double-click **Layer rename**, and an interactive **Mini-Map navigator** that appears automatically when zoomed in.
- Interactive **Split-Screen Before/After Curtain** in Compare mode (drag the divider live across the photo), live pixel **Rulers** (`Shift+R` or top bar), and a **Pro Export dialog** (PNG / JPEG / WebP, quality slider, `0.5×` / `1×` / `2×` scale, and live estimated KB size).
- Non-destructive **Remove BG** cutout in `adjust` (edge flood-fill for product photos or global color key for signatures/logos, with live tolerance slider and feathered edges) and automatic **Photo color palette** extraction in color swatches.
- Optional `clone` (non-destructive clone stamp / healing brush with `Alt+Click` or Pick source and soft edges) and `stamp` (vector symbols ✓/✗/⚠/★/♥/pin plus customizable tilted double-border rubber stamps via `->stamps(...)`) tools.
- **Object grouping** (`Ctrl/Cmd+G` / `Ctrl/Cmd+Shift+G`) and a **Precision Transform Inspector** (`X`, `Y`, `W`, `H`, `°`) in the Layers sidebar.
- Interactive **Tone Curve** (monotone cubic spline 256-LUT), **Dehaze**, and **Vignette** sliders inside `adjust`.
- **Image shape masks** (`Rounded`, `Circle`, `Squircle`, `Star`, `Hexagon`), **Gradient fills** on rectangles, ellipses, polygons and **Gradient text**, plus text **Drop shadow**, **Letter spacing**, and **Line height**.
- Visual **History timeline** sidebar (jump to any editing step in one click), GPU-accelerated **Color-blindness vision preview** (`Protanopia`, `Deuteranopia`, `Tritanopia`, `Mono`), and inline **Web Worker** offloading for high-resolution perspective deskew.
- Curved arrows: drag the midpoint handle on any arrow to curve it smoothly; drag it back near the straight line to snap straight.
- Smart guides, snapping (`->snap(true)` by default; hold `Alt` while dragging to bypass), optional canvas grid (`->grid()`, `G` key toggle with grid snapping) and live coordinate/dimension HUD.
- Crop Straighten slider (`-45°` to `+45°`) for leveling tilted photos, and group corner scaling handles when multiple items are selected.
- Eyedropper color picker on color/fill strips, Before/After original comparison toggle, layer drag-and-drop reordering, object copy/paste (`Ctrl/Cmd+C` and `V`), bulk color and opacity editing when multiple items are selected, corner radius (`rx`) for rectangles, opacity for all drawing layers, adjustable blur/mosaic strength, one-click Copy PNG to clipboard / Download buttons, and `?` keyboard shortcut reference dialog.
- Warmth slider, one-click Auto enhance (histogram stretch), and five filter presets (`Document` scan, `Vivid`, `Warm`, `Cool`, `Mono`) in the `adjust` tool.
- `->redactStyle('solid')` and `->redactStyles(['solid'])` to set the default redaction mode and restrict allowed modes per field.
- Server-side stamping helpers `Painter::stampFile()` and `Painter::formatStamp()`, plus `->stamp(..., clock: 'server')` for server-clock timestamps.
- `window.WarpPainter.toScreen(x, y)` helper exposing canvas-to-viewport coordinate mapping for browser tests and automation.

### Improved

- High-performance rendering engine: 256-entry LUT and proxy preview for 60fps photo adjustments on 4096 px photos, offscreen static layer caching while dragging, viewport culling, cached text layout (`measureText`) and checkerboard patterns, AABB-accelerated hit testing, fast deep cloning, Ramer-Douglas-Peucker freehand point simplification, and parallel (4x) asset uploads.
- The FilePond edit (pencil) button now uses translated accessible labels (`aria-label` / `title`) in all ten languages instead of English "edit".

## [1.4.1] - 2026-12-28

### Fixed

- On a storage disk with `'throw' => false` (Laravel's default), a picture that could not be saved was still used in a layer, so the layer lost its image. It now ends in an error.

## [1.4.0] - 2026-12-26

Run `php artisan filament:assets` after this update.

### Security

- The painter now accepts only the pass it made itself for that field and person, so nobody can manage templates without the permission for it.
- A signed-in user could delete the layers of a picture someone else drew. Saving a blurred picture now deletes only your own earlier layers; layers of other people can from then on be opened only by the person who drew them.

### Changed

- **Pages that were open during the update need a reload before the painter can open or save layers and templates.** The editor says so; the picture can still be added to the form without layers.

## [1.3.0] - 2026-12-25

Run `php artisan filament:assets` after this update.

### Changed

- A picture over the limits (2,000 items, 2,000 characters in one text, 20,000 points in a line, 500 corners in a polygon) is now refused by the server instead of being saved with the rest cut off. The editor stops at these limits and says so.

### Fixed

- When a save or a template request never got a reply, the editor could not be closed or left. **Cancel** and `Esc` now stop waiting and return to the picture.

## [1.2.1] - 2026-12-13

### Fixed

- On a phone, the bar above the picture ran off the right edge: Blur's "Solid box" and the Duplicate, Lock and Delete buttons were hidden, and nothing showed that the bar could be scrolled. The bar now wraps onto more lines, and so does a field that is wider than the screen (the text Style row).
- Pressing Done before a newly chosen photo had finished uploading (on a slow connection) left the original photo in Livewire's temporary upload folder for a day, outside the field, including anything you had blurred out. Done now waits for the upload to finish before it replaces the photo, so Filament deletes the original as usual.

## [1.2.0] - 2026-12-07

### Added

- `php artisan warp:doctor --database=<connection>` checks the migrations and the rows without a tenant on that database connection instead of the default one, for apps that keep the Warp tables on another connection.

### Fixed

- `php artisan warp:doctor` no longer repeats a table's "rows without a tenant" line once for every database on the same MySQL or PostgreSQL server that has a table with the same name (Laravel 12 and later). It now counts only the database the app uses, so the numbers are right too.

## [1.1.0] - 2026-12-05

### Added

- ->multiSelect(): Shift-click or Shift-drag (or the Select several button on touch screens) to select several items, then move, nudge, duplicate, delete, line up or space them out together. Without it, the editor still selects one item at a time.

- New polygon tool, added with ->tools([..., 'polygon']): click corners to outline a slanted sign, a person or a number plate. With it, Blur can also hide a polygon instead of a rectangle, and still merges it into the picture on Done.

- New callout tool, added with ->tools([..., 'callout']): a text box joined by a line to the spot it points at. Moving the box keeps the spot; drag the dot to change it.

- ->stamp('{date} {user} {title}', position: 'bottom-right') writes the date and time, the user's name and form values into a corner of the picture each time Done is pressed. The editor shows where it will go. It is not a layer, so editing the picture again does not add a second one.

- New adjust tool, added with ->tools([..., 'adjust']): brightness, contrast, colors and black and white for the photo or a selected image. Drawings on top keep their colors. It is not shown unless you list it.
- Lines, arrows, rectangles and ellipses can be dashed or dotted and can cast a shadow, and an arrow can have a head at both ends. Pick them in the bar above the picture; new items keep the last choice.

- Crop: Flip left to right and Flip upside down buttons next to Rotate. They mirror the photo and everything drawn on it; text stays readable. Hide them with ->flip(false).
- `php artisan warp:doctor` checks the installed Warp plugins in one go without changing anything: versions, the Filament and Livewire minimums, assets that were not published with `php artisan filament:assets`, migrations that have not run, saved rows without a tenant, and the queue. `php artisan about` shows a short "Warp" section. With several Warp plugins installed there is still one command and one section.
- Focus rings and selected states stay visible with Windows high contrast (forced colors) and the increase contrast setting: they are drawn with lines instead of colors and shadows only. Nothing changes for other users.

## [1.0.2] - 2026-11-22

### Fixed

- In a field with `multiple()`, editing a picture that was not first in the field sent the edited picture to the front and changed the order. The edited picture now takes the place of the original one, and the order is saved with the form.
- Choosing another tool (Arrow, Pen and so on, or its key) while cropping threw the frame away, so the picture kept its old size. It now crops to the frame first, as Apply and Done do. Cancel, Esc and Undo still leave the picture as it was.

## [1.0.1] - 2026-11-21

### Changed

- Crop: drag over the picture to draw the frame, the same way as Blur. Dragging inside the frame still moves it, and its corners and edges still resize it. With a shape such as 1:1 chosen, the drawn frame keeps that shape. The hint under the picture says so in all ten languages.

### Fixed

- Pressing Done while cropping threw the frame away and saved the picture at its old size. Done now crops to the frame first, as Apply does.
- On phones, Apply and Cancel of the crop bar were off the right edge of the screen. The crop bar now wraps onto two rows.

## [1.0.0] - 2026-11-20

### Added

- `->painter()` on `FileUpload` and `SpatieMediaLibraryFileUpload`: the pencil button of an uploaded picture opens a full-screen editor, and a **New picture** button under the field starts one from scratch. Done puts the picture back into the field, which uploads and saves it as usual.
- Tools: select (move, resize, rotate), pen, highlighter, line, arrow, rectangle, ellipse, text (plain, outlined, box, rounded label), numbers that count up, image (from the device, pasted, dropped, or from a list set with `images()`), blur and crop (free, fixed shapes, exact sizes, rotate). Undo and redo, zoom, keyboard shortcuts, mouse, pen and touch.
- Layers: every item can be hidden, locked, reordered, duplicated and deleted. Hidden items are left out of the saved picture.
- Pictures stay editable: the layers are kept on the server and found again through an ID written into the picture file (PNG, JPEG and WebP), whatever the file is renamed to and wherever it is stored. `reeditable(false)` keeps nothing.
- Blurred areas (mosaic, blur, solid box) are burned into the picture on Done: the original pixels are not kept in the file, the layers or the stored pictures, and the layers of earlier, unblurred edits of the same picture are deleted.
- Templates shared by everyone, per list (`templates('banners')`), with locked items and a permission for who may save and delete them (`canManageTemplates()`).
- Form values in text: `{title}` shows the value of the `title` field of the form (`fields()`), or a fixed value (`values()`).
- Settings per field: `tools()`, `colors()`, `sizes()`, `fonts()`, `images()`, `newPicture()`, `output()` and `maxSize()`.
- Settings per panel on `FilamentWarpPainterPlugin`: `disk()`, `directory()`, `maxAssetSize()`, `canManageTemplates()` and `tenantKeyUsing()`.
- `php artisan warp-painter:prune` removes layers nobody opened for a while and stored pictures nothing uses.
- Filament tenancy: layers and templates belong to the tenant they were made in. `php artisan warp:assign-tenant` gives existing rows to a tenant.
- Ten languages: English, Japanese, German, French, Spanish, Italian, Brazilian Portuguese, Korean, simplified and traditional Chinese.
- **Static analysis**: the methods added with `macro()` (`FileUpload::painter()`) are known to Larastan: the plugin ships `extension.neon`, a PHPStan extension that reads Filament's macros (loaded automatically with `phpstan/extension-installer`; otherwise add it to `includes`). See “Static analysis” in the README.
- **Static analysis**: the setting methods of the plugin class are declared as returning the plugin, so `$panel->plugin(…::make()->…())` passes Larastan.
