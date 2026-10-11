[Українська](Runtime-API-36-Files) · [Русский](RU-Runtime-API-36-Files) · [English](EN-Runtime-API-36-Files) · [Deutsch](DE-Runtime-API-36-Files) · [Français](FR-Runtime-API-36-Files) · [Italiano](IT-Runtime-API-36-Files) · [Español](ES-Runtime-API-36-Files) · [繁體中文](ZH-TW-Runtime-API-36-Files) · [日本語](JA-Runtime-API-36-Files) · [한국어](KO-Runtime-API-36-Files)

# Runtime API — Fichiers

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Chaque équipe ouvre une carte avec des signatures C#, des paramètres et plusieurs exemples indépendants.

<a id="api-uo-changeprofile"></a>
### [UO.ChangeProfile](FR-UO-Topic-profiles-configuration#uo-changeprofile)

[Profils et configuration](FR-UO-Topic-profiles-configuration)

Bascule la sélection de profil **déconnecté** C#/ClassicUO vers un autre profil de personnage existant sur le serveur actuel. Les métadonnées de caractères enregistrées avec le profil sont utilisées pour configurer la prochaine connexion/reconnexion. Le profil actuel est enregistré et déchargé avant que la nouvelle sélection ne soit acceptée.

<a id="api-uo-extchangeprofile"></a>
### [UO.ExtChangeProfile](FR-UO-Topic-profiles-configuration#uo-extchangeprofile)

[Profils et configuration](FR-UO-Topic-profiles-configuration)

Extended profile selection for a disconnected client. The command validates that the target profile exists beneath the selected server-name folder, saves/unloads the current profile, stores the selected shard in ClassicUO settings and supplies the target character to the real login character-selection flow.

<a id="api-uo-getprofile"></a>
### [UO.GetProfile](FR-UO-Topic-profiles-configuration#uo-getprofile)

[Profils et configuration](FR-UO-Topic-profiles-configuration)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-loadhotkeys"></a>
### [UO.LoadHotkeys](FR-UO-Topic-profiles-configuration#uo-loadhotkeys)

[Profils et configuration](FR-UO-Topic-profiles-configuration)

Reloads the macro/hotkey definitions for the **current profile** from `macros.xml`. Because profile storage is server-scoped, the file is read from the active server-name profile folder for the current character.

<a id="api-uo-profilename"></a>
### [UO.ProfileName](FR-UO-Topic-profiles-configuration#uo-profilename)

[Profils et configuration](FR-UO-Topic-profiles-configuration)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-profileshardname"></a>
### [UO.ProfileShardName](FR-UO-Topic-profiles-configuration#uo-profileshardname)

[Profils et configuration](FR-UO-Topic-profiles-configuration)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-reqprofile"></a>
### [UO.ReqProfile](FR-UO-Topic-profiles-configuration#uo-reqprofile)

[Profils et configuration](FR-UO-Topic-profiles-configuration)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-resetprofile"></a>
### [UO.ResetProfile](FR-UO-Topic-profiles-configuration#uo-resetprofile)

[Profils et configuration](FR-UO-Topic-profiles-configuration)

Resets the **currently loaded ClassicUO/C# character profile** to `default.json` (or built-in defaults when no default file exists). The profile identity is preserved: account/user name, connected server name and character name are copied back into the reset profile. The result is saved to the current server-specific `profile.json`.

<a id="api-uo-saveconfig"></a>
### [UO.SaveConfig](FR-UO-Topic-profiles-configuration#uo-saveconfig)

[Profils et configuration](FR-UO-Topic-profiles-configuration)

Enregistre la configuration actuelle.

<a id="api-uo-savehotkeys"></a>
### [UO.SaveHotkeys](FR-UO-Topic-profiles-configuration#uo-savehotkeys)

[Profils et configuration](FR-UO-Topic-profiles-configuration)

Writes the current macro list to the active profile's `macros.xml`. The file is stored under the current server-name/character profile directory.
