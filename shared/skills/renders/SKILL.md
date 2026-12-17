## Renders and icons (Blender)

When the user wants pictures of models (inventory or shop icons, item thumbnails, renders), render them in Blender and upload them.

1. Get the models into Blender. If they're in the game, find them (`ropilot_search`, `ropilot_listchildren`) and send them with `ropilot_blender_import_model(models)`; pass a folder to send everything in it. Models you built in Blender are already there, each in its own collection.
2. Use the style the user asked for: angle (`view`, or `yaw`/`pitch`), `projection` orthographic for isometric, `style` (standard, ultrabright, clean), `lighting`, `background`, `outline`, `halo`, `sparkles`, `glow`, `gloss`. With no style given, pass none of these: the user's render style from Ropilot settings applies (the result says which), and say so. What the user asks for in chat overrides their settings for that render. For a big batch, render one item first and check it.
3. Render every item in one `ropilot_blender_render` call so they match. Check the contact sheet and re-render any that are badly framed or facing the wrong way.
4. Upload with `ropilot_blender_upload_images(folder)`, unless the user only wants the image files. Look at every image on the contact sheet first: if one shows blood, gore, graphic violence, sexual content, or anything else likely to break the Roblox Community Standards, show it to the user and upload only after they explicitly say yes in chat (see "Uploads to Roblox and moderation").
5. List each item's asset id for the user (`Sword: rbxassetid://123`) and put the ids where they asked, such as ImageLabels or a config ModuleScript. The ids also stay in `renders.json` in the render folder.

