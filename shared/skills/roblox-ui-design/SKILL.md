---
name: roblox-ui-design
description: Build or restyle Roblox UI (HUDs, menus, shops, popups, buttons), matching references and the game genre across devices. Use before creating, laying out or restyling any GUI.
---
# Roblox UI design

## First, look at what exists

- Live Studio is the truth, not source files. Find the UI with
  `ropilot_search("ShopFrame")` and `ropilot_listchildren("game.StarterGui")`,
  then read the menu's hierarchy and properties with `ropilot_listchildren` and
  `ropilot_getproperties`. Never guess a path; check it.
- Reuse what the project has: templates cloned at runtime (often in
  `ReplicatedStorage`), UI helpers such as `std.client.UI.Button`, a theme
  module, image ids, and the `UIStroke`/`UICorner` values other screens use.
  When editing or extending existing UI, match its style exactly.
- Build new UI as instances under `StarterGui` with
  `ropilot_edit_ctx_run_command`, and keep scripts for behaviour.

## Style target and scope

- A supplied reference image is the style target. Match its proportions,
  silhouette, density, typography, surfaces, gradients and icon treatment;
  do not replace it with the kit's default look. Read the actual image,
  not just a verbal summary. Before constructing the screen, record approximate
  normalized x/y/width/height for its main landmarks (window, header, content
  grid, detail panel or HUD groups) from the reference viewport. Use those
  measurements in layout; don't enlarge every control or recenter an off-centre
  drawer to fit a generic template. Keep this brief measurement note in the
  builder so later repairs use the same target. If delegating UI work, include the reference
  image/path, viewport size, requested screen/state and approved asset ids
  in the specialist's task; verify it can access them.
- Without a reference, extend the existing game's style. For a new
  simulator, pet-collection, tycoon or cartoon game, read `roblox-sim-ui`
  and build with its Check-UI templates and components (Shop, Daily Rewards,
  Rebirth, Codes, Settings). Other genres keep their own art direction with
  the RopilotUI kit below; a settings menu alone is not evidence of
  simulator style.
- For UI-only requests, change UI and its required local behaviour only.
  Do not generate a lobby, terrain, lighting, models or gameplay/economy
  systems to decorate the screenshot. Keep the existing world untouched.
- Before layout, inspect the game's approved asset/model pack and image ids.
  Reuse its pets, eggs and currencies across screens. Establish a small theme
  table and asset manifest so later repairs preserve the same visual identity.

## New UI: Check-UI for simulator/cartoon games, RopilotUI for the rest

Simulator, tycoon and cartoon games use Check-UI (`roblox-sim-ui`); don't
mix its windows with RopilotUI windows on one screen. Every other genre uses
RopilotUI. `UI.audit` from RopilotUI checks both.

The kit provides ordinary, themeable instances. Reuse existing game helpers
first; for new screens use the kit where it fits the target. Its window,
HUD and tile compositions are examples, not a mandatory silhouette. Build
reference-specific shells from primitives when that is a closer match:


Choose `toy` for a chunky simulator, `clean` for a light general menu,
`sleek` for sci-fi, `cosy` for warm illustrated games, or `horror` for a
minimal dark theme. These are starting palettes; the reference and existing
UI take precedence. Simulator and cartoon UI use Check-UI instead (`roblox-sim-ui`).

```lua
local UI = require(game:GetService("ReplicatedStorage").RopilotUI)
UI.useStyle("sleek", { Accent = Color3.fromRGB(255, 120, 40), Primary = Color3.fromRGB(255, 120, 40) })
```

`ropilot_edit_ctx_run_command` installs `ReplicatedStorage.RopilotUI` the
first time code mentions it. When using the kit, start builders with the same `useStyle`
line so all screens match; use custom shells when the reference calls for them. Overridable tokens include `Panel`, `Header`,
`Accent`, `Primary`, `Secondary`, `Danger`, `Selected`, `Font`, `TitleFont`,
`Outline` (colour), `EdgeWidth` (px), `Radius` (px); add your own colours to
your own table, not to `useStyle`. Read the result from `UI.Theme`. Everything returns plain
instances; restyle freely.

- `UI.screen(name, displayOrder?)`: a ScreenGui in StarterGui (replaces it).
- `UI.window(gui, title, {Size, Aspect, Position, Subtitle, Close})` returns
  `{Root, Body, Close, Title}`; the header follows the style.
- `UI.button(parent, text, role, {Size, Position, AnchorPoint, Icon, Max,
  LayoutOrder, Quiet})` returns `button, face`; role = `UI.Theme.Primary`
  (buy/claim/play), `Secondary`, `Danger`, `Selected`, `Locked`. Connect
  `face.Activated`; name the button with `Name`, never rename `Face`.
- `UI.tile(parent, name, {Rarity, Icon, Badge, LayoutOrder})`: item card;
  put a `UI.button` in `tile.Footer` with `Size = UDim2.fromScale(1, 1)`.
- `UI.hud(gui, {Currencies = {{Icon, Amount, Plus, Name}}, Level, XP,
  XPText})` returns `{Currencies, SideButtons, Level, XP}`; add
  `UI.sideButton(hud.SideButtons, icon, "Shop", role)` per menu.
- `UI.pill(parent, icon, "12.4K", {Plus})`, `UI.bar(parent, fraction,
  {Text, Color})`, `UI.row(parent, {Title, Subtitle, Icon})` with
  `UI.toggle(row, on)` on its right, `UI.tabs(host, names, selected)`.
- `UI.text(parent, text, {Size, Position, Max, Min, Color, Title, XAlign})`,
  `UI.icon(parent, image, {Size, Position, AnchorPoint, Letter})`.
- `UI.panel(parent, {Size, Position, Color, Alpha, Recessed, Studs})`: any HUD
  card, info box or well. `UI.art(parent, image, {Size, Position, Aspect,
  Button})`: every generated or uploaded illustration (transparent,
  borderless, aspect-locked). `UI.studs(surface)` tiles studs on a surface.
  `UI.artButton` / `UI.artPanel` place generated button/panel art;
  `UI.bind(button, fn)` gives press feedback to either kind of button.
- `UI.button(..., {Icon, Stack = true})` puts the icon above a label that
  stays inside the face (side/menu buttons). `Face.Label` is top-left
  anchored; when you move any label, check its AnchorPoint first.
- `UI.audit(root?)` lists UI defects (see "Self-check" below).
- Layout: `UI.grid(frame, cellSize, padding?, maxPerRow?)`, `UI.list(frame,
  horizontal?, padding?)`, `UI.pad(frame, scale?)`, `UI.new(class, props)`.
- Runtime (LocalScript): `UI.bind(button, fn)` hover/press feedback,
  `UI.popIn(window.Root)`, `UI.short(n)` = 1.2K. Both honour Reduce Motion.

Layout and hierarchy, kit or not:

- Match the reference's visible columns, rows and occupied screen area.
  There is no fixed tile-count ceiling: a collection index may need a dense
  4x3 grid, while a pass shop needs larger illustrated cards. Preserve readable
  labels and make a separate responsive layout when that density cannot fit.
  Without a reference, choose density from content and viewport, not a quota.
- Use role colours consistently within the game's theme. Gradients may be
  strong, glossy or multi-stop when that matches the target; do not flatten
  saturated reference art into subtle gradients.
- Short words: "BUY", "CLAIM", "EQUIP", a 2-4 word tagline at most, never a
  sentence of grey subtitle.
- HUD: keep the centre clear. Use `UI.hud` only when its composition fits;
  match reference positions and unboxed counters with primitives when needed.
- Main menu: big title art or LuckiestGuy title, one huge green PLAY, smaller
  secondary buttons. Keep the 3D world visible behind it.

## Icons and images

Icons make the most difference. Use real images, never emoji or invented ids:

1. The project's own image ids, or images the user gives you.
2. Items that exist as models: render them with `ropilot_blender_import_model`
   and `ropilot_blender_render` (game-icon style), then
   `ropilot_blender_upload_images`. Reuse existing approved renders first;
   do not create substitute pets when the game already has an asset pack.
3. Missing illustrations: use `ropilot_generate_ui_art` when available. Batch
   matching pieces in `art` (up to 9): `icon` for small UI glyphs, `item` for
   larger pet/product illustrations, `badge` for emblems, `banner` for wide
   decorative offer art (at most 3 banners), `button` for text-free button
   bases (up to 3; the reply adds pressed/disabled states and SliceCenter),
   `panel` for a 9-slice window frame (up to 2). Place them with
   `UI.artButton(parent, ART.Buy, "BUY", {Size})` and
   `UI.artPanel(parent, ART.Frame, {Size})` (returns the frame and its
   Content); never type text into the art. Keep text and prices as native
   UI, not baked into a whole-screen image. Each kind group (square pieces,
   banners, buttons, panels) is one sheet; reuse approved art before
   spending on another set.
   For a reference-driven screen, pass the actual attachment/frame through
   `reference_path` when the desktop adapter supports it, or `reference_image`
   as its schema describes. Omit the style preset to inherit the reference's
   art direction. If the call is refused because `reference_path` can't be
   sent, call again without it and describe the reference's art style
   (rendering, outline, lighting, palette) in `style`; never paste base64 by
   hand. Without a reference, use a style matching this game's genre. For 5+
   pieces or any banner pass `timeout_seconds` 240.
   It uploads in the same call, and Roblox can ban the user's account for art
   that breaks its Community Standards: for horror, violent or edgy subjects,
   or any request for blood, gore or sexual content, ask the user before
   calling it, and upload only after they explicitly say yes in chat. Look at
   the returned previews even for clean requests (image models add gore on
   their own) and tell the user at once if a piece shows such content.
   Keep returned ids in one `ICONS` table and reuse them across screens. New
   uploads may be blank during Roblox moderation; report that, don't re-upload.
   If the art tool is absent, use the available icon tool within its real
   schema or leave labelled slots and report the missing illustration. If it
   errors or times out twice, stop: finish the UI natively with labelled art
   slots and tell the user which art is missing.
4. Settings, arrows and close glyphs can use native text/simple shapes. If
   illustration generation is unavailable, keep labelled art slots and
   report the missing art; do not pass letter badges off as final pet art.

## Surface rules (checked by UI.audit)

Roblox's defaults are what make UI look unfinished: a new Frame, TextLabel or
ImageLabel has an opaque white or grey fill, a border and the Legacy font.

- Never leave an engine default. Every GuiObject you create sets
  `BackgroundTransparency` (1 for text and art), a theme `BackgroundColor3`
  when it has a fill, `BorderSizePixel = 0`, the theme font, `TextColor3`
  and real `Text`. Build with the kit (`UI.text`, `UI.panel`, `UI.art`,
  `UI.button`) or `UI.new` with all of these set; never a bare
  `Instance.new("TextLabel")` or a bare TextButton.
- Every TextLabel on art, a panel or a button: `BackgroundTransparency = 1`.
- Every image: `BackgroundTransparency = 1`, no border, `ScaleType.Fit`,
  aspect locked, and no UICorner/UIStroke/UIGradient on the image itself.
  Don't sit art on a light plate; it should read as an object on the surface.
- Every button has a real base: a coloured face (kit `UI.button`, or your
  own: fill + `UIGradient` + `UIStroke` outline + `UICorner`, and in
  raised styles a darker lip under it) or approved button art. Never text
  floating on nothing, and never a white/grey default TextButton.
- Text inside buttons and cards: `TextScaled` with a
  `UITextSizeConstraint` (MinTextSize 9-12, so it shrinks rather than
  clips), about 8% side padding, and inside its parent's bounds. Size the
  button for its longest label; shorten labels ("ROCKS", not "MY ROCKS")
  rather than letting them hang out of the button.
- Panels and HUD cards are opaque or near-opaque theme colour with an outline;
  in raised/simulator styles add the lit gradient and studs (the kit does).
  Keep decoration behind text and art, never on top of it.
- Prefer a slightly see-through main window body: a big menu window or panel
  in a dark or saturated theme colour at `BackgroundTransparency` 0.2-0.35
  (default 0.3) lets the game show through (Check-UI windows do this). Its
  `UIStroke` outline stays opaque, and so does everything on it: header bar,
  cards, tiles, buttons, price pills, wells and text plates. Never a
  translucent white or light fill (it reads as a box; `white_box`).

## Layout essentials

- Scale for panels and regions, offset for strokes and padding. Keep shapes
  with `UIAspectRatioConstraint` (windows already have one). Centre with
  `AnchorPoint = Vector2.new(0.5, 0.5)` at `UDim2.fromScale(0.5, 0.5)`; pin to
  corners with AnchorPoint `(1, 0)`, `(0, 1)` and so on.
- A layout object positions its parent's direct GuiObject children, so their
  `Position` does nothing. Put decorations, headers and backgrounds outside
  the layout container; keep only intended cells/rows inside it. `UIGridLayout` with scale `CellSize` keeps cells square only
  with a `UIAspectRatioConstraint` inside each cell.
- `ScrollingFrame`: `AutomaticCanvasSize` on the scroll axis with
  `CanvasSize = UDim2.new()`, layout inside, padding so the bar doesn't cover
  content.
- `TextScaled` text needs a `UITextSizeConstraint` (the kit adds one). Use
  `TextWrapped` for multi-line text.
- One ScreenGui per layer (HUD, Shop, Popups) with `ResetOnSpawn = false`;
  order with `DisplayOrder`. Open/close by toggling `Visible` or `Enabled`.

## Input, devices, motion

- Buttons fire on `Activated` (mouse, touch, gamepad). Touch targets at least
  44 px on a phone; leave the bottom-left thumbstick and bottom-right jump
  areas clear. Keep `ScreenInsets = CoreUISafeInsets` for anything clickable.
- Use genre-appropriate feedback (`UI.bind`, `UI.popIn` respect Reduce Motion):
  stronger bounce for toy styles, restrained motion for sleek/horror UI.
  Update UI from events or data observers, not every frame.

## Validate, screenshot, repair

1. Self-check. Run `print(UI.audit().text)` (edit context covers
   StarterGui; in a playtest client it covers PlayerGui) with every menu
   built. Fix every `default_look` (white/grey default fill or font), `white_box`,
   `art_background`, `art_decorated`, `icon_on_plate`, `text_clipped`,
   `text_outside`, `canvasgroup_text` and `small_target` before you take
   the screenshot, then run it again; a screen is not done with audit issues.
   Without the kit, do the same walk yourself: GuiObjects with
   BackgroundTransparency < 1 and white BackgroundColor3 behind text/images,
   images with a visible background, and text with `TextFits == false` or
   drawn outside its button.
   Then inspect the hierarchy. For each list/grid count its direct
   GuiObject children and compare with the intended items. Check actual
   row/column count, cell dimensions, padding and scroll canvas extent;
   a decorative Frame can silently consume a grid cell. Check bounds,
   clipping, text fit, layering and safe areas at the target viewport.
2. Take `ropilot_studio_screenshot` with no focus for the UI over the current
   world. Open and inspect the returned image. A successful Lua execution
   or an instance count is not visual validation.
3. Compare side by side with the reference when supplied: window size and
   position, header height, rows/columns, surface opacity, outline weight,
   font scale, art silhouette, spacing and controls. Without one, compare
   against the chosen genre/theme. Fix the biggest visual gap first. Can a
   player spot the main action at phone size?
4. Repair that region in the existing code and screenshot again. Preserve
   correct regions and asset ids; do not regenerate the entire screen to fix
   one card. Repeat until no material mismatch remains, or report the exact
   remaining gap and blocker. Do not call missing or unmoderated art complete.
5. Check a phone-sized layout (44 px touch targets, safe areas, readable text)
   and playtest opening/closing, scrolling and buttons with real clicks via
   the normal playtest workflow. Stop every playtest. If a tool, viewport or
   runtime is unavailable, report that check as unverified.
