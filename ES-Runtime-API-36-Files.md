[Українська](Runtime-API-36-Files) · [Русский](RU-Runtime-API-36-Files) · [English](EN-Runtime-API-36-Files) · [Deutsch](DE-Runtime-API-36-Files) · [Français](FR-Runtime-API-36-Files) · [Italiano](IT-Runtime-API-36-Files) · [Español](ES-Runtime-API-36-Files) · [繁體中文](ZH-TW-Runtime-API-36-Files) · [日本語](JA-Runtime-API-36-Files) · [한국어](KO-Runtime-API-36-Files)

# Tiempo de ejecución API — Archivos

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

Cada equipo abre una tarjeta con firmas C#, parámetros y varios ejemplos independientes.

<a id="api-uo-changeprofile"></a>
### [UO.ChangeProfile](ES-UO-Topic-profiles-configuration#uo-changeprofile)

[Perfiles y configuración](ES-UO-Topic-profiles-configuration)

Cambia la selección de perfil **desconectado** C#/ClassicUO a otro perfil de personaje existente en el servidor actual. Los metadatos de caracteres guardados con el perfil se utilizan para configurar el próximo inicio de sesión/reconexión. El perfil actual se guarda y descarga antes de aceptar la nueva selección.

<a id="api-uo-extchangeprofile"></a>
### [UO.ExtChangeProfile](ES-UO-Topic-profiles-configuration#uo-extchangeprofile)

[Perfiles y configuración](ES-UO-Topic-profiles-configuration)

Extended profile selection for a disconnected client. The command validates that the target profile exists beneath the selected server-name folder, saves/unloads the current profile, stores the selected shard in ClassicUO settings and supplies the target character to the real login character-selection flow.

<a id="api-uo-getprofile"></a>
### [UO.GetProfile](ES-UO-Topic-profiles-configuration#uo-getprofile)

[Perfiles y configuración](ES-UO-Topic-profiles-configuration)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-loadhotkeys"></a>
### [UO.LoadHotkeys](ES-UO-Topic-profiles-configuration#uo-loadhotkeys)

[Perfiles y configuración](ES-UO-Topic-profiles-configuration)

Reloads the macro/hotkey definitions for the **current profile** from `macros.xml`. Because profile storage is server-scoped, the file is read from the active server-name profile folder for the current character.

<a id="api-uo-profilename"></a>
### [UO.ProfileName](ES-UO-Topic-profiles-configuration#uo-profilename)

[Perfiles y configuración](ES-UO-Topic-profiles-configuration)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-profileshardname"></a>
### [UO.ProfileShardName](ES-UO-Topic-profiles-configuration#uo-profileshardname)

[Perfiles y configuración](ES-UO-Topic-profiles-configuration)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-reqprofile"></a>
### [UO.ReqProfile](ES-UO-Topic-profiles-configuration#uo-reqprofile)

[Perfiles y configuración](ES-UO-Topic-profiles-configuration)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-resetprofile"></a>
### [UO.ResetProfile](ES-UO-Topic-profiles-configuration#uo-resetprofile)

[Perfiles y configuración](ES-UO-Topic-profiles-configuration)

Resets the **currently loaded ClassicUO/C# character profile** to `default.json` (or built-in defaults when no default file exists). The profile identity is preserved: account/user name, connected server name and character name are copied back into the reset profile. The result is saved to the current server-specific `profile.json`.

<a id="api-uo-saveconfig"></a>
### [UO.SaveConfig](ES-UO-Topic-profiles-configuration#uo-saveconfig)

[Perfiles y configuración](ES-UO-Topic-profiles-configuration)

Guarda la configuración actual.

<a id="api-uo-savehotkeys"></a>
### [UO.SaveHotkeys](ES-UO-Topic-profiles-configuration#uo-savehotkeys)

[Perfiles y configuración](ES-UO-Topic-profiles-configuration)

Writes the current macro list to the active profile's `macros.xml`. The file is stored under the current server-name/character profile directory.
