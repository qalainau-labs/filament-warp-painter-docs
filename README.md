# Warp Painter

**Draw on the pictures in your Filament upload fields. Add one line to a `FileUpload` (or a `SpatieMediaLibraryFileUpload`) and the pencil button of every uploaded picture opens a full-screen editor: arrows, shapes, text, numbered markers, logos, blurred areas that stay hidden, cropping, layers you can edit again later, and templates shared with your team. Press Done and the picture goes back into the field like any other file.**

<a href="https://demo.warpui.com/painter"><img src="https://raw.githubusercontent.com/qalainau-labs/filament-warp-painter-docs/main/art/live-demo.png" alt="Try the live demo: demo.warpui.com/painter" width="220"></a>

Mark up a photo with an arrow and numbers, hide a number plate for good, and start a banner from a shared template — at **[demo.warpui.com/painter](https://demo.warpui.com/painter)**. No sign-up needed; the data is reset every hour.

```php
use Filament\Forms\Components\FileUpload;

FileUpload::make('photo')
    ->image()
    ->painter(),
```

Works with Filament 5.11+, Laravel 11.28+, PHP 8.3–8.5, and SQLite, MySQL, MariaDB and PostgreSQL.

## Contents

- [What it does](#what-it-does)
- [Installation](#installation)
  - [AI coding assistants (Laravel Boost)](#ai-coding-assistants-laravel-boost)
- [Quick start](#quick-start)
- [Settings](#settings)
  - [Tools](#tools)
  - [Colors](#colors)
  - [Sizes](#sizes)
  - [Flip](#flip)
  - [Form values in text](#form-values-in-text)
  - [Stamp](#stamp)
  - [Logos and stamps](#logos-and-stamps)
  - [Fonts](#fonts)
  - [Templates](#templates)
  - [New pictures](#new-pictures)
  - [Output](#output)
- [How pictures stay editable](#how-pictures-stay-editable)
  - [Cleaning up](#cleaning-up)
- [Hiding parts of a picture](#hiding-parts-of-a-picture)
- [Tenancy](#tenancy)
- [Security](#security)
- [Keyboard](#keyboard)
- [Translations](#translations)
- [Good to know](#good-to-know)
- [Testing](#testing)
- [Static analysis (PHPStan / Larastan)](#static-analysis-phpstan--larastan)
- [Support](#support)
- [License](#license)

## What it does

![The Warp Painter editor: an arrow, numbered markers, a text label and blurred areas on a photo](https://raw.githubusercontent.com/qalainau-labs/filament-warp-painter-docs/main/art/readme-editor.png)

| You want… | Use |
| --- | --- |
| Mark up a photo: arrows, lines, boxes, circles, freehand, highlighter | The drawing tools (all on by default) |
| "See ① and ②" — numbers that count up by themselves | The **Number** tool |
| Text on a photo that stays readable: outlined, in a box, in a rounded label | The **Text** tool and its styles |
| Hide a face, a plate or a price — for good | The **Blur** tool: [mosaic, blur or a solid box, burned in on Done](#hiding-parts-of-a-picture) |
| Crop to a shape, or to exactly 1200 × 630; rotate | The **Crop** tool and [`sizes()`](#sizes) |
| A banner or a diagram from scratch, without leaving the form | The **New picture** button under the field |
| The product name and price from the form, printed on the banner | [`fields()`](#form-values-in-text) |
| The company logo, one click away | [`images()`](#logos-and-stamps) |
| The same frame on every picture, made once by someone who can design | [Templates](#templates) |
| Move the arrow tomorrow instead of drawing everything again | [Layers that are kept](#how-pictures-stay-editable) (on by default) |
| Only the tools a field needs | [`tools()`](#tools) |

Every field with `->painter()`:

- **is still a normal upload field.** The disk, directory, validation, `multiple()`, `reorderable()`, the Spatie Media Library collection: nothing changes. Painter hands the finished picture to the field and the field uploads it.
- **replaces Filament's built-in image editor** on that field (the crop window). The pencil button opens Painter instead.
- **works with a mouse, a pen and fingers**, from a phone to a wide screen. Pinch to zoom, drag with two fingers to move the view.
- **loads its JavaScript only on pages that have such a field** (about 80 KB, no dependencies).
- **speaks ten languages**: English, Japanese, German, French, Spanish, Italian, Brazilian Portuguese, Korean, simplified and traditional Chinese.
- **follows Filament tenancy.** Layers and templates belong to the tenant they were made in.

## Installation

> **Warp Painter is a commercial plugin.** A license is required. After purchase you receive credentials for the private Composer repository.

```bash
composer config repositories.qalainau composer https://qalainau.privato.pub/composer
composer config --auth http-basic.qalainau.privato.pub "your-email" "your-license-key"

composer require qalainau/filament-warp-painter
php artisan migrate
php artisan filament:assets
```

> Run `php artisan filament:assets` again after every update of the package.

`php artisan migrate` creates two tables, `warp_painter_documents` (the layers of each picture) and `warp_painter_templates`.
Your own tables are not touched. If you turn layers and templates off on every field
([`reeditable(false)`](#how-pictures-stay-editable), [`templates(false)`](#templates)), nothing is ever written to them.

That is all. `->painter()` is now available on every `FileUpload`. Registering the plugin on a panel is optional and only
needed to change the panel-wide settings:

```php
use Qalainau\FilamentWarpPainter\FilamentWarpPainterPlugin;

$panel->plugin(
    FilamentWarpPainterPlugin::make()
        ->disk('s3')                                              // where the pictures behind the layers are kept
        ->canManageTemplates(fn ($user) => $user?->is_admin),     // who may save and delete templates
);
```

### AI coding assistants (Laravel Boost)

Warp Painter ships instructions for AI coding assistants such as Claude Code, Cursor and Codex. If your app uses [Laravel Boost](https://laravel.com/docs/boost), the assistant learns from them how to configure the editor on upload fields, which method does what, and how to test it.

- **Guidelines** (`resources/boost/guidelines/core.md`): a short summary that Boost adds to `CLAUDE.md`, `AGENTS.md` and the other agent files.
- **Skill** `warp-painter-development` (`resources/boost/skills/`): an example for every part. The assistant loads it when it works on a Painter upload field.

When `php artisan boost:install` asks "Which third-party AI guidelines/skills would you like to install?", select `qalainau/filament-warp-painter`. To do it without the question, add the package to `boost.json` and run the command again:

```json
{
    "packages": ["qalainau/filament-warp-painter"]
}
```

```bash
php artisan boost:install --guidelines --skills -n
```

## Quick start

```php
use Filament\Forms\Components\FileUpload;
use Filament\Forms\Components\SpatieMediaLibraryFileUpload;
use Qalainau\FilamentWarpPainter\Painter;

// Everything on: all tools, templates, layers that are kept.
FileUpload::make('photo')->image()->painter();

// Inspection photos: only annotation tools, no templates, no "New picture" button.
FileUpload::make('photos')
    ->image()
    ->multiple()
    ->painter(fn (Painter $painter) => $painter
        ->tools(['arrow', 'marker', 'text', 'redact', 'crop'])
        ->templates(false)
        ->newPicture(false));

// Banners: fixed sizes, the form values in the text, the logo, JPEG output.
FileUpload::make('banner')
    ->image()
    ->painter(fn (Painter $painter) => $painter
        ->sizes(['Banner' => [1200, 630], 'Square post' => [1080, 1080]])
        ->fields(['title', 'price' => 'Price'])
        ->images(['Logo' => asset('img/logo.png')])
        ->templates('banners')
        ->output('jpeg', 0.9));

// Spatie Media Library works the same way.
SpatieMediaLibraryFileUpload::make('attachments')->collection('attachments')->painter();
```

`painter()` takes a closure that receives the `Painter` settings of that field, a `Painter` object
(`->painter(Painter::make()->tools([...]))`), or nothing. Every setting also accepts a closure, evaluated like any other
Filament field setting (`$get`, `$record`, `$livewire`… are injected):

```php
->painter(fn (Painter $painter) => $painter->tools(fn (Get $get) => $get('is_draft') ? null : ['crop']))
```

How people use it:

- **Edit a picture:** upload it, then press the pencil button on its preview.
- **Draw a new one:** press **New picture** under the field, pick a size (or a template).
- **Done** puts the picture into the field. **Cancel** (or `Esc`) closes the editor; if something was changed, it asks first. While a save is waiting for the server, **Cancel** stops waiting and returns to the picture; nothing is added to the field.
- The form is saved with its own Save button, as always. Until then the picture is an ordinary pending upload.

## Settings

### Selecting several items

Enable this for each field that needs it:

```php
FileUpload::make('gallery')->painter(fn (Painter $painter) => $painter->multiSelect())
```

With the Select tool, Shift-click to add or remove items, or Shift-drag an empty area to select items fully inside the rectangle. Hidden and locked items are excluded. On touch screens, press **Select several** in the properties strip while nothing is selected, then tap items or drag a rectangle. Escape or changing tools turns this mode off. Use two fingers, Space-drag or the middle mouse button to move the view while this mode is on.

Drag any selected item to move the selection, including the tips of callouts. Arrow keys nudge it (Shift for a larger step); Ctrl/Cmd+D or Duplicate copies it; Delete or Backspace removes it. Each action takes one undo step. Ctrl/Cmd+A selects all visible, unlocked items. Escape clears the selection. Shift-click also works in the layer list.

When two or more items are selected, the strip offers six alignment buttons based on their outer bounds. With three or more, it also offers equal spacing between their centers, keeping the two end items fixed. Resize and rotation handles are hidden, and size, rotation and color cannot be changed together. Fields without `multiSelect()` continue to select one item at a time.

### Tools

The optional `polygon` tool (`->tools([..., 'polygon'])`) draws a closed outline with the current stroke and fill. Click to add corners; click the first corner, double-click or press Enter to finish. Backspace removes a corner and Esc cancels. Switching tools finishes shapes with at least three corners. Drag its four corner handles to resize uniformly. Including it also enables polygon shapes for Blur.

```php
$painter->tools(['pen', 'arrow', 'text', 'redact']);
```

`select` is always there. The others: `pen`, `highlighter`, `line`, `arrow`, `rect`, `ellipse`, `text`, `marker` (numbers),
`image`, `redact` (blur) and `crop`. Without `tools()`, all of them are offered. Unknown names are ignored.

The optional `callout` tool joins a text box to the spot it points at. It is offered only when you list it:

```php
$painter->tools([...Painter::TOOLS, 'callout']);
```

Press on the spot, drag to where the text should go, then type. Clicking without dragging places the box above and to the right. Moving the box keeps the spot fixed; drag the dot to change it. Callouts use the same text styles, form values and editing controls as text, with a box by default. They are kept with the other layers when you reopen the picture or save a template.

The optional `adjust` tool is offered only when you list it:

```php
$painter->tools([...Painter::TOOLS, 'adjust']);
```

Adjust changes brightness, contrast, colors, warmth or black and white (plus one-click Auto enhance) for the selected image. Otherwise it uses the opened photo,
or the bottom image if there is no opened photo. Images locked by a template cannot be adjusted. Drawings on top keep their colors.
The result is burned into the saved image. Fields that keep layers let you change or reset the adjustments when you reopen it.

The optional `magnifier`, `spotlight`, `measure`, `eraser`, `frame`, `heal`, `clone` and `stamp` tools are offered when you list them:

```php
$painter->tools([...Painter::TOOLS, 'magnifier', 'spotlight', 'measure', 'eraser', 'frame', 'heal', 'clone', 'stamp'])
    ->stamps(['APPROVED' => '#16a34a', 'REJECTED' => '#dc2626']);
```

- **Magnifier** places a circular zoom loupe (`2×`–`4×`). Drag the amber diamond handle to pick a different source area connected by a leader line.
- **Spotlight** dims everything outside a rectangle or ellipse (with adjustable dimming and corner radius) to highlight a specific area.
- **Measure** draws a dimension line with end ticks and a live distance badge (`px`, `mm`, `cm`, `m`, `in`, optional scale factor and custom label).
- **Eraser** removes unlocked drawings as you drag over them, leaving locked items and the opened photo intact.
- **Frame** adds non-destructive studio padding, rounded corners, elevation shadow, backdrop gradients (`Sunset`, `Ocean`, `Aurora`, `Peach`, `Slate`, `Midnight`), multi-orb **Mesh Gradients**, a **Blurred photo** backdrop, solid colors, one-click **SNS/EC Ratio presets** (`16:9`, `OGP`, `1:1`, `4:5`, `9:16`), **Device & Browser Mockups** (`macOS`, `Browser`, `Phone`), and **3D Perspective Tilt** (`-25°` to `+25°`) around the picture.
- **Spot heal** (`heal`, shortcut `J`) removes dust, wires, or blemishes automatically using surrounding pixels as a non-destructive layer without picking a source.
- **Clone** paints non-destructive cloned pixels from an `Alt+Click` (or Pick source) target over blemishes or distractions with soft edges.
- **Stamp** places crisp vector symbols (`✓`, `✗`, `⚠`, `★`, `♥`, pin) or tilted double-border rubber stamps (`APPROVED`, `REJECTED`, `DRAFT`, `CONFIDENTIAL`, or custom `->stamps()`).

Smart guides and snapping align items to canvas edges, center and other layers while dragging (`->snap(false)` turns it off; hold `Alt` to bypass temporarily). Toggle the grid (`G`) or live pixel rulers (`Shift+R`). Drag the midpoint handle on any arrow to curve it, straighten tilted photos (`-45°` to `+45°`) or rectify angled documents with 4-corner **Perspective** deskew (offloaded to a Web Worker on high-res photos) inside Crop, develop photos at 60–120fps on a **WebGL2 GPU shader pipeline** (with automatic Canvas 2D fallback) featuring **3D LUTs** (`.cube` import + 6 built-in cinematic looks), **Split Toning**, deterministic **Film Grain**, **Local adjustment masks** (`Linear` / `Radial`), a 6-band **HSL Color Mixer**, one-click **White Balance (`WB`)** eyedropper, **Tilt-Shift** focus blur (`Linear` / `Radial`), interactive **Tone Curve**, **Dehaze**, **Vignette**, live RGB/luminance histograms, Highlights, Shadows, Sharpness, one-click **Remove BG** cutout (Edge flood-fill or All color key, with **Restore / Erase refine mask brushes**, edge **Defringe** and alpha-contour **Drop shadow**), **Copy/Paste look** & custom saved develop presets, Auto enhance, and `Document` / `Vivid` / `Warm` / `Cool` / `Mono` presets inside Adjust, clip images with **Shape masks** (`Rounded`, `Circle`, `Squircle`, `Star`, `Hexagon`), apply **Gradient fills** to shapes and **Gradient text** with custom **Text Outline**, **Curved / Arch text**, drop shadow, letter spacing and line height, add luminous **Outer Glow** and 9 layer **Blend modes** (`normal`, `multiply`, `screen`, `overlay`, `darken`, `lighten`, `soft-light`, `color-dodge`, `difference`), enable **Smart shape** on Pen to auto-convert rough strokes into clean lines/rectangles/ellipses, pick harmonious colors from the automatic **Photo palette**, group/ungroup objects (`Ctrl/Cmd+G` / `Shift+G`), fine-tune exact `X/Y/W/H/°` coordinates in the **Transform Inspector**, double-click layer names to rename them, jump to any step in the **History timeline**, check readability with **Color-blindness vision preview**, navigate zoomed photos with the floating **Mini-Map**, drag the split-screen **Before/After** compare curtain, export PNG/JPEG/WebP at `0.5×`/`1×`/`2×` with live file-size estimation, or press `?` to view all keyboard shortcuts.

Tiled diagonal watermarks can be added via `->watermark('CONFIDENTIAL — {user} {date}', opacity: 0.16, angle: -30, color: '#ffffff', clock: 'server')` or burned server-side with `Painter::watermarkFile($path, $text)`.

Line widths and text sizes follow the size of the picture: **M** is a comfortable thickness on a 800 px screenshot and on a
4000 px photo alike.

Lines, arrows, rectangles and ellipses can use dashed or dotted outlines and a shadow from the bar above the picture.
Arrows can have a head at both ends. New items keep the last choice; the default is solid lines, one arrowhead and no shadow.
Shadows do not affect hit testing and are burned into the saved image.

### Colors

```php
$painter->colors(['#e11d48', '#0f172a', '#ffffff']);
```

The swatches of the color bar, as 6-digit hex colors. People can always pick another color with the last, rainbow swatch.

### Sizes

```php
$painter->sizes(['Banner' => [1200, 630], 'Story' => [1080, 1920]]);
```

Used in two places: the sizes offered for a **new picture**, and the shapes offered by the **Crop** tool. Cropping to a named
size makes the picture exactly that size (a 1600 × 1200 photo cropped to *Banner* becomes 1200 × 630). Without `sizes()`, five
common sizes are offered.

### Flip

The Crop bar offers **Flip left to right** and **Flip upside down** beside Rotate. They mirror the photo and everything drawn on it. Text changes position and rotation but stays readable. Each flip can be undone with Undo.

The buttons appear by default. Pass `false` to hide them for a field:

```php
FileUpload::make('photo')
    ->painter(fn (Painter $painter) => $painter->flip(false))
```

`flip(bool|Closure $condition = true)` accepts a boolean or a closure evaluated for the field.

### Form values in text

```php
$painter
    ->fields(['title', 'price' => 'Price'])          // other fields of the same form
    ->values(['shop' => config('app.name')]);        // anything else
```

Text in a picture may contain `{title}`. Where the picture is drawn, the name is replaced with the value of that form field;
the text itself keeps the name. So when the title of the product changes, opening the banner and pressing Done is enough to
update it — nobody retypes anything. The text tool shows an *Insert a form value…* list with the names you allowed.

- `fields()` takes the names of fields in the same form (relative to the upload field, like `$get()`), optionally with the label
  shown in the list. Their values are read **in the browser, when the editor opens and again when Done is pressed**, so they
  include what was typed but not saved yet.
- `values()` takes fixed values (or a closure). They are evaluated when the page is rendered.
- A name without a value is left as it is (`{title}`), so a typo is visible instead of silently empty.

### Stamp

Burn the date and time, the user's name and form values into inspection, construction or insurance photos to keep evidence with the picture. The editor previews the stamp; Done writes it into the exported image. It is not a layer and is not included in templates.

```php
FileUpload::make('photo')->painter(fn (Painter $painter) => $painter
    ->fields(['title'])
    ->stamp('{date} {user} {title}', position: 'bottom-right'));
```

`stamp(text: '{date} {user}', position: 'bottom-right', clock: 'browser')` accepts strings or closures. Set `text` to `null` or an empty string to turn it off. Text is limited to 300 characters. The four positions are `top-left`, `top-right`, `bottom-left` and `bottom-right`; other values use `bottom-right`. Pass `clock: 'server'` to stamp using the server's clock offset instead of the device's clock.

- `{date}` is the time Done is pressed, in the panel's timezone, formatted as `YYYY-MM-DD HH:mm` (24 hours).
- `{user}` is the logged-in user's Filament name, or empty when nobody is logged in.
- Other names use the current `fields()` and `values()` values. Missing names become empty. Repeated spaces collapse and leading and trailing spaces are removed; line breaks are supported.

The editor stamp is only applied when a photo is opened in the editor and Done is pressed — untouched uploads are not modified. To burn a stamp on the server for every uploaded photo (including photos never opened in the editor), call `Painter::stampFile()` with `Painter::formatStamp()`:

```php
$text = Painter::formatStamp('{date} {user} {order}', ['order' => $record->number]);
Painter::stampFile(Storage::disk('public')->path($path), $text, 'bottom-right');
```

With layers preserved, reopening and pressing Done redraws from the original picture and adds one stamp. With `reeditable(false)` or the flat output option, editing that same image again and pressing Done draws a new stamp over the old one already burned into it.

### Logos and stamps

```php
$painter->images(['Logo' => asset('img/logo.png'), 'Approved' => asset('img/approved.png')]);
```

With `images()`, the **Image** tool first offers these pictures, and a button to choose a file from the device. Without it,
the tool opens the file chooser directly. Pictures can also be pasted (`Ctrl/Cmd+V`) or dropped onto the editor. Use URLs of
your own site (or a host that sends CORS headers); other URLs cannot be drawn into a picture by the browser.

### Fonts

```php
$painter->fonts(['Inter', 'Brand' => '"Noto Serif JP", serif']);
```

Adds fonts to the sans-serif / serif / monospace choices of the text tool. The font must already be loaded on the page (for
example with `$panel->font()` or your own CSS); Painter does not load font files.

### Templates

![A new picture started from the "Sale frame" template, with its layers listed on the right](https://raw.githubusercontent.com/qalainau-labs/filament-warp-painter-docs/main/art/readme-templates.png)

A template is a set of items — a frame, a headline, a logo — that someone saved from the editor for everybody. Templates
appear in two places: on the start screen of a **new picture** (the picture gets the size and items of the template), and in
the **Templates** list of the editor (the items are added on top of the current picture, scaled to fit it).

```php
$painter->templates('banners');            // this field uses the list called "banners"
$painter->templates(false);                // no templates on this field
$painter->canManageTemplates(fn () => auth()->user()->can('manage templates'));
```

- Fields that pass the same name share one list. Without a name, the list is `default`.
- **Saving a template** keeps everything except the photo that was opened and blurred areas: you can design a frame on top of a sample photo and the photo stays out of it.
- Items that are **locked** when the template is saved stay locked for everyone who cannot manage templates: they can use the frame but not move or delete it. (This is a guard against accidents, not a security boundary — the result is a picture made in the browser.)
- Who may save and delete templates: `canManageTemplates()` on the field, or for the whole panel on the plugin. By default, everyone who is logged in. The check is made on the server.
- Templates may contain [form values](#form-values-in-text): a `{title}` in a template shows the title of whatever record it is used on.

### New pictures

```php
$painter->newPicture(false);   // hide the "New picture" button
```

### Output

```php
$painter->output('webp', 0.85);   // 'auto' (default), 'png', 'jpeg' or 'webp'; quality for JPEG and WebP
$painter->maxSize(2400);          // the longest side, in pixels (default 4096, at most 8192)
```

With `auto`, an edited picture keeps the type of the file that was opened, and a new picture is a PNG — or the first of PNG,
JPEG and WebP that the field accepts, when it has `acceptedFileTypes()`. If the field refuses the finished picture (its type or
its `maxSize()`), the editor says so and stays open; the picture that was in the field is not removed. A photo larger than
`maxSize()` is scaled down when it is opened. EXIF data (camera, GPS position) is not copied into the edited picture.

If the upload field resizes pictures before upload (`imageResizeTargetWidth()` and friends), that step is skipped for
pictures coming from Painter — use `maxSize()` and `sizes()` instead.

## How pictures stay editable

When Done is pressed, Painter saves the items of the picture (the *layers*) on your server and writes a short random ID into
the picture file itself — a `tEXt` chunk in a PNG, a comment in a JPEG, a private chunk in a WebP. The picture looks the same
and is a perfectly normal file.

When the pencil is pressed on a picture, Painter reads that ID from the file and asks the server for the layers. This is why
it keeps working after Filament renamed the file, after it moved to S3 or into a Media Library collection, and for every
copy of the file — and why there is nothing to configure per model.

What to know:

- The layers are found only while the file is **byte-for-byte the one Painter made**. If something re-encodes the original (an image optimizer that rewrites originals, a CDN that serves a converted file from the same URL), the ID is gone and the picture opens as a flat photo. Conversions and thumbnails next to an untouched original are fine.
- Each Done makes a new record; older versions of the picture keep theirs.
- Behind the layers, Painter keeps the pictures they use (the opened photo, logos) in `warp-painter/assets` on the default disk, under the hash of their contents. They are private: the editor reads them through signed links that expire. Change the disk with `FilamentWarpPainterPlugin::make()->disk('…')`.
- If the layers cannot be loaded for a passing reason (no connection, the page was open for more than a day), the picture is not opened and the field asks to reload the page — opening it flat and pressing Done would bake the arrows into the photo.
- People who are not logged in can still edit pictures, but nothing is kept on the server for them.

To keep nothing on the server for a field:

```php
$painter->reeditable(false);
```

The picture is then flattened: it looks the same, but opening it again shows one photo.

### Cleaning up

Painter cannot know that a form was closed without saving, or that a picture was deleted later. Schedule the clean-up command
to remove layers nobody opened for a while, and stored pictures no layer or template uses:

```php
Schedule::command('warp-painter:prune --days=180')->weekly();
```

Only the editing data is removed, never an uploaded picture. A picture whose layers were removed opens as a flat photo.
`--dry-run` reports what would be deleted. `--panel=` picks the panel whose disk setting is used (the default panel if left out).

## Hiding parts of a picture

Add `'polygon'` and `'redact'` to `->tools([...])` to show **Shape: Rectangle / Polygon** in the Blur controls. Choose Polygon, click around the area to hide, then click the first corner, double-click or press Enter to close it. Backspace removes the last corner; Esc cancels. This choice applies to the next shape. Polygon blurs can be moved, but have no resize handles. On Done, they merge with everything underneath into a new picture, removing the original pixels, just like rectangular blurs.

Use `->redactStyle('solid')` to change the default redaction mode per field (`'pixelate'` / `'mosaic'`, `'blur'`, or `'solid'`), and `->redactStyles(['solid'])` to restrict which modes are offered. Mosaic and blur strength can also be adjusted with the Strength slider.

The layers from before the blur are deleted when they are yours. Layers a colleague made are not deleted: from then on only that colleague can open them, and everyone else gets the flat picture.


![The Blur tool: a mosaic over a number plate, with the choice of mosaic, blur or solid box](https://raw.githubusercontent.com/qalainau-labs/filament-warp-painter-docs/main/art/readme-blur.png)

The **Blur** tool hides a rectangle with a mosaic, a blur or a solid box. Until Done is pressed, the area is an item like any
other: it can be moved, resized and deleted.

On Done, everything under the topmost blurred area is merged into one picture, and only that merged picture is kept. The
original pixels are not in the saved file, not in the layers, and not in the pictures stored for the layers. Items above the
blurred area (an arrow, a note) stay editable.

If the picture had been edited and saved before without a blur, its earlier layers and the unblurred photo behind them are
deleted from the server at the same moment (all the way back through its earlier edits), so an older copy of the file can no
longer be opened into the unblurred photo.

Two things are outside Painter's reach: **files your app already stored** — the original upload or an earlier edited version,
if the form had been saved with it (replacing the file in the field does not delete the old file from your disk unless your
app does) — and how well a mosaic hides what is under it. For text that must not be recovered — a number plate, a card
number — use the **solid box**.

A template never includes a blurred area or anything under it.

## Tenancy

In a panel with Filament tenancy, layers and templates are stored with the tenant and only visible inside it; a picture made
in one tenant opens as a flat photo in another. Nothing needs to be configured.

If your app separates customers without Filament tenancy, name the key yourself:

```php
FilamentWarpPainterPlugin::make()->tenantKeyUsing(fn () => auth()->user()?->company_id)
```

If tenancy is added to an app that already has layers and templates, give the existing rows to a tenant once:

```bash
php artisan warp:assign-tenant "App\Models\Team" 1 --dry-run
```

## Security

- The editor talks to the server with a token that is created when the field is rendered. It is encrypted, bound to the logged-in user and the tenant, and expires after 24 hours (reload the page to continue after that). What a user may do — keep layers, use templates, manage templates — is decided on the server when the field is rendered, not by the browser.
- A picture can hold up to 2,000 items, a text up to 2,000 characters, a freehand line up to 20,000 points and a polygon up to 500 corners. The editor stops at these limits and says so; the server refuses a picture over them instead of cutting it.
- Layers are stored as data with a fixed shape: unknown keys are dropped, colors must be hex colors, and stored pictures must be PNG, JPEG or WebP files (checked by their contents; SVG is converted to PNG in the browser before it is stored).
- The ID in a picture is 32 random characters. Knowing it is not enough: opening layers also needs a login in the same tenant.

## Keyboard

| Key | Does |
| --- | --- |
| Shift+click | Add or remove an item (`multiSelect()` fields only) |
| Ctrl/Cmd+A | Select all visible, unlocked items (`multiSelect()` fields only) |
| `V` `P` `H` `L` `A` `R` `O` `T` `N` `I` `B` `C` | Select, Pen, Highlighter, Line, Arrow, Rectangle, Ellipse (O), Text, Number, Image, Blur, Crop |
| `Ctrl/Cmd+Z`, `Ctrl/Cmd+Shift+Z` | Undo, redo |
| `Delete`, `Ctrl/Cmd+D` | Delete, duplicate the selected item |
| Arrow keys (`Shift` for bigger steps) | Move the selected item |
| `[` `]` | Send backward, bring forward |
| `Enter` | Edit the selected text; apply the crop |
| `Ctrl/Cmd+Enter` | Finish typing |
| `Shift` while drawing | Straight lines, squares and circles; keep proportions |
| `Space` + drag, wheel, `Ctrl/Cmd` + wheel | Move the view, scroll, zoom |
| `Esc` | Stop what you are doing; deselect; close |

## Translations

Publish the language files to change the wording:

```bash
php artisan vendor:publish --tag=filament-warp-painter-translations
```

## Good to know

- `->painter()` calls `imageEditor()` on the field and adds an `x-init` attribute through `extraAlpineAttributes()`. If you set `extraAlpineAttributes()` yourself, do it before `->painter()` or pass `merge: true`.
- Painter needs the image preview of the upload field (it is on by default; `previewable(false)` hides the pencil button).
- A disabled field shows no pencil and no New picture button.
- Painter needs a connection: the editor and its save talk to the server. In a form that [Warp Offline](https://warpui.com/offline) shows without a connection, the photos can still be taken, but there is no pencil; Warp Offline says under the field that the photos can be drawn on once the device is back online.
- Inside a `Repeater` or `Builder`, every item gets its own editor with the same settings.
- Pictures are drawn in the browser, so text is rendered with the fonts of the device of the person pressing Done.
- Files that are not PNG, JPEG, WebP, GIF or SVG pictures cannot be opened in the editor.
- Pressing Done replaces the picture you opened: the edited picture takes the same place in the field (also with `multiple()` and `reorderable()`). The file that was uploaded before is not deleted from the disk, the same as when you remove a picture from any Filament upload field. To delete it, use `deleteUploadedFileUsing()` on the field.

## Testing

```bash
composer test     # Pest
npm test          # Vitest
```

## Static analysis (PHPStan / Larastan)
The methods this plugin adds to Filament's components with `macro()` (`FileUpload::painter()`) are not declared on the classes, so Larastan reports “Call to an undefined method” for them. The plugin ships a PHPStan extension that tells PHPStan about them, with their real parameters and return types:

- With [`phpstan/extension-installer`](https://github.com/phpstan/extension-installer), there is nothing to do.
- Without it, add the file to your `phpstan.neon`:

```neon
includes:
    - vendor/qalainau/filament-warp-painter/extension.neon
```

The extension reads the macros that are registered when Larastan boots your app, so it needs [Larastan](https://github.com/larastan/larastan) (plain PHPStan does not boot the app). It also covers the macros your own app adds to Filament components.

The setting methods of the plugin class return the plugin, so `$panel->plugin(FilamentWarpPainterPlugin::make()->disk('public'))` passes analysis as it is (no “expects Filament\Contracts\Plugin” error).

## Troubleshooting

### `php artisan warp:doctor`

If something does not work after installing or updating, run:

```bash
php artisan warp:doctor
```

It checks every Warp plugin in your app at once and changes nothing: the installed versions and whether Filament and Livewire meet each plugin's minimum, whether `php artisan filament:assets` was run after the last update, whether all Warp migrations have run, saved rows that a tenant panel cannot see, and the queue (the `sync` driver, failed Warp jobs). It exits with code 1 when it finds an error, so you can also run it after a deploy. Add `--json` for a machine-readable report. If the Warp tables live on a database connection other than the default one, add `--database=<connection>` to check the migrations and tenant rows there. `php artisan about` also shows a short "Warp" section (versions and assets).

When you contact support, please paste the output.

## Support

Questions and bug reports: <https://warpui.com/support?plugin=painter>

## License

Commercial license. See [LICENSE.md](LICENSE.md).

Icons: [Heroicons](https://heroicons.com) (MIT License, © Tailwind Labs, Inc.).
