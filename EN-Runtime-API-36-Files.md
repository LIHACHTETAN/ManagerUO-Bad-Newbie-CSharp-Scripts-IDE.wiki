[Українська](Runtime-API-36-Files) · [Русский](RU-Runtime-API-36-Files) · [English](EN-Runtime-API-36-Files) · [Deutsch](DE-Runtime-API-36-Files) · [Français](FR-Runtime-API-36-Files) · [Italiano](IT-Runtime-API-36-Files) · [Español](ES-Runtime-API-36-Files) · [繁體中文](ZH-TW-Runtime-API-36-Files) · [日本語](JA-Runtime-API-36-Files) · [한국어](KO-Runtime-API-36-Files)

# Runtime API — Files

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Each team opens a card with C#-signatures, parameters and several independent examples.

<a id="api-uo-changeprofile"></a>
### [UO.ChangeProfile](EN-UO-Topic-profiles-configuration#uo-changeprofile)

[Profiles & Configuration](EN-UO-Topic-profiles-configuration)

Switches the **disconnected** C#/ClassicUO profile selection to another existing character profile on the current server. Character metadata saved with the profile is used to configure the next login/reconnect. The current profile is saved and unloaded before the new selection is accepted.

<a id="api-uo-extchangeprofile"></a>
### [UO.ExtChangeProfile](EN-UO-Topic-profiles-configuration#uo-extchangeprofile)

[Profiles & Configuration](EN-UO-Topic-profiles-configuration)

Extended profile selection for a disconnected client. The command validates that the target profile exists beneath the selected server-name folder, saves/unloads the current profile, stores the selected shard in ClassicUO settings and supplies the target character to the real login character-selection flow.

<a id="api-uo-getprofile"></a>
### [UO.GetProfile](EN-UO-Topic-profiles-configuration#uo-getprofile)

[Profiles & Configuration](EN-UO-Topic-profiles-configuration)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-loadhotkeys"></a>
### [UO.LoadHotkeys](EN-UO-Topic-profiles-configuration#uo-loadhotkeys)

[Profiles & Configuration](EN-UO-Topic-profiles-configuration)

Reloads the macro/hotkey definitions for the **current profile** from `macros.xml`. Because profile storage is server-scoped, the file is read from the active server-name profile folder for the current character.

<a id="api-uo-profilename"></a>
### [UO.ProfileName](EN-UO-Topic-profiles-configuration#uo-profilename)

[Profiles & Configuration](EN-UO-Topic-profiles-configuration)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-profileshardname"></a>
### [UO.ProfileShardName](EN-UO-Topic-profiles-configuration#uo-profileshardname)

[Profiles & Configuration](EN-UO-Topic-profiles-configuration)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-reqprofile"></a>
### [UO.ReqProfile](EN-UO-Topic-profiles-configuration#uo-reqprofile)

[Profiles & Configuration](EN-UO-Topic-profiles-configuration)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-resetprofile"></a>
### [UO.ResetProfile](EN-UO-Topic-profiles-configuration#uo-resetprofile)

[Profiles & Configuration](EN-UO-Topic-profiles-configuration)

Resets the **currently loaded ClassicUO/C# character profile** to `default.json` (or built-in defaults when no default file exists). The profile identity is preserved: account/user name, connected server name and character name are copied back into the reset profile. The result is saved to the current server-specific `profile.json`.

<a id="api-uo-saveconfig"></a>
### [UO.SaveConfig](EN-UO-Topic-profiles-configuration#uo-saveconfig)

[Profiles & Configuration](EN-UO-Topic-profiles-configuration)

Saves the current configuration.

<a id="api-uo-savehotkeys"></a>
### [UO.SaveHotkeys](EN-UO-Topic-profiles-configuration#uo-savehotkeys)

[Profiles & Configuration](EN-UO-Topic-profiles-configuration)

Writes the current macro list to the active profile's `macros.xml`. The file is stored under the current server-name/character profile directory.
