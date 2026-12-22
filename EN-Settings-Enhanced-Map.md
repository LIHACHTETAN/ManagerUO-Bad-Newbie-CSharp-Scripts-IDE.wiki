[Українська](Settings-Enhanced-Map) · [Русский](RU-Settings-Enhanced-Map) · [English](EN-Settings-Enhanced-Map) · [Deutsch](DE-Settings-Enhanced-Map) · [Français](FR-Settings-Enhanced-Map) · [Italiano](IT-Settings-Enhanced-Map) · [Español](ES-Settings-Enhanced-Map) · [繁體中文](ZH-TW-Settings-Enhanced-Map) · [日本語](JA-Settings-Enhanced-Map) · [한국어](KO-Settings-Enhanced-Map)

# EnhancedMap: server, participants and shared map

The built-in maps in Manager and Full Client connect to a compatible EnhancedMap server. Both programs share server profiles, map data, and the connection to the map server.

When Manager is the active window, EnhancedMap sends the coordinates of the character in the selected profile. When a Full Client game window is active, it sends the coordinates of that window’s character. Switching the source keeps the existing map server connection open. In Manager, you can select a connected character even when its game window is closed.

## Connect

1. In Manager, open the connection section on the map. In Full Client, right-click the map and select **EnhancedMap server**. The Full Client connection settings, profile list, and submenus use the dark, translucent context-menu style. Add a server profile.
2. Enter a profile name, address, port and map-server user name, then save. A typical port is 8887; use the port configured by your server.
3. Enter the password and connect. The map-server administrator provides these credentials.
4. Enable saved passwords, automatic connection and reconnect as needed, and set the reconnect interval.

You can open the EnhancedMap settings while playing. Manager checks the current details of the selected server profile when reading its saved password.

## Participants, camera and messages

- The list shows users in the same server room. Received health, stamina and mana appear separately.
- Show on map centers the view; tracking follows a participant with the map camera. Use the map movement action to move your character.
- Right-click the map and choose **Go to location**. The dark translucent dialog accepts `X,Y`, `X,Y,Z`, or sextant coordinates. **Show coordinates** centers the map. **Walk to coordinates** and **Run to coordinates** move the character.
- Chat sends text to server participants. Shared labels contain coordinates, facet and description; you can remove your own labels.
- An alert sends coordinates. Panic sets the help flag in your character updates until disabled, logout or a connection change.
- A user can remain connected to the map server after leaving the game. A reset position of 0,0 has no marker.

## Storage and compatibility

Server settings are stored in `Game Manager/Enhanced Map/connections.json`. Connection passwords are protected for the current Windows user and stored in the same portable folder. Enter them again after moving to another computer. Server profiles are shared; the selected server belongs to the individual character profile.

EnhancedMap binary protocols 2 and 3 are supported. An incompatible server produces an explanation and remedy. Protocol text uses Latin-1, so unsupported characters must be replaced. Import Definitions, Icon and Maps through the map data section; invalid images receive their own diagnostics.

## Server commands

Commands follow the server role: 1 is room administrator, 2 is server administrator. Enter passwords for adduser, addroom, setpassword and setroompassword in the separate masked field; they are omitted from the text parameters below. The server returns the permission decision.

| Command | Text parameters | Minimum role |
| --- | --- | --- |
| `adduser` | user room level | 1 |
| `removeuser` | user | 1 |
| `addroom` | room | 2 |
| `removeroom` | room | 2 |
| `setpassword` | user | 1 |
| `setroom` | user room | 2 |
| `allusersonline` | — | 2 |
| `userinfo` | user | 2 |
| `kick` | user | 1 |
| `ban` | user | 1 |
| `enableuser` | user | 1 |
| `allusersinroom` | room (optional) | 1 |
| `allusers` | — | 2 |
| `statistics` | — | 2 |
| `setprivileges` | user level | 2 |
| `setloginsys` | 0 or 1 | 2 |
| `setroompassword` | room | 2 |
| `getroompassword` | room | 2 |
| `allrooms` | — | 2 |
| `getport` | — | 2 |
| `setkicktime` | seconds | 2 |
| `setmaxusersconnection` | count | 2 |
| `sendmsg` | message | 2 |

sendmsg depends on the server version. Room rules, accounts and supported commands are also determined by the server.

## Coordinates in C#

A complete short `.csx` example for a connected character. It runs without declaring Main.

```csharp
var characterX = UO.GetX("self");
var characterY = UO.GetY("self");
UO.Print($"X={characterX}; Y={characterY}");
```

[UO.GetX](EN-UO-Commands-14#entry-api-uo-getx) · [UO.GetY](EN-UO-Commands-14#entry-api-uo-gety) · [C# Scripts IDE](EN-CSharp-IDE)

## Manager map controls

Buttons, options, connections, markers, coordinates and distances are grouped above the map. The map canvas starts below its controls. Narrow windows wrap controls onto additional rows; short windows provide header scrolling. Menus and panels stay within the visible map bounds. This applies to the Manager tab and detached window.


<!-- ENHANCEDMAP-CONTEXT-ENTRY -->
## Opening EnhancedMap in the graphical client

In Full_Client, right-click inside the map and select **EnhancedMap server** in the middle part of its context menu. This opens the existing connections, participants, chat, labels and commands window; choosing it again raises the existing window. The separate button over the map has been removed. Manager’s top map controls continue to work as before.

<!-- OPTIONS-PAGE-HELP -->
In Options, Default resets the selected page, Apply commits changes while keeping that page open, and Cancel discards changes that have not been applied. Long content scrolls inside its page and controls fit its bounds. After resizing the game window while Options is already open, close and reopen Options if the layout needs refreshing.
<!-- /OPTIONS-PAGE-HELP -->
<!-- /ENHANCEDMAP-CONTEXT-ENTRY -->

## Map area

Right-click the map and open **Map area**. Choose 32, 64, 128, 256, 512 or 1024 tiles per side, or **Entire map**. Scroll the wheel over the map to zoom. Character following stays active.
