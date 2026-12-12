[Українська](Bad-Newbie-Features) · [Русский](RU-Bad-Newbie-Features) · [English](EN-Bad-Newbie-Features) · [Deutsch](DE-Bad-Newbie-Features) · [Français](FR-Bad-Newbie-Features) · [Italiano](IT-Bad-Newbie-Features) · [Español](ES-Bad-Newbie-Features) · [繁體中文](ZH-TW-Bad-Newbie-Features) · [日本語](JA-Bad-Newbie-Features) · [한국어](KO-Bad-Newbie-Features)

# BadNewbie: Features Overview




The **Options → BadNewbie** section combines advanced settings for the interface, world display, movement and automation. Changes are applied via **Apply** and saved to the profile.

## Shortcuts from ability books

Drag a usable icon with the left mouse button from the spellbook, combat ability book, or racial ability book. The detached shortcut stays under the cursor. Release the mouse button to place it.

To move the book itself, drag its frame or hold `Alt` while dragging. If your profile requires `Alt` to move windows, hold it when dragging the frame too.

## Movement and Visibility

- ignoring stamina check;
- visibility range in tiles;
- territorial line with variable radius, thickness and color;
- automatic obstacle avoidance;
- a supply of additional cells for calculating the traversal `1–5`.

<!-- CLIENT-AUTO-CLOSE-DOORS -->
## Automatic door closing

In **Options → BadNewbie → Movement and visibility**, enable **Close doors behind me** and set **Close-door delay (ms)** from 0 to 5,000 ms. The client tracks doors it opens during movement and sends a close request after the character leaves the doorway. It waits until the server has shown the door open and accounts for an open door leaf that moves to another tile. Closing may be skipped if the character moves out of range. The default delay is 0 ms.

For scripted movement, see [UO.AutoCloseDoors](EN-UO-Topic-gameplay-settings#uo-autoclosedoors) and [UO.AutoCloseDoorDelayMs](EN-UO-Topic-gameplay-settings#uo-autoclosedoordelayms).

**Implementation** `Project_Full/src/ClassicUO.Client/Game/UI/Gumps/OptionsGump.cs:3595` · `Project_Full/src/ClassicUO.Client/Game/GameObjects/PlayerMobile.cs:453` · `Project_Full/src/ClassicUO.Client/Game/GameObjects/PlayerMobile.cs:604`

## Cast indicators

- separate settings for your character;
- separate settings for other players;
- separate settings for NPC and monsters;
- position left, right, top or bottom;
- `0–200` pixel length and adjustable thickness;
- separate color, font and signature size;
- timings for Magery circles and additional schools.

## Typography

You can independently configure the font, size and color for the interface text groups, journal, chat, world, names, damage, tooltips and castes. Custom `.ttf`/`.otf` are loaded from `Fonts`.

## World Hover

The hover card can show the server name, local signature, serial, graphic/body, hue, quantity, coordinates, container, layer and available object properties. Adjustable delay, layout, background, transparency and text.

## Info Bar

25 character game parameters are supported. Cells are measured by content, separated by delimiters, and wrapped as the width decreases. For weapons, the available damage range is shown; if no data is available, `N/A` is used rather than a fictitious value.

## Automation of items

- AutoLoot;
- AutoBuy;
- AutoSell;
- rules for graphic, hue, quantity, price and name;
- selecting an object through the game target.

## Experimental settings

Saving flags is done via **Apply**. This group also includes management of standard hotkeys, Auto Open Doors, click automove and other additional client functions.

More details:

- [Fonts and colors](EN-Typography-and-Fonts)
- [Hover Cards and Info Bar](EN-Hover-Cards-and-Info-Bar)
- [Cast indicators and movement](EN-Cast-Indicators-and-Movement)
- [Settings and profiles](EN-Settings-and-Profiles)

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [API](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes)

## Bandage and potion indicators

Open Options → BadNewbie → Bandage and potion indicators to enable the bars and choose colors and display times. Their shared position is configured above in Cast indicators → My indicator position: Left, Right, Above or Below. Length 0 hides all bars. Active bars and captions occupy separate positions.

The bandage timer begins after selecting a patient and estimates healing time. The potion bar displays item use for the configured duration. Both bars work independently while no spell is being cast. Manager exposes the same controls in BadNewbie settings and saves them for the selected profile.

<!-- CLIENT-ACTION-INDICATOR-LIMITS -->
Each slider accepts 100–20,000 ms. The defaults for a new profile are 6,000 ms for bandages and 1,000 ms for potions. These settings control the display duration and leave server healing times and cooldowns unchanged.

**Implementation** `Project_Full/src/ClassicUO.Client/Game/Constants.cs:89` · `Project_Full/src/ClassicUO.Client/Configuration/Profile.cs:452` · `Project_Full/src/ClassicUO.Client/Game/UI/Gumps/OptionsGump.cs:3759`

## Player-built houses on the map

Enable Loaded house footprints in the client map context menu, or Loaded houses in Manager. The maps show outlines of regular and custom houses received from the game server, including internal holes and shape updates. The client map and Manager share this house information.

The map cannot know distant houses the server has not sent to the client. Connecting to an EnhancedMap server exchanges supported participant data; it does not automatically download every house in the game world.
