---
layout: post
postid: PO-260712-01
permalink: /posts/2026-07-12-Lessons-from-PRISONIA-part-3.html
type: post
lang: en
locale: en_US
title: "Lessons from PRISONIA, part 3"
description: "SapphireFS, PaneUI, Dingo tilemap system, SPITE npcs, SmartObjects"
date: 2026-10-04T00:00:00+02:00
categories:
  - Post
tags:
  - 2026
  - PRISONIA
  - Devlog
  - Game
  - Game development
  - AlexTECPlayz
  - State of affairs
  - Project Jailbird
image_banner_link_lq: https://raw.githubusercontent.com/alextecplayz/alextecplayz.github.io-media/refs/heads/main/assets/post-thumbnails/2026-12-08-lessons-from-prisonia-part-three-lq.webp
image_banner_link: https://raw.githubusercontent.com/alextecplayz/alextecplayz.github.io-media/refs/heads/main/assets/post-thumbnails/2026-12-08-lessons-from-prisonia-part-three.webp
toc: true
highlight: vsc
---

*The article was initially slated for October 4, 2026, but work delayed finishing it, and at the end of Nov / beginning of Dec I also added SapphireFS + PaneUI. Sorry not sorry :p*

## SapphireFS

Arguably one of the 'new' features that's not just helpful for PRISONIA, but for any other of my games. SapphireFS is a layered chunk/patch/mod loader system shamelessly inspired by IO Interactive's Glacier2.

Say I release the game and want to enable easy mod support. But what if players want to retexture my textures, as an example? SapphireFS jumps in to do just that. Here's how it works:

say I have this folder tree:

```
./
├── GAME_BASE/
│   ├── Maps/
│   │   └── L_SceneTestUISprite.tscn
│   ├── Textures/
│   │   └── UI/
│   │       └── Sprite_UI.png
│   ├── L_TestUISprite.tscn
│   └── manifest.json
├── GAME_BASE_patch1/
│   ├── Textures/
│   │   └── UI/
│   │       └── Sprite_UI.png
│   └── manifest.json
├── Mods/
│   └── mod1/
│       ├── Textures/
│       │   └── UI/
│       │       └── Sprite_UI.png
│       └── manifest.json
└── blacklist.txt
```

a mod doesn't need to go through some complex mechanism to find and replace the texture, or some shenanigans.

You just put the file in the same path the original file would be. At runtime, the priority is Mods > Patches > original content chunks. I'll list file paths directly in the game in the mod studio.

So if you enable mod1, it will directly use Sprite_UI.png from its folder, instead of the one in the patch, and then the one in the original chunk.

Chunk files packaged use the .spharc file extension (just a .zip file renamed), and someday, .spharck (encrypted .zip files). SapphireFS restricts Resources to only use packaged chunks, but mods don't have to create their own .zip, .spharc files, they can just plop the folder as-is in Mods/(modname)/ and it'll work, as long as it has a manifest.json.

The manifest.json so far has:

```json
{
	"chunkName": "GAME_BASE",
	"relativePath": "res://GAME_BASE/",
	"name": "Mod name",
	"description": "Hello, I'm a mod that retextures Sprite_UI so it's all red :p",
	"id": "mod1",
	"thumbnail": "relative/path/to/thumbnail.png",
	"version": "0.1.0" 
}
```

- `chunkName` - this one is used exclusively by content chunks in Resources/, lets me rename chunks to whatever I want
- `relativePath` - a requirement for mods and content chunks, patches, uses res:// from the 'project' root folder, this is what you'd use if you'd want to access or retexture res://GAME_BASE/Textures/UI/Sprite_UI.png for example, relativePath just tells SapphireFS what to overlay your mod over.
- `name` - mod name
- `description` - mod description, optional
- `id` - ID must be unique to mods, so I suggest you use uuids for example, or moddername.mod, moddername.collection.mod, etc. up to you really
- `thumbnail` - optional, uses a default thumbnail provided by the game if not specified
- `version` - it's a String so it can be whatever, not necessarily numbers only.

I'm working on the PRISONIA mod API as well, as I'd want to let players create their own mods that add new stuff to the Catalogue, NPCs, SmartObjects, and so on, but this is not quite yet done, and neither is my move to SapphireFS, I still have some spots where I need to replace the preload() and load() functions with SapphireFS versions of them.

But so far, from my testing, it works wonderfully!

So this means the installation folder for PRISONIA could be, for example,

```
./
├── Mods/
├── Resources/
│   ├── chunk0.spharc
│   └── chunk0_patch1.spharc
└── PRISONIA binary
```

but again, it's not quite complete, I'm still thinking how to handle edge cases such as Android, because I'd have Google Play and Itch versions, and I'm wondering if I should either package the chunks in the private app data folder, or move them once they're installed to a user-accessible folder like Documents/VantaInteractive/PRISONIA/, with the rest of the mods and user data?

Once again, I fucking dislike Android, and I heavily dislike Google's almost complete ignorance of useful QOL additions for games. Why is there no fucking Games/ folder in the internal storage by default, and a mechanism to access it via SAI, etc. to create your own folder (e.g Games/VantaInteractive/PRISONIA)? Why did we have to rely on the ancient All files access permission bullshit to do this (e.g. Minecraft)?

Sure, adding controller support is nice and all, but why is such a simple QOL improvement not added? I don't want to implement an in-game backup system, or to rely exclusively on the system's backup system (Google Backup for GAPPS devices, Snapseed on LineageOS and LineageOS derivatives). Absolutely moronic, do better Google.

## PaneUI

...I have a confession to make.

I don't like visual UI editing, never did. I couldn't stand it on Blogger, Wix, Wordpress, it's why I never used Bootstrap Studio, I tolerate it in Unreal Engine and Godot. Heck, in Unreal you can't even create the widgets programatically AFAICT, you really must use Widget Blueprints or you're not getting any UI.

another feature yoinked from Source, PaneUI is similar to PanoramaUI, but I don't use CSS-like markup for styles, although I might in the future because it looks quite a bit ugly as-is, even with my custom syntax highlighter in place, although I *doubt* it'll help much...

Don't get me wrong, I like creating UIs in Godot, it's fine, serviceable, and it helps to quickly prototype stuff. but for some reason it just feels icky to instantiate `.tscn`, `.scn`, `.res` files from gdscript. Not so much with `.paneui` even though it's literally the same thing, minus visualizing UI while building it. I don't know what's wrong with me in this regard but hey, if it works...

so I rebuilt the Console UI with PaneUI and shaved off ~120 lines because it's kinda not comfy to create UI with gdscript when it takes like 9 lines to set some theme overrides (which are the bad, and worse in PaneUI) and such. I get that it's not indicated to always create UIs with GDScript but instead rely on the powerful scene editor, but again, it's a personal ick for whatever reason that I don't necessarily like using it for 'serious projects'.

This is how the console.paneui file looks like:

```xml
<ui>
	<style>
		<!-- custom classes -->
		<CustomClass id="fill_hv" size_flags_horizontal="Control.SIZE_EXPAND_FILL" size_flags_vertical="Control.SIZE_EXPAND_FILL"/>

		<CustomClass id="cis_style" text="</> CVr/GDs" theme_font_size="12" toggle_mode="true"/>
		<CustomClass id="cduit_style" text="🚧 DevUI" theme_font_size="12" toggle_mode="true"/>
		<CustomClass id="cfuit_style" text="▼ Filter output" theme_font_size="12" toggle_mode="true" size_flags_horizontal="Control.SizeFlags.SIZE_EXPAND"/>
		<CustomClass id="cnwt_style" text="🗗 Toggle embedded mode" theme_font_size="12" toggle_mode="true" size_flags_horizontal="Control.SizeFlags.SIZE_SHRINK_END"/>
		<CustomClass id="cll_style" bbcode_enabled="true" scroll_following="true" scroll_following_visible_characters="true" context_menu_enabled="true" selection_enabled="true" size_flags_horizontal="Control.SIZE_EXPAND_FILL" size_flags_vertical="Control.SIZE_EXPAND_FILL" focus_mode="Control.FocusMode.FOCUS_ALL" theme_constant_line_separation="-1" theme_constant_text_highlight_v_padding="0" theme_font_size_normal_font_size="12" theme_font_size_bold_font_size="12" theme_font_size_bold_italics_font_size="12" theme_font_size_italics_font_size="12" theme_font_size_mono_font_size="12" texture_filter="CanvasItem.TEXTURE_FILTER_NEAREST" texture_repeat="CanvasItem.TEXTURE_REPEAT_DISABLED"/>
		<CustomClass id="cib_style" custom_minimum_size="Vector2i(0, 25)"/>
		<CustomClass id="cif_style" placeholder_text="Execute a console command..." keep_editing_on_text_submit="true" emoji_menu_enabled="false" clear_button_enabled="true" size_flags_horizontal="Control.SIZE_EXPAND_FILL" theme_font_size="12"/>
		<CustomClass id="gdsc_style"  symbol_lookup_on_click="true" symbol_tooltip_on_hover="true" line_folding="true" gutters_draw_breakpoints_gutter="true" gutters_draw_bookmarks="true" gutters_draw_executing_lines="true" gutters_draw_line_numbers="true" auto_brace_completion_enabled="true" auto_brace_completion_highlight_matching="true" wrap_mode="TextEdit.LineWrappingMode.LINE_WRAPPING_BOUNDARY" indent_wrapped_lines="true" scroll_smooth="true" scroll_past_end_of_file="true" syntax_highlighter="res://addons/Sapphire/Development/CodeHighlight.tres" highlight_all_occurrences="true" highlight_current_line="true" draw_control_chars="true" draw_tabs="true" draw_spaces="true" custom_minimum_size="Vector2i(300, 300)" size_flags_horizontal="Control.SizeFlags.SIZE_EXPAND_FILL" theme_font_size="12" visible="false"/>
		<CustomClass id="gdss_style" text="Send GDScript" toggle_mode="true" size_flags_horizontal="Control.SizeFlags.SIZE_EXPAND_FILL" theme_font_size="12" visible="false"/>
		<CustomClass id="cfsc_style" custom_minimum_size="Vector2i(300, 300)" size_flags_horizontal="Control.SizeFlags.SIZE_EXPAND_FILL" horizontal_scroll_mode="ScrollContainer.SCROLL_MODE_DISABLED" visible="false"/>
		<CustomClass id="cf_style" custom_minimum_size="Vector2i(300, 300)" size_flags_horizontal="Control.SizeFlags.SIZE_EXPAND_FILL" size_flags_vertical="Control.SizeFlags.SIZE_EXPAND_FILL"/>

		<!-- Resources -->
		<StyleBoxFlat id="cvpn_style" bg_color="#212121" corner_detail="1" anti_aliasing="false" content_margin_all="0"/>
	</style>
	<VBoxContainer name_id="CVBX" layout_preset="Control.PRESET_FULL_RECT">
		<HBoxContainer name_id="ConsoleButtons">
			<Button name_id="ConsoleInputSwitcher" class="cis_style" toggled="toggle_console_input_mode()"/>
			<Button name_id="ConsoleDevUIToggler" class="cduit_style" toggled="_on_console_dev_ui_toggler_toggled()"/>
			<Button name_id="FilterUIToggle" class="cfuit_style" toggled="_on_console_filter_ui_toggle_toggled()"/>
			<Button name_id="NativeWindowToggler" class="cnwt_style" toggled="_on_consoleNativeWindowToggler_toggled()"/>
		</HBoxContainer>
		<PanelContainer name_id="CVPN" class="fill_hv" theme_stylebox_panel="cvpn_style">
			<VBoxContainer name_id="CVPN_VBX">
				<RichTextLabel name_id="ConsoleLogLabel" class="cll_style"/>
			</VBoxContainer>
		</PanelContainer>
		<HBoxContainer name_id="ConsoleInputBox" class="cib_style">
			<LineEdit name_id="ConsoleInputField" class="cif_style" gui_input="_on_console_inputfield_gui_input()" text_submitted="onConsoleInputField_on_text_entered()" text_changed="onConsoleInputField_text_changed()"/>
			<CodeEdit name_id="GDScriptCodebox" class="gdsc_style"/>
			<Button name_id="GDScriptSubmit" class="gdss_style" pressed="sendGDscript()"/>
			<ScrollContainer name_id="ConsoleFiltersSC" class="cfsc_style">
				<VBoxContainer name_id="ConsoleFilterBox" class="cf_style"/>
			</ScrollContainer>
		</HBoxContainer>
	</VBoxContainer>
</ui>
```

it was surprisingly really easy to get this up and running initially, but then the code got uglier as I tacked on more things. Theme attributes are the worst, how I wish they could disappear in Godot 5, and just use regular GDScript like button.font or button.theme.font = _font_normal instead of *fucking* button.add_theme_font_override("font", _font_normal), JFC 😮 In this regard, (Control).theme.(override) would actually be very pleasing and simple, not only do you benefit from the built-in autocomplete and suggestion system in the script editor, but it just looks *plain better* and is such a useful visual QOL improvement.

PaneUI doesn't require you to use those custom `<ui>`, `<style>`, `<CustomClass>` elements, so if you don't have anything to add inside the file to declare (e.g. resources, classes), just plop them as-is:

```xml
<PanelContainer size_flags_horizontal="Control.SIZE_EXPAND_FILL" layout_preset="Control.PRESET_FULL_RECT">
	<RotationContainer>
		<Button id="BtnPlsPressme2" text="Hello, I'm a button!" pressed="press_me_pls()"/>
		<RichTextLabel bbcode_enabled="true" text="[b]BBCode enabled[/b], [i]this is a RichTextLabel :3[/i]"/>
	</RotationContainer>
</PanelContainer>
```

if you add the UI file in a script like

```gdscript
var paneui : Sapphire_PaneUI = Sapphire_PaneUI.new()
var ui = paneui.build_file("res://path/to/file.paneui", self) # (the second argument is the callback target, it's optional)
```

then you can access that script's methods and functions. Which enables you to create files such as:

```gdscript
extends Control

var test_text_string : String = "Hello! If you are reading this, $values work!"

func _ready() -> void:
	self.set_anchors_and_offsets_preset(Control.PRESET_FULL_RECT)
	var spui := Sapphire_PaneUI.new()
	var ui := spui.build_file("res://private/tests/test_paneui_ui.paneui", self)
	if ui != null: add_child(ui)
	var submit_button := spui.get_node_by_id("BtnPlsPressme") as Button
	if submit_button != null: submit_button.disabled = true
```

and the associated .paneui file:

```xml
<ui>
	<style>
		<StyleBoxFlat id="color1" anti_aliasing="false" skew="Vector2(5,2)" bg_color="Color(0.0,1.0,1.0,1.0)" border_width_left="50"/>
		<CustomClass id="fill" size_flags_horizontal="Control.SIZE_EXPAND_FILL" layout_preset="Control.PRESET_FULL_RECT"/>
	</style>
	<PanelContainer class="fill" theme_stylebox_panel="color1">
		<Button id="BtnPlsPressme" text="Hello, I'm a button!" pressed="press_me_pls()"/>
		<CustomUIElement layoutfile="res://private/tests/test_paneui_ui_customelement.paneui"/>
		<Label text="$test_text_string"/>
	</PanelContainer>
	<script><![CDATA[
func press_me_pls():
	print("Hello from the UI file!")
]]></script>
</ui>
```

which uses a combination of things:

`<StyleBoxFlat>` is declared as a resource directly in `<style>`, with id color1 so it can then be reused by elements, a `<CustomClass>` to let nodes fill their layout if possible, a Label that uses the parent's var test_text_string via $test_text_string, and inline gdscript in `<script>` with `<![CDATA[ ... ]]>` so XML doesn't throw a fit about it. The console.paneui doesn't have any inline gdscript, it just calls their respective functions from console.gd that creates the UI. A `<CustomUIElement>` with the layoutfile argument can add a child .paneui file to the current one. Any GDScript present in that file's `<script>` gets flattened with the one in the current file, so make sure you don't have functions using the same name. Might change this in the future, might not IDK.

theme properties and overrides are the worst, I have mentioned, they're just different for the sake of being different, and I really don't want to hardcode shit like that in PaneUI, which is why currently they're a mess.

Adding `theme_font_font="res://addons/Sapphire/Assets/Fonts/JetBrainsMono-Medium.woff2"` doesn't work, but then it works for stuff like `theme_font_size_bold_font_size` because I first trim theme_, match font/constant/font_size/stylebox and then call their respective functions. It's a mess, and I really hope they change this in Godot 5. This makes me dread harcoding this theme bullshit in Schema as well, which I haven't touched in a while but relies entirely on ClassDB and ProjectSettings to get nodes, properties, custom classes declared in the project, etc. I'm not alone in this suffering, and there is a [proposal for Godot 5.0](https://github.com/godotengine/godot-proposals/issues/2832), although it mentions turning Theme into Configuration which is...meh. But the rest of it mirrors my sentiment, I just want to set stuff via button.theme.font instead of button.add_theme_font_override("font", "res://path/to/font.woff2").

*PS: PaneUI isn't actually restricted to Control nodes, it works with any Node, I had to expand the supported list to include `Window`s which are Nodes, so hey I could create entire 3D scenes with this, we'll see :p*

PaneUI will return...in PRISONIA for modders, of course. I wouldn't want to restrict *choice*, so you'd basically have GDScript, PaneUI and Schema which you could use to create mods. Use whichever one you want or find suitable, *I won't judge*.

## Continuing the tilemap with a shader

I guess my intiuition was right all along. I was playing around with adding shaders (e.g. clouds, rain/snow) and I worked on the tilemap shader as well to finally have animated water, terrain accumulation, and I eventually managed to basically layer everything, which means the finalized tilemap only draws 1 large quad per floor.

So the difference from the last post's addendum, is going from this:

| System                                                                         | Draw calls | Primitives | Raster objects |
| ------------------------------------------------------------------------------ | ---------- | ---------- | -------------- |
| Jailbird.TileMap (chunkHolder, 16 32x32 chunk forming a map size 128x128)      | 112        | 590        | 295            |

to this:

| System                                                                         | Draw calls | Primitives | Raster objects |
| ------------------------------------------------------------------------------ | ---------- | ---------- | -------------- |
| Jailbird.TileMap (chunkHolder, 1 128x128 chunk forming a map size 128x128)      | 7         | 14         | 7              |

Now I can basically draw the quad as large as I'd like.

(theoretically I could perhaps draw all floors as part of 1 quad, but that would make it very hard to run on mobile).

Unfortunately, this means bad news on Android lower mid-range phones like my Redmi Note 11, because at 1.0 (100%) resolution scale, it only runs at 1 FPS, it starts to work better only around 0.15 (15%) resolution scale, while on the lowest floor. The reason of this massive performance issue is that the shader basically has to run all operations for all tiles, which means a lot of operations per visible pixel of the tilemap. And that's per floor layer, add it all up and on the 6th floor (ground level) you're looking at 1 FPS at 1.0 scale, or 7 FPS at 0.15 scale, while on the lowest you'd get ~17 FPS at 0.15 scale.

It probably won't be an issue for current gen upper midrange phones, but flagship Android phones would be the recommended way to play on mobile. For desktop it's not a problem, computer GPUs can handle significantly more operations, my GTX 1650 is handling this with no performance dips.

So, that's problematic. Discard mobile altogether or restrict it to high-end phones, then?

**!! WRONG !!!!!!!!!!!!!!!!!!!**

## Dingo

{% aside %}
First of all, sorry to keep pulling the Uno reverse card. Parts 1 and 2 both had the same kind of wording: '*aha, you read through the section before, now discard all of it because here is a new tilemap system*', but that's just how development goes sometimes.

To be frank, I have had many moments during development where I kept second-guessing myself and thinking if I should drop PRISONIA altogether, and that it will never work the way I want it to. It's just one of the struggles you experience as a gamedev.

I don't want to jinx it and then in P4 you'd get another '*AHA Dingo was good, but check this out! I rebuilt the tilemap system for the 15th time!*'.
{% endaside %}

Five stashed iterations and tests on how to achieve better performance through multiple unsuccessful attempts, and here is the result.

**Introducing Dingo, a very high performance, multi-layer, multi-floor tilemap system** that is used by PRISONIA, and will be used by other such projects in the future (because yes, I plan on making more top-down management games in this art style in the future, PRISONIA didn't cause me enough suffering and pain, I'm a sadist at times).

The trick to achieve high performance? UI nodes. PanelContainers with StyleBoxTextures that give you the illusion of many tiles in the background.

But hold on, I'm getting a little ahead of myself and ruining the surprise. You'll find a TL;DR at the end of the section if you're impatient.

### Overview and core design

Dingo is a single gdscript file with multiple classes, I was tired of separating them into their own files, and because I do plan for the future *sometimes*, so a project-agnostic tilemap system was the best approach, and it was something I wanted to finally finish for so, so long.

It supports multiple floors with 12 logical layers per floor (Background, Floor, Wall, Room, Objects, Ceiling, Ventilation, Utility Pipes, Utility Electrical, Utility Connections, Blueprint, Planning/Deployment), with maps of any size and as many floors as you would ever need. Unlike Godot's own TileMap (deprecated) and TileMapLayer, Dingo uses a chunked, quadrant-based architecture with deferred rendering and on-demand caching to achieve this scalable performance.

Dingo is composed of 14 internal classes:

- Dingo_Adapter, to which you adapt your tile catalogue / database / etc., so that it passes data correctly to Dingo
- Dingo_Autotiler, which is just the Jailbird tilemap autotiler system I had before; it comes with built-in tile variants, bit layouts, a classifier and a variant resolver.
- Dingo_Data, the built-in data store
- Dingo_Data_Chunk, an 'interval' chunk. More on this later.
- Dingo_Data_Layer, stores chunks for one logical layer
- Dingo_Queue, the built-in tilemap action queue (e.g. updates, tiles being built, deleted)
- Dingo_Placement, the built-in tilemap placement system which is mostly just a continuation of the old Jailbird_TileMap_Placement code
- Dingo_Tilemap, the built-in tilemap system which uses UI (`Control`) elements and 2D nodes
- Dingo_Tilemap_Quadrant
- Dingo_Tilemap_Background_Chunk
- Dingo_Tilemap_Chunk
- Dingo_Tilemap_Layer
- Dingo_Tilemap_Floor
- Dingo_Navigation, the built-in navigation system

That is achieved through these core design principles:

1. Separate data and rendering: Dingo_Data stores the data in a compact, chunked format, while Dingo_Tilemap actually handles rendering, through a hierarchy of Control nodes.
2. Hierarchical chunking
	
	The tilemap is divided into three levels:
	- **Tiles** are individual 8x8px cells.
	- **Chunks** are 8x8 tile blocks.
	- **Quadrants** are 128x128 tile regions / 16x16 chunks.
	
	This hierarchy is important for two main reasons:
	1. Autotiling only rebuilds the affected chunks, which means no noticeable hitches when you draw large swaths of tiles.
	2. Navigation caching is at the quadrant level, so navigation is faster to build.
3. Lazy evaluation. Nothing is computed until it's needed. Navigation is initialized when NPCs query them. Dirty chunks are rebuilt only when the rendering pipeline reaches them, which means memory usage is proportional to the active gameplay areas.
4. Navigation updates are queued and flushed in batches.

I mean, it seems expected? Build a chunked system and performance goes BRRRR. Crazy that what I needed to do in order to get a performant and scalable tilemap system was to ...build a performant and scalable tilemap system 🤡.

### Classes

#### Dingo

The root node / Dingo class. It's the entry point that manages all of the subclasses. Quite boring.

#### Dingo_Adapter

The adapter allows Dingo to remain project-agnostic. Projects provide their own tile database (e.g. `Jailbird_Catalogue`) in the format accepted by the adapter, and it translates between Dingo's expectations and the project's data structures, although to be fair it's made to fit the catalogue's current model, so future projects will use the same format (which isn't bad, but y'know, there's bias obviously).

#### Dingo_Autotiler

Waaay at the beginning of my journey with autotiling in PRISONIA I started with this rather famous autotiling template:

{% gallery %}
https://raw.githubusercontent.com/alextecplayz/alextecplayz.github.io-media/refs/heads/main/assets/post-media/2026/PRISONIA/lessons3_template_corners_and_sides.png
{% endgallery %}

The problem with this is that it requires 47 tiles in order to have a 'proper' autotiled texture to account for all of the possible combinations of tiles. This took too much space in my master sprite - a shared sprite where I have objects, walls, floors, terrain, so you can guess why I'd want to cut down on the required tiles. So, I started working on Jailbird_Autotiler to use with Jailbird_TileMap, and gradually started to cut down on the tiles.

The autotiler examines 8-neighbor patterns and selects the appropriate tile variants (isolated, full, edge, t-junction, etc.), its sole purpose is to produce the tile ID and variant metadata, which is then handled by the rendering pipeline.

It supports 26 tile variants:
- Isolated (standalone tile), Full (surrounded everywhere, available only for terrain, the roof, the construction base)
- the cardinal edges (South, East, West, North)
- the corners (North-West, North-East, South-West, South-East)
- lines (horizontal, vertical, and their endpoints) and corner lines
- t-junctions (top, left, right, bottom)
- plus-shaped intersection (used by walls)

This, combined with my catalogue including information regarding the texture's rotation and flip, means I only need 12 tiles to create a fully autotilable wall or floor. Here's the template I ended up with half a year ago, I've been using it ever since, but it has had its own iterations before I finally settled on this:

<div class="flex flexrow-to-col">
{% gallery %}
https://raw.githubusercontent.com/alextecplayz/alextecplayz.github.io-media/refs/heads/main/assets/post-media/2026/PRISONIA/lessons3_blendable_tiles_template.png
{% endgallery %}
{% gallery %}
https://raw.githubusercontent.com/alextecplayz/alextecplayz.github.io-media/refs/heads/main/assets/post-media/2026/PRISONIA/lessons3_blendable_tiles_explainer.webp
{% endgallery%}
</div>

The wonder of my Catalogue system means this isn't hardcoded, so if I do need non-mirrored, individual tiles for the right or left side, I can just do that.

For terrain I use a different texture template:

{% gallery %}
https://raw.githubusercontent.com/alextecplayz/alextecplayz.github.io-media/refs/heads/main/assets/post-media/2026/PRISONIA/lessons3_terrain_tiles_template.png
{% endgallery%}

which would equate to, in order (from top to bottom):
- FULL
- corner (all 4 NW, NE, SW, SE corners, they just get rotated)
- side (all 4 LEFT, RIGHT, TOP, BOTTOM sides)
- line (horizontal and vertical middle of lines)
- line end (both the start and end of horizontal and vertical lines, they just get rotated)
- ISOLATED
- T-LINE (all t-line sides left, right, top, bottom)
- PLUS, line corner (all 4 NW, NE, SW, SE corners)

The red portion is the mask. I first create the FULL tile, then duplicate it for all tiles, and then copy the mask over, and replace its color with transparent in Aseprite by using `Shift + R` / `Edit > Replace color`.

#### Dingo_Data

Where things get interesting, finally!

The core data structure, Dingo_Data doesn't use flat 2D arrays (which for 2911x2911 tilemap width and height x 12 layers x 11 floors would be around 1.1 billion tiles lol), Dingo_Data instead uses sparse chunk allocation, and only chunks with non-default tiles are stored.

Under this, there are the other Dingo_Data_ classes:

##### Dingo_Data_Layer

One per floor/layer combination. It contains a dictionary of chunks keyed by chunk position, and stores `default_tile_id` for the layer (e.g. background layer)

##### Dingo_Data_Chunk

One per 8x8 tile region. Uses what I call intervals, but what is seemingly known as [Run-Length Encoding](https://en.wikipedia.org/wiki/Run-length_encoding). A `records` Array stores `[start_index, end_index, tile_id]` triplets.

This in practice means that an empty chunk (or a chunk with the default tile) doesn't store anything, but a chunk with a single tile override stores that record. This also means that the tilemap can essentially be as big as I'd ever want it to be, because if it's filled with just the default tile, it doesn't store anything in memory.

#### Dingo_Queue

It prevents unnecessary work by tracking which chunks need to be rebuilt, and why. There are four reasons so far why a chunk would need rebuilding - Tile changed, Autotile changed, Visibility changed, Navigation changed.

#### Dingo_Placement

Is more or less similar to what it was before, but way less bloated. It was one of my gripes with the Jailbird_Tilemap system, because I kept juggling a few months ago between having the placement system only process data to also render, and then back to data only. It was quite awful.

Placing tiles is quite easy:
1. Validate the coordinates
2. Resolve the autotile variant if the layer is autotiled
3. Write to `Dingo_Data`
4. Mark the affected chunk(s) dirty

Removing tiles is similarly easy:
1. Again, validate the coordinates
2. Write the default tile ID of the chunk to the removed tile position
3. Mark the affected chunk and nearby autotile neighbours dirty

#### Dingo_Tilemap

The renderer uses what I think is a good node hierarchy in the scene:
```
Dingo_Tilemap (Control)
└── Floors (Control)
    ├── Floor_0 (Dingo_Tilemap_Floor)
    │   └── Quadrants (Control)
    │       ├── Quadrant_0_0 (Dingo_Tilemap_Quadrant)
    │       └── Quadrant_1_0 (Dingo_Tilemap_Quadrant)
    └── Floor_1 (Dingo_Tilemap_Floor)
```

This is easier to debug in the remote scene tree if needed, and it's sort of similar to what I had before with the Jailbird tilemap system.

It has an adjustable render_budget_per_frame variable (4 by default) which controls how many chunks can be rebuilt each frame, which prevents those nasty spikes when you have to update large areas at the same time. This has the cool but unintended visual side effect that is similar to Prison Architect, which maybe does the same thing or similar, where it only adds smaller areas at a time when you draw a larger area of something (e.g. room, terrain, a completed building finishing construction)

{% video %}
https://raw.githubusercontent.com/alextecplayz/alextecplayz.github.io-media/refs/heads/main/assets/post-media/2026/PRISONIA/lessons3_dingo_massive2.mp4
{% endvideo %}

Funnily enough, this means my new tilemap system is seemingly even better than the previous version in terms of draw calls, primitives, drawn objects. You can see the comparison in the TL;DR section.

The background layer is the lowest layer on the floor, it's the 'base' of everything, and it basically uses one PanelContainer for its quadrant with a StyleBoxTexture repeating the default texture for the entire quadrant.

There is a function in place which, if a background tile is removed, it rebuilds the background quadrant to add more PanelContainers to fill around the hole, but I haven't actually put that to use, *I probably should*.

The next system in place for chunks is that if a chunk is entirely filled with one tile, that becomes the default tile for the chunk instead, which also saves on bloating the data system by adding a new interval value, so it just simply replaces the existing tile type ID with the new tile's ID.

This is the most basic trick, you just render endless repeating tiles, and no one's the wiser.

Now, to render the tiles themselves on their layer? Override `_draw()` in the Dingo_Tilemap_Chunk that extends `Control` (which inherits from `CanvasItem._draw()`), and use a combination of the built-in CanvasItem functions `draw_texture_rect_region()` and `draw_set_transform()` which are surprisingly performant given that they're UI nodes.

##### Dingo_Tilemap_Floor

Each floor node contains all quadrants for that floor level. It manages z-index layering and visibility culling. The layers use relative z-indexes based on the layer type:
- Background uses z_index 0
- Floor uses z_index 10
- Wall uses z_index 20
- Room uses z_index 30
- Objects uses z_index 40
- Ceiling uses z_index 50
- Ventilation uses z_index 60
- Utility (pipes) z_index 70
- Utility (electrical) z_index 80
- Blueprint (the plan layer) z_index 90
- Planning and deployment uses z_index 100

Which, for the uninitiated, basically Y-sorts the stuff. So for example, if I have a floor tile such as carpet, and then I place a wall, the wall is drawn above and therefore hides that tile since the z_index of the wall layer is 20, while the floor is 10.

I use these +10 z_indexes because it gives me leeway for possible future needs (e.g. elevator, I have to draw the elevator pit, the hole, the elevator itself, and the machine at the top)

##### Dingo_Tilemap_Quadrant

It renders all layers for a 128×128 tile region. Each quadrant contains chunk renderer nodes for every layer. It uses a custom shader material to draw tiles efficiently.

##### Dingo_Navigation

 It maintains parallel caches for walkability and ventilation, plus AStarGrid2D instances for pathfinding. (Because, yes ventilation pathfinding is maintained separately from navigation everywhere else)

The walkability calculation uses a layered collision approach:
1. For the wall layer - any wall tile blocks movement on that tile
2. For the objects layer - any object blocks movement on that tile
3. Ventilation layer - where ventilation tiles exist, you can walk on them.
4. Floor layer - only tiles with navigable `tile_type` value as determined in the catalogue allow movement. Such tile types are floor, terrain, ventilation, roof and construction base.
5. Background layer - holes in the layer (deleted tiles) block movement, everything else is treated as solid.

Navigation is batched using a timer. When you place or delete tiles, entries are added to a pending_navigation dictionary, a 0.08 Timer is restarted on each place/delete action, when the timer ends Dingo flushes pending navigation, the tiles in the queue are grouped by floor, get marked as dirty and then flushed (rebuilt and re-cached A* grids).

Pathfinding adjusts A* edge costs based on NPC density, so if a NPC is on a tile, that tile has a weight increase by 5, which encourages other pathfinding NPCs to use other tiles in their path to the destination, which should also mitigate NPC crowding where possible, hopefully.

### TL;DR

Dingo is a scalable and performant system, and it turns out that this is what you get when you build a ...scalable and performant system, instead of bothering with weird solutions that might at one point have been temporary tests and drafts.

And all of this with `Control`s and `TextureRect`s, no `MultiMesh`es. Cool as hell! So the progression between the tilemap systems tested P1 to P3 is:

| System                                                                         | Draw calls | Primitives | Raster objects | RAM |
| ------------------------------------------------------------------------------ | ---------- | ---------- | -------------- | --- |
| GridMap                                                                        | ?          | >100K      | ?              | >200-400 MiB |
| ArrayMesh attempts 1,2                                                         | ?          | 4008       | ?              | 115 MiB |
| ArrayMesh attempt 3 (with one 128x128 floor)                                   | ?          | ~2000      | ?              | >88 MiB |
| Jailbird_TileMap (chunkHolder, 16 32x32 chunk forming a map size 128x128) using TileMapLayer3D addon, P2 beginning | 112        | 590        | 295            | 196.2 MiB |
| Jailbird_TileMap (-//-, P2 experiments, 16 32x32 chunks forming a map size 128x128) | 112 | 590 | 295 | 530MiB |
| Jailbird_TileMap (chunkHolder, 1 128x128 chunk forming a map size 128x128)     | 7          | 14         | 7              | ~196.2 MiB (?) |
| Dingo (1 floor, many quadrants with many chunks forming a map size 2911x2911)  | 1          | 4          | 2              | 195 MiB |

Freaking unbelievable, and I wasn't even trying to reduce these, but it's a nice side effect of the system. And as usual, the idea to use UI nodes popped up in my head at 3AM right before going to sleep, like all good ideas.

## Hmm okay that's the tilemap, but the NPCs also fuck up performance

So did I fix the NPCs?

**!! WRONG !!!!!!!!!!!!!!!!!!!**

I broke the NPCs and I rebuilt them back up with SPITE, the unified npc system composed of bits and pieces from the multiple NPC scripts that were scattered into even more files just days before I put it all back together.

Before SPITE, I had created a new Jailbird_NPCLogicSystem which was supposed to lighten the load by having a distance-based LOD system based on the player's distance and zoom level to the NPCs, which would be divided into LOD_FULL (everything shown), LOD_SIMPLE which would remove some animations and blinking, and LOD_ANIMATION_OFF which as you can guess from the name, disables all animation processing. It was better, but it was a band-aid fix that didn't fix the underlying issue, which is that each NPC performed its own, individual processes that dragged down performance.

### What is SPITE?

SPITE is a centralized, data-oriented NPC simulation system, it replaces my old NPC system with a compact, array-backed simulation and a fixed-slot MultiMesh renderer (I can't get away from MM for NPC's, and I think that's fine(?)), it's currently capped at that 512 NPC, but it's just a variable I can adjust to increase the limit, I haven't yet pushed it to thousands or tens of thousands of NPCs, but I wouldn't be surprised if it works.

Here's me spawning those 512 NPCs:

{% video %}
https://raw.githubusercontent.com/alextecplayz/alextecplayz.github.io-media/refs/heads/main/assets/post-media/2026/PRISONIA/lessons3_lots_of_npcs.mp4
{% endvideo %}

I named it SPITE because it irks me that I couldn't really do much about animation, I have so many body parts to keep track of per NPC, it can add up quickly.

{% aside %}
I fixed the navigation shortly after this, all NPCs navigate properly now. NPCs have collisions and collide with walls.
{% endaside %}

SPITE is... not quite complete. I recently fucked up a little the navigation avoidance so NPCs end up pathfinding through walls, and there are no animations for leg and arm movements, or head bobbing and blinking. That said, everything else so far is better, I can place 512 NPCs with zero performance hit.

SPITE is also unfortunately, currently specific to PRISONIA but I'm working on making it more generic and project-agnostic so I can reuse it if needed.

Its core philosophy is similar to Dingo's:
1. Data-oriented storage

The position, facing direction, state, routine, path, visual data (limb `Rect2`s) are stored in Packed Array structures, which are read by the renderer.

2. Event-driven logic

A scheduler called a 'timing wheel' (apparently, it says so on the interwebs) wakes NPCs only when their action ends, their 'brain' has some update, or an external event affects them. This one in particular was inspired slightly by the concept of MassAI in Unreal Engine 5, and GTA NPCs, as in a central manager owns the NPCs / agents and each agent is a data record. Sure, it's nowhere close to such advanced stuff, and SPITE isn't intended to be that, because SPITE is meant to be only for 2D NPCs.

SPITE has a few classes of its own:
- NPCStore - arrays that hold the live NPC states
- NPCDatabase - immutable routine and npc type definitions
- SpriteDatabase - cached visuals (limbs, body, head, cosmetics)
- SpriteSystem - the MultiMesh-based renderer that uses NPCStore
- NPCSpec - basically the NPC base, its npc type, routine ID, current floor, position, movement speed, seed, flags, cosmetic IDs, requested race ID (e.g. random, or human, skeleton, protogen, zombie, etc.)

When spawning an NPC, SPITE takes the created NPCSpec, allocates a free NPC slot if within its range, resolves a deterministic seed (which would in the future allow saving/loading maps without random NPC changes), resolves its textures, builds visuals, stores it all in NPCStore and schedules the first brain update for the NPC.

De-spawning an NPC obviously does the reverse: remove the visual slots, mark the slot as free and return the ID to the pool of available IDs. Which finally gets rid of the dummy NPC, I couldn't do that before for some reason.

The SpriteSystem uses a system of rows, so each NPC is part of a row, which ensures there's some Y-sorting going on, instead of having conflicts of what limbs or NPCs are above or below other NPCs.

There's a navigation path queue, which is divided into priority queues (active, near, far), and get processed under a time budget each simulation tick.

Unsurprisingly, SPITE is more complex than Dingo, at least to me, now that I have months of experience working mainly on tilemap systems. A tilemap system isn't *hard* per-se, but it takes a little while to try all kinds of ways you could render so many tiles and to store data until you reach a point where you can finally build a scalable system.

NPCs with moving limbs without causing massive issues on the CPU? Might take a little while longer...

One of the bigger issues I have to tackle with SPITE is how to also keep its data, similarly to Dingo, with some kind of default behaviour. If I set the max npc variable higher, RAM usage is also noticeably higher.

## In other news...

I'm reworking the manager mode UI, and to start off I have this cool new bar drag system so you can move it in anywhere of the four corners of the screen.

{% video %}
https://raw.githubusercontent.com/alextecplayz/alextecplayz.github.io-media/refs/heads/main/assets/post-media/2026/PRISONIA/lessons3_drag_managerbar.mp4
{% endvideo %}

The tabs have collapsible sections and will have item details on the right / bottom side depending on the bar's orientation.

Elevators! I mentioned them somewhere above, here's how they currently look, and their customizability! I plan to let players modify the elevators' floors and back walls (unless it's an industrial elevator, in which case, tough luck 😁)

{% video %}
https://raw.githubusercontent.com/alextecplayz/alextecplayz.github.io-media/refs/heads/main/assets/post-media/2026/PRISONIA/lessons3_elevator_customizable.mp4
{% endvideo %}

And well, elevators is part of the bigger SmartObjects project, which will let both the player and NPCs interact with the objects. Stairs, doors, beds, desks, vent covers and so on, all of them are SmartObjects.

Fake shadows by using `LightOccluder2D` occluders, but I have to hide them after a certain zoom out level because LightOccluder2D does not have a distance you can set, they extend infinitely on the screen.

{% video %}
https://raw.githubusercontent.com/alextecplayz/alextecplayz.github.io-media/refs/heads/main/assets/post-media/2026/PRISONIA/lessons3_shadows.mp4
{% endvideo %}

SmartObject doors, gates, they have collisions and update the navigation, NPCs will soon be able to interact with them and other SOs.

{% video %}
https://raw.githubusercontent.com/alextecplayz/alextecplayz.github.io-media/refs/heads/main/assets/post-media/2026/PRISONIA/lessons3_so_doors.mp4
{% endvideo %}

WIP character customization

{% video %}
https://raw.githubusercontent.com/alextecplayz/alextecplayz.github.io-media/refs/heads/main/assets/post-media/2026/PRISONIA/lessons3_charmgr.mp4
{% endvideo %}

I have reworked the way I handle categories in my console + logger, so that projects and mods can define their own, to make it easier to filter only stuff logged for those categories.

Besides this, a WIP NPC info panel. Huzzah! Pronouns!

{% gallery %}
https://raw.githubusercontent.com/alextecplayz/alextecplayz.github.io-media/refs/heads/main/assets/post-media/2026/PRISONIA/lessons3_npcdetailspanel.webp
{% endgallery %}

Of course, as PRISONIA nears Early Access release in 2027, I will document all of this on Vanta Interactive's docs pages so you can have the documentation ready when the game (eventually) releases.

---

It might not be a lot for Part 3, but it took surprisingly quite a bit to work on Dingo and SPITE, plus I was busy for most of August doing reports with someone again, and before that I took a few days off. Ugh, fuck documents, and especially fuck document suites like LibreOffice, Microsoft Office, and so on. They're all equally horrible, shit, why are we still doing spreadsheets and documents with these ugly, slow, awful (and some proprietary) file formats, it's 2026, please just move to Markdown and JSON with a visual editor for the data, stop using XML and some proprietary schemas in what is essentially a significantly worse and sluggish renderer, even browsers are faster than these office suite apps.

Anyway, it doesn't really matter how much I show here (if I show anything, in the first place), the good thing is PRISONIA has a solid base with its NPC and tilemap system, and now I can focus more of my time on the rest of the mechanics and features I intend to ship with its first Early Access version.

I'm not good at estimating time frames (as history has shown time and time again, but I do hope to have *something* soon enough for playtests to gouge what could be changed or improved).
