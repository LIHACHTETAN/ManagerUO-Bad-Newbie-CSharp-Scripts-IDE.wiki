[Українська](Settings-and-Profiles) · [Русский](RU-Settings-and-Profiles) · [English](EN-Settings-and-Profiles) · [Deutsch](DE-Settings-and-Profiles) · [Français](FR-Settings-and-Profiles) · [Italiano](IT-Settings-and-Profiles) · [Español](ES-Settings-and-Profiles) · [繁體中文](ZH-TW-Settings-and-Profiles) · [日本語](JA-Settings-and-Profiles) · [한국어](KO-Settings-and-Profiles)

# Settings and profiles


## Saving area

Some parameters are global for installation, and some are stored in the character profile.

### Character Profile

- selected AutoLoad-file;
- local signatures of objects;
- most game interface settings;
- layout and parameters of a specific character.

### Global Settings

- limit FPS and associated general installation parameters;
- settings that should be saved when switching profiles.

## Apply

On the settings pages, **Apply** should:

1. read the current state of fields and checkboxes;
2. apply settings to the active client;
3. write them down in the correct profile area;
4. do not reset the checkboxes when opening the page again.

## Important fixes

- Experimental flags are saved after Apply;
- FPS does not spontaneously return to 60 after restart;
- disabling click automove stops an already scheduled continuation;
- disabling standard UO hotkeys does not delete custom assignments;
- Auto Open Doors uses a specific door serial and limits repeat requests.

## Backup

Before updating, copy the settings directory and your own scripts. Do not post your profile without clearing it: it may contain character name, server address, paths and custom macros.

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [API](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes)

<!-- MANAGER-PORTABLE -->
<a name="manager-data"></a>
## Manager: deletion and local data

Select a profile card and choose Delete profile, or select a group and choose Delete. Confirmation names the selected item. Deleting a group also removes its profiles; script files remain on disk.

Stop active profile sessions first. Manager rejects deletion of a profile or group while its sessions are running. Canceling confirmation preserves the data.

The default Game Manager folder beside Manager contains profiles, settings, layouts, WebView2 data and new credentials. Credentials stores Windows DPAPI encrypted passwords; another Windows user or computer requires entering passwords again. Previous Windows Credential Manager entries remain readable until replaced.

[Command modes and offline IDE](EN-Command-Modes-and-Offline-IDE)

## FPS and clean frames

The game window opened through Manager uses the selected FPS limit without an additional pause after each frame. Set FPS in client options and press Apply. Reducing FPS while inactive is a separate option. The selected number is a ceiling; actual performance depends on the scene, computer and graphics driver.

The world colour, depth and stencil buffers are cleared before each frame. This prevents previous shadows and image trails remaining in uncovered areas after camera movement. Closing the game window preserves the session and running scripts.

## Saved script sets

Saved files remain visible in the main Manager list before connecting and after restarting Manager. The saved-set label means the file is stored but not loaded in the current session; it is not an execution state. Loaded files show their actual session state without duplicate rows.

Once connected, Load adds the saved set to the current session without automatically running its procedures. File order and autostart flags are preserved. Autostart applies on a new login, not merely when Manager opens or restarts.

Unloading a file from the session does not delete it from the saved set. To remove it from future loads, remove it in the set editor and save the change.
