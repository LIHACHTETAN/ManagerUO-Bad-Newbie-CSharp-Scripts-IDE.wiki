[Українська](Runtime-API-36-Files) · [Русский](RU-Runtime-API-36-Files) · [English](EN-Runtime-API-36-Files) · [Deutsch](DE-Runtime-API-36-Files) · [Français](FR-Runtime-API-36-Files) · [Italiano](IT-Runtime-API-36-Files) · [Español](ES-Runtime-API-36-Files) · [繁體中文](ZH-TW-Runtime-API-36-Files) · [日本語](JA-Runtime-API-36-Files) · [한국어](KO-Runtime-API-36-Files)

# Laufzeit API – Dateien

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Jedes Team öffnet eine Karte mit C#-Signaturen, Parametern und mehreren unabhängigen Beispielen.

<a id="api-uo-changeprofile"></a>
### [UO.ChangeProfile](DE-UO-Topic-profiles-configuration#uo-changeprofile)

[Profile & Konfiguration](DE-UO-Topic-profiles-configuration)

Schaltet die **getrennte** C#/ClassicUO-Profilauswahl auf ein anderes vorhandenes Charakterprofil auf dem aktuellen Server um. Mit dem Profil gespeicherte Zeichenmetadaten werden zum Konfigurieren der nächsten Anmeldung/Wiederverbindung verwendet. Das aktuelle Profil wird gespeichert und entladen, bevor die neue Auswahl übernommen wird.

<a id="api-uo-extchangeprofile"></a>
### [UO.ExtChangeProfile](DE-UO-Topic-profiles-configuration#uo-extchangeprofile)

[Profile & Konfiguration](DE-UO-Topic-profiles-configuration)

Extended profile selection for a disconnected client. The command validates that the target profile exists beneath the selected server-name folder, saves/unloads the current profile, stores the selected shard in ClassicUO settings and supplies the target character to the real login character-selection flow.

<a id="api-uo-getprofile"></a>
### [UO.GetProfile](DE-UO-Topic-profiles-configuration#uo-getprofile)

[Profile & Konfiguration](DE-UO-Topic-profiles-configuration)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-loadhotkeys"></a>
### [UO.LoadHotkeys](DE-UO-Topic-profiles-configuration#uo-loadhotkeys)

[Profile & Konfiguration](DE-UO-Topic-profiles-configuration)

Reloads the macro/hotkey definitions for the **current profile** from `macros.xml`. Because profile storage is server-scoped, the file is read from the active server-name profile folder for the current character.

<a id="api-uo-profilename"></a>
### [UO.ProfileName](DE-UO-Topic-profiles-configuration#uo-profilename)

[Profile & Konfiguration](DE-UO-Topic-profiles-configuration)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-profileshardname"></a>
### [UO.ProfileShardName](DE-UO-Topic-profiles-configuration#uo-profileshardname)

[Profile & Konfiguration](DE-UO-Topic-profiles-configuration)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-reqprofile"></a>
### [UO.ReqProfile](DE-UO-Topic-profiles-configuration#uo-reqprofile)

[Profile & Konfiguration](DE-UO-Topic-profiles-configuration)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-resetprofile"></a>
### [UO.ResetProfile](DE-UO-Topic-profiles-configuration#uo-resetprofile)

[Profile & Konfiguration](DE-UO-Topic-profiles-configuration)

Resets the **currently loaded ClassicUO/C# character profile** to `default.json` (or built-in defaults when no default file exists). The profile identity is preserved: account/user name, connected server name and character name are copied back into the reset profile. The result is saved to the current server-specific `profile.json`.

<a id="api-uo-saveconfig"></a>
### [UO.SaveConfig](DE-UO-Topic-profiles-configuration#uo-saveconfig)

[Profile & Konfiguration](DE-UO-Topic-profiles-configuration)

Speichert die aktuelle Konfiguration.

<a id="api-uo-savehotkeys"></a>
### [UO.SaveHotkeys](DE-UO-Topic-profiles-configuration#uo-savehotkeys)

[Profile & Konfiguration](DE-UO-Topic-profiles-configuration)

Writes the current macro list to the active profile's `macros.xml`. The file is stored under the current server-name/character profile directory.
