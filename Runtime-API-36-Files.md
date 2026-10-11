[Українська](Runtime-API-36-Files) · [Русский](RU-Runtime-API-36-Files) · [English](EN-Runtime-API-36-Files) · [Deutsch](DE-Runtime-API-36-Files) · [Français](FR-Runtime-API-36-Files) · [Italiano](IT-Runtime-API-36-Files) · [Español](ES-Runtime-API-36-Files) · [繁體中文](ZH-TW-Runtime-API-36-Files) · [日本語](JA-Runtime-API-36-Files) · [한국어](KO-Runtime-API-36-Files)

# Runtime API — Файли

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

Кожна команда відкриває картку з C#-сигнатурами, параметрами та кількома самостійними прикладами.

<a id="api-uo-changeprofile"></a>
### [UO.ChangeProfile](UO-Topic-profiles-configuration#uo-changeprofile)

[Профілі та конфігурація](UO-Topic-profiles-configuration)

Перемикає **від’єднаний** профіль C#/ClassicUO на інший існуючий профіль персонажа на поточному сервері. Метадані символів, збережені разом із профілем, використовуються для налаштування наступного входу/повторного підключення. Поточний профіль зберігається та вивантажується перед прийняттям нового вибору.

<a id="api-uo-extchangeprofile"></a>
### [UO.ExtChangeProfile](UO-Topic-profiles-configuration#uo-extchangeprofile)

[Профілі та конфігурація](UO-Topic-profiles-configuration)

Extended profile selection for a disconnected client. The command validates that the target profile exists beneath the selected server-name folder, saves/unloads the current profile, stores the selected shard in ClassicUO settings and supplies the target character to the real login character-selection flow.

<a id="api-uo-getprofile"></a>
### [UO.GetProfile](UO-Topic-profiles-configuration#uo-getprofile)

[Профілі та конфігурація](UO-Topic-profiles-configuration)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-loadhotkeys"></a>
### [UO.LoadHotkeys](UO-Topic-profiles-configuration#uo-loadhotkeys)

[Профілі та конфігурація](UO-Topic-profiles-configuration)

Reloads the macro/hotkey definitions for the **current profile** from `macros.xml`. Because profile storage is server-scoped, the file is read from the active server-name profile folder for the current character.

<a id="api-uo-profilename"></a>
### [UO.ProfileName](UO-Topic-profiles-configuration#uo-profilename)

[Профілі та конфігурація](UO-Topic-profiles-configuration)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-profileshardname"></a>
### [UO.ProfileShardName](UO-Topic-profiles-configuration#uo-profileshardname)

[Профілі та конфігурація](UO-Topic-profiles-configuration)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-reqprofile"></a>
### [UO.ReqProfile](UO-Topic-profiles-configuration#uo-reqprofile)

[Профілі та конфігурація](UO-Topic-profiles-configuration)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-resetprofile"></a>
### [UO.ResetProfile](UO-Topic-profiles-configuration#uo-resetprofile)

[Профілі та конфігурація](UO-Topic-profiles-configuration)

Resets the **currently loaded ClassicUO/C# character profile** to `default.json` (or built-in defaults when no default file exists). The profile identity is preserved: account/user name, connected server name and character name are copied back into the reset profile. The result is saved to the current server-specific `profile.json`.

<a id="api-uo-saveconfig"></a>
### [UO.SaveConfig](UO-Topic-profiles-configuration#uo-saveconfig)

[Профілі та конфігурація](UO-Topic-profiles-configuration)

Зберігає поточну конфігурацію.

<a id="api-uo-savehotkeys"></a>
### [UO.SaveHotkeys](UO-Topic-profiles-configuration#uo-savehotkeys)

[Профілі та конфігурація](UO-Topic-profiles-configuration)

Writes the current macro list to the active profile's `macros.xml`. The file is stored under the current server-name/character profile directory.
