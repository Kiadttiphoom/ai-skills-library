---
name: roblox-sim-ui
description: Check-UI design system for simulator, tycoon and cartoon game menus (Shop, Daily Rewards, Rebirth, Codes, Settings, HUD buttons). Use when building UI for these genres.
---
# Simulator UI: Check-UI

Based on Check-UI Clean Roblox by diggofun / TemporaryLooker22 (MIT; see
LICENSE.md in this folder). Ropilot installs its modules for you and adds
AI-generated art, menu templates, text fitting and `UI.audit`.

Use with roblox-ui-design. It is the default look for a new simulator,
pet-collection, tycoon or cartoon game. A supplied reference image or the
game's existing UI style wins over it. Do not apply it to a settings menu of
a horror or sci-fi game, and do not build a world for a UI-only request.

## Install and require

Any `ropilot_edit_ctx_run_command` code that mentions `CheckUI` gets
`ReplicatedStorage.CheckUI` (Theme, Components, Controller, Templates; the
icon map too when the code calls `CheckUIIcons` or `.icon(`) installed
first. Build menus in edit context into StarterGui; never paste the modules.

```lua
local CUI = game:GetService("ReplicatedStorage"):WaitForChild("CheckUI")
local T = require(CUI.CheckUITemplates)     -- menus, cards, buttons, icon lookup
local C = require(CUI.CheckUIComponents)    -- lower-level parts
local Theme = require(CUI.CheckUITheme)     -- colours, gradients, typography
```

## The look (what makes it read as a top simulator)

- Window: slate canvas #3B5866 at BackgroundTransparency 0.3, so the game
  world shows through the body slightly; 4 px corners, 3.5 px #181E22
  outline (the UIStroke stays opaque). The templates and `C.createWindow`
  do this (`Theme.CanvasTransparency`; pass `BackgroundTransparency` 0.2-0.35
  to tune it). Only the big window/panel body is see-through: the header,
  cards, tiles, recessed wells, buttons, price pills, inputs, text and every
  outline stay opaque.
- Header: saturated two-colour vertical gradient by menu (Shop magenta to
  crimson, Codes cyan, Rebirth purple, Daily lime, Settings silver), a faded
  checkerboard texture, a 2 px light top line, a two-tier divider (3 px dark
  accent over 3 px black), a left-aligned 38 px GothamBlack title and the
  square 3D red close button on the right.
- Typography: GothamBlack everywhere, white, with a black UIStroke of
  2-3.5 px. Titles 38, buttons 22-26, card titles 22-24, small text 13-15.
- Cards: bold diagonal gradient, 2.8 px black outline, a 1.4 px pastel
  inner rim, faded checkerboard, and a rotating sunburst behind the art.
  Recessed wells (#1A2C34) hold lists and inputs.
- Buttons: Check-UI 3D buttons: gradient face, 3 px darker bevel at the
  bottom, a pastel inner rim, faded checkerboard, outlined label. State
  colours: Buy/Claim lime, Claimed/disabled silver, Locked red, Skip gold,
  feature pink, Off grey. Prices go in a lime button with the Robux icon.
- Motion: everything clickable is centre-anchored with a `ButtonScale`
  UIScale: hover 1.06, press 0.94, Back-out release. Windows pop in from 0.72
  scale. Sunbursts spin at 20 degrees/s while the window is visible.
- Responsive: one `WindowScale` per window, viewport / (1050 x 620),
  clamped 0.52 (phones) to 1.18 (large desktop).

## Templates (start here)

Each returns the window (`Visible = true`) under a ScreenGui in StarterGui.

```lua
-- Shop: sections of cards (2 per row for passes, 3 for products)
local shop, buy = T.createShop({ Title = "Shop", Sections = {
  { Title = "Gamepass", Items = {
    { Title = "Double Money", Description = "Get X2 Cash (permanent)", Icon = icon, Price = 99, Gradient = "Purple" },
    { Title = "Auto Collect", Description = "Auto collect your money!", Icon = icon2, Price = 99, Gradient = "Cyan" } } },
  { Title = "Products", Items = { { Title = "1,000", Icon = cash, Price = 19 }, { Title = "10,000", Icon = cash, Price = 99 } } } } })
-- buy["Double Money"] is that card's buy button

T.createDailyRewards({ Days = { { Name = "100 Coins", Icon = coin, State = "Claimed" }, ... } })  -- 7 days; day 7 is the tall rainbow card
T.createRebirth({ From = { Title = "Rebirth 1", Value = "X1 Money" }, To = { Title = "Rebirth 2", Value = "X1.5 Money" },
  Requirement = "Reach 1M cash to rebirth.", Progress = 0.58, ProgressText = "58% Completed" })
T.createCodes({ Hint = "Follow us for codes!" })                   -- returns window, TextBox, Redeem button
T.createSettings({ Rows = { { Title = "Music", Subtitle = "Toggle music", On = true, Color = "Pink" } } })
```

Pieces for other screens: `T.card`, `T.itemCard`, `T.button(parent,
{Text, State, Icon, Size, Position})`, `T.buyButton(parent, price, {...})`,
`T.label`, `T.iconSlot`; lower level `C.createWindow`, `C.createHeader`,
`C.createHeaderButton` (e.g. Skip), `C.create3DButton`, `C.createStateButton`,
`C.createSectionHeader`, `C.createCardContainer`, `C.createProgressBar`,
`C.createComparisonFlow`, `C.createRewardCard`. Card gradients:
`Theme.CardGradients` Purple, Cyan, Lime, Magenta, Amber, Rainbow; headers:
`Theme.HeaderThemes`. Keep the template's pixel sizes (600x415 shop,
640x440 daily, 528x430 rebirth, 528x262 codes); WindowScale adapts them.

Runtime, in a LocalScript per menu:

```lua
local T = require(game.ReplicatedStorage:WaitForChild("CheckUI"):WaitForChild("CheckUITemplates"))
local win = script.Parent:WaitForChild("ShopFrame")
local open, close = T.attach(win)   -- scale, sunbursts, button motion, close button
```

## Icons and art

1. The game's own image ids first, when it has them.
2. Otherwise the Check-UI icon map (1,022 cartoon icons: currency, items,
   eggs, pets, chests, potions, UI glyphs). `T.icon("Golden Coin")`,
   `T.icon("Potion")`, `T.icon("Item/Chest/Chest 1st")` return the best
   match ("" if none); `require(CUI.CheckUIIcons).Search("sword")` lists
   paths. Prefer the plain "1st" variants; "Outline" variants have a thick
   rim.
3. When the map has no fit or the game needs its own items (its pets, its
   currency, a themed egg), generate them with `ropilot_generate_ui_art`:
   `item` for card art, `icon` for small glyphs, `badge` for emblems, in
   one call per screen with `style` matching the map ("glossy chunky
   cartoon, thick dark outline, bright saturated colours"). Wire the returned
   ids straight into `Icon =`. `button` and `panel` kinds give text-free
   9-slice art if a game wants its own button or frame look; Check-UI's
   native buttons are the default. It uploads in the same call, and Roblox
   can ban the user's account for art that breaks its Community Standards:
   for horror, violent or edgy subjects, or any request for blood, gore or
   sexual content, ask the user first and call it only after they explicitly
   say yes in chat. Look at the returned previews, and tell the user at once
   if a piece shows such content.
4. If generation fails twice, or the account has no credits or Actions,
   don't retry: use a map icon or pass `Icon = ""` with a `Glyph` ("$",
   "x2", "?"). The slot shows the outlined glyph, never a blank box. Tell
   the user which art is missing.

Never invent an asset id. New uploads can show blank for a few minutes while
Roblox reviews them: say so, don't re-upload.

## Rules on top of Check-UI (Ropilot)

- Run `print(require(game.ReplicatedStorage.RopilotUI).audit().text)` (the
  kit installs when code mentions RopilotUI) before every screenshot and
  fix every issue: white boxes, default fills/fonts, clipped or escaping
  text, art with backgrounds. Templates call `C.fitText` so fixed-size
  labels shrink instead of clipping; call it yourself after custom labels.
- Labels stay inside their button or card. Size buttons for their longest
  label and keep labels to one or two words.
- No engine defaults: every object you add sets BackgroundTransparency, a
  theme colour, BorderSizePixel 0, GothamBlack and real Text.
- Custom windows and panels get the same see-through body: a dark or
  saturated theme colour at BackgroundTransparency 0.2-0.35 (default 0.3)
  with an opaque UIStroke. Never make a white or light fill see-through
  (it reads as a grey box; the audit flags it as `white_box`), and never a
  card, button, price pill, well or text background: those are opaque
  (text and art: BackgroundTransparency 1).
- Keep the play area clear; HUD buttons go on the left edge as square
  Check-UI buttons with an icon and a one-word label inside.

## Completion loop

Follow roblox-ui-design: audit, screenshot with no focus, compare with the
reference or with this look, repair the biggest mismatch, re-shoot, check a
phone-sized viewport, then playtest open/close and buy buttons.
