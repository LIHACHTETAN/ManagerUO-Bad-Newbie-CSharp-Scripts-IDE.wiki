[Українська](Runtime-API-36-Files) · [Русский](RU-Runtime-API-36-Files) · [English](EN-Runtime-API-36-Files) · [Deutsch](DE-Runtime-API-36-Files) · [Français](FR-Runtime-API-36-Files) · [Italiano](IT-Runtime-API-36-Files) · [Español](ES-Runtime-API-36-Files) · [繁體中文](ZH-TW-Runtime-API-36-Files) · [日本語](JA-Runtime-API-36-Files) · [한국어](KO-Runtime-API-36-Files)

# Runtime API — Файлы

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Каждая команда открывает карточку с C#-сигнатурами, параметрами и несколькими самостоятельными примерами.

<a id="api-uo-changeprofile"></a>
### [UO.ChangeProfile](RU-UO-Topic-profiles-configuration#uo-changeprofile)

[Профили и конфигурация](RU-UO-Topic-profiles-configuration)

Переключает выбор **отключенного** профиля C#/ClassicUO на другой существующий профиль персонажа на текущем сервере. Метаданные персонажа, сохраненные в профиле, используются для настройки следующего входа в систему или повторного подключения. Текущий профиль сохраняется и выгружается до принятия нового выбора.

<a id="api-uo-extchangeprofile"></a>
### [UO.ExtChangeProfile](RU-UO-Topic-profiles-configuration#uo-extchangeprofile)

[Профили и конфигурация](RU-UO-Topic-profiles-configuration)

Extended profile selection for a disconnected client. The command validates that the target profile exists beneath the selected server-name folder, saves/unloads the current profile, stores the selected shard in ClassicUO settings and supplies the target character to the real login character-selection flow.

<a id="api-uo-getprofile"></a>
### [UO.GetProfile](RU-UO-Topic-profiles-configuration#uo-getprofile)

[Профили и конфигурация](RU-UO-Topic-profiles-configuration)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-loadhotkeys"></a>
### [UO.LoadHotkeys](RU-UO-Topic-profiles-configuration#uo-loadhotkeys)

[Профили и конфигурация](RU-UO-Topic-profiles-configuration)

Reloads the macro/hotkey definitions for the **current profile** from `macros.xml`. Because profile storage is server-scoped, the file is read from the active server-name profile folder for the current character.

<a id="api-uo-profilename"></a>
### [UO.ProfileName](RU-UO-Topic-profiles-configuration#uo-profilename)

[Профили и конфигурация](RU-UO-Topic-profiles-configuration)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-profileshardname"></a>
### [UO.ProfileShardName](RU-UO-Topic-profiles-configuration#uo-profileshardname)

[Профили и конфигурация](RU-UO-Topic-profiles-configuration)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-reqprofile"></a>
### [UO.ReqProfile](RU-UO-Topic-profiles-configuration#uo-reqprofile)

[Профили и конфигурация](RU-UO-Topic-profiles-configuration)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-resetprofile"></a>
### [UO.ResetProfile](RU-UO-Topic-profiles-configuration#uo-resetprofile)

[Профили и конфигурация](RU-UO-Topic-profiles-configuration)

Resets the **currently loaded ClassicUO/C# character profile** to `default.json` (or built-in defaults when no default file exists). The profile identity is preserved: account/user name, connected server name and character name are copied back into the reset profile. The result is saved to the current server-specific `profile.json`.

<a id="api-uo-saveconfig"></a>
### [UO.SaveConfig](RU-UO-Topic-profiles-configuration#uo-saveconfig)

[Профили и конфигурация](RU-UO-Topic-profiles-configuration)

Сохраняет текущую конфигурацию.

<a id="api-uo-savehotkeys"></a>
### [UO.SaveHotkeys](RU-UO-Topic-profiles-configuration#uo-savehotkeys)

[Профили и конфигурация](RU-UO-Topic-profiles-configuration)

Writes the current macro list to the active profile's `macros.xml`. The file is stored under the current server-name/character profile directory.
