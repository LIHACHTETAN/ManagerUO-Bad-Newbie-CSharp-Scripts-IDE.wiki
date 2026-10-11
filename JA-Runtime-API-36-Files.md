[Українська](Runtime-API-36-Files) · [Русский](RU-Runtime-API-36-Files) · [English](EN-Runtime-API-36-Files) · [Deutsch](DE-Runtime-API-36-Files) · [Français](FR-Runtime-API-36-Files) · [Italiano](IT-Runtime-API-36-Files) · [Español](ES-Runtime-API-36-Files) · [繁體中文](ZH-TW-Runtime-API-36-Files) · [日本語](JA-Runtime-API-36-Files) · [한국어](KO-Runtime-API-36-Files)

# ランタイム API — ファイル

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

各チームは、C#-署名、パラメーター、およびいくつかの独立した例を含むカードを開きます。

<a id="api-uo-changeprofile"></a>
### [UO.ChangeProfile](JA-API-UO-ChangeProfile)

[プロファイルと構成](JA-UO-Topic-profiles-configuration)

**切断** C#/ClassicUO プロファイル選択を、現在のサーバー上の別の既存のキャラクター プロファイルに切り替えます。プロファイルとともに保存された文字メタデータは、次回のログイン/再接続を構成するために使用されます。現在のプロファイルは保存され、新しい選択が受け入れられる前にアンロードされます。

<a id="api-uo-extchangeprofile"></a>
### [UO.ExtChangeProfile](JA-API-UO-ExtChangeProfile)

[プロファイルと構成](JA-UO-Topic-profiles-configuration)

Extended profile selection for a disconnected client. The command validates that the target profile exists beneath the selected server-name folder, saves/unloads the current profile, stores the selected shard in ClassicUO settings and supplies the target character to the real login character-selection flow.

<a id="api-uo-getprofile"></a>
### [UO.GetProfile](JA-API-UO-GetProfile)

[プロファイルと構成](JA-UO-Topic-profiles-configuration)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-loadhotkeys"></a>
### [UO.LoadHotkeys](JA-API-UO-LoadHotkeys)

[プロファイルと構成](JA-UO-Topic-profiles-configuration)

Reloads the macro/hotkey definitions for the **current profile** from `macros.xml`. Because profile storage is server-scoped, the file is read from the active server-name profile folder for the current character.

<a id="api-uo-profilename"></a>
### [UO.ProfileName](JA-API-UO-ProfileName)

[プロファイルと構成](JA-UO-Topic-profiles-configuration)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-profileshardname"></a>
### [UO.ProfileShardName](JA-API-UO-ProfileShardName)

[プロファイルと構成](JA-UO-Topic-profiles-configuration)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-reqprofile"></a>
### [UO.ReqProfile](JA-API-UO-ReqProfile)

[プロファイルと構成](JA-UO-Topic-profiles-configuration)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-resetprofile"></a>
### [UO.ResetProfile](JA-API-UO-ResetProfile)

[プロファイルと構成](JA-UO-Topic-profiles-configuration)

Resets the **currently loaded ClassicUO/C# character profile** to `default.json` (or built-in defaults when no default file exists). The profile identity is preserved: account/user name, connected server name and character name are copied back into the reset profile. The result is saved to the current server-specific `profile.json`.

<a id="api-uo-saveconfig"></a>
### [UO.SaveConfig](JA-API-UO-SaveConfig)

[プロファイルと構成](JA-UO-Topic-profiles-configuration)

現在の設定を保存します。

<a id="api-uo-savehotkeys"></a>
### [UO.SaveHotkeys](JA-API-UO-SaveHotkeys)

[プロファイルと構成](JA-UO-Topic-profiles-configuration)

Writes the current macro list to the active profile's `macros.xml`. The file is stored under the current server-name/character profile directory.
