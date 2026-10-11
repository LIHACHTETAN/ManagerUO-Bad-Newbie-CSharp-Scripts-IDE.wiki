[Українська](Runtime-API-36-Files) · [Русский](RU-Runtime-API-36-Files) · [English](EN-Runtime-API-36-Files) · [Deutsch](DE-Runtime-API-36-Files) · [Français](FR-Runtime-API-36-Files) · [Italiano](IT-Runtime-API-36-Files) · [Español](ES-Runtime-API-36-Files) · [繁體中文](ZH-TW-Runtime-API-36-Files) · [日本語](JA-Runtime-API-36-Files) · [한국어](KO-Runtime-API-36-Files)

# Runtime API — File

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

Ogni squadra apre una carta con firme C#, parametri e diversi esempi indipendenti.

<a id="api-uo-changeprofile"></a>
### [UO.ChangeProfile](IT-UO-Topic-profiles-configuration#uo-changeprofile)

[Profili e configurazione](IT-UO-Topic-profiles-configuration)

Cambia la selezione del profilo **disconnesso** C#/ClassicUO su un altro profilo di personaggio esistente sul server corrente. I metadati dei caratteri salvati con il profilo vengono utilizzati per configurare il successivo accesso/riconnessione. Il profilo corrente viene salvato e scaricato prima che la nuova selezione venga accettata.

<a id="api-uo-extchangeprofile"></a>
### [UO.ExtChangeProfile](IT-UO-Topic-profiles-configuration#uo-extchangeprofile)

[Profili e configurazione](IT-UO-Topic-profiles-configuration)

Extended profile selection for a disconnected client. The command validates that the target profile exists beneath the selected server-name folder, saves/unloads the current profile, stores the selected shard in ClassicUO settings and supplies the target character to the real login character-selection flow.

<a id="api-uo-getprofile"></a>
### [UO.GetProfile](IT-UO-Topic-profiles-configuration#uo-getprofile)

[Profili e configurazione](IT-UO-Topic-profiles-configuration)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-loadhotkeys"></a>
### [UO.LoadHotkeys](IT-UO-Topic-profiles-configuration#uo-loadhotkeys)

[Profili e configurazione](IT-UO-Topic-profiles-configuration)

Reloads the macro/hotkey definitions for the **current profile** from `macros.xml`. Because profile storage is server-scoped, the file is read from the active server-name profile folder for the current character.

<a id="api-uo-profilename"></a>
### [UO.ProfileName](IT-UO-Topic-profiles-configuration#uo-profilename)

[Profili e configurazione](IT-UO-Topic-profiles-configuration)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-profileshardname"></a>
### [UO.ProfileShardName](IT-UO-Topic-profiles-configuration#uo-profileshardname)

[Profili e configurazione](IT-UO-Topic-profiles-configuration)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-reqprofile"></a>
### [UO.ReqProfile](IT-UO-Topic-profiles-configuration#uo-reqprofile)

[Profili e configurazione](IT-UO-Topic-profiles-configuration)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-resetprofile"></a>
### [UO.ResetProfile](IT-UO-Topic-profiles-configuration#uo-resetprofile)

[Profili e configurazione](IT-UO-Topic-profiles-configuration)

Resets the **currently loaded ClassicUO/C# character profile** to `default.json` (or built-in defaults when no default file exists). The profile identity is preserved: account/user name, connected server name and character name are copied back into the reset profile. The result is saved to the current server-specific `profile.json`.

<a id="api-uo-saveconfig"></a>
### [UO.SaveConfig](IT-UO-Topic-profiles-configuration#uo-saveconfig)

[Profili e configurazione](IT-UO-Topic-profiles-configuration)

Salva la configurazione corrente.

<a id="api-uo-savehotkeys"></a>
### [UO.SaveHotkeys](IT-UO-Topic-profiles-configuration#uo-savehotkeys)

[Profili e configurazione](IT-UO-Topic-profiles-configuration)

Writes the current macro list to the active profile's `macros.xml`. The file is stored under the current server-name/character profile directory.
