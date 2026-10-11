[Українська](Runtime-API-36-Files) · [Русский](RU-Runtime-API-36-Files) · [English](EN-Runtime-API-36-Files) · [Deutsch](DE-Runtime-API-36-Files) · [Français](FR-Runtime-API-36-Files) · [Italiano](IT-Runtime-API-36-Files) · [Español](ES-Runtime-API-36-Files) · [繁體中文](ZH-TW-Runtime-API-36-Files) · [日本語](JA-Runtime-API-36-Files) · [한국어](KO-Runtime-API-36-Files)

# 運行時 API — 文件

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

每個團隊打開一張帶有C#簽名、參數和幾個獨立範例的卡片。

<a id="api-uo-changeprofile"></a>
### [UO.ChangeProfile](ZH-TW-UO-Topic-profiles-configuration#uo-changeprofile)

[簡介&配置](ZH-TW-UO-Topic-profiles-configuration)

將 **斷開連接** C#/ClassicUO 設定檔選擇切換到目前伺服器上的另一個現有角色設定檔。與設定檔一起儲存的角色元資料用於設定下次登入/重新連線。在接受新選擇之前，將儲存並卸載目前設定檔。

<a id="api-uo-extchangeprofile"></a>
### [UO.ExtChangeProfile](ZH-TW-UO-Topic-profiles-configuration#uo-extchangeprofile)

[簡介&配置](ZH-TW-UO-Topic-profiles-configuration)

Extended profile selection for a disconnected client. The command validates that the target profile exists beneath the selected server-name folder, saves/unloads the current profile, stores the selected shard in ClassicUO settings and supplies the target character to the real login character-selection flow.

<a id="api-uo-getprofile"></a>
### [UO.GetProfile](ZH-TW-UO-Topic-profiles-configuration#uo-getprofile)

[簡介&配置](ZH-TW-UO-Topic-profiles-configuration)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-loadhotkeys"></a>
### [UO.LoadHotkeys](ZH-TW-UO-Topic-profiles-configuration#uo-loadhotkeys)

[簡介&配置](ZH-TW-UO-Topic-profiles-configuration)

Reloads the macro/hotkey definitions for the **current profile** from `macros.xml`. Because profile storage is server-scoped, the file is read from the active server-name profile folder for the current character.

<a id="api-uo-profilename"></a>
### [UO.ProfileName](ZH-TW-UO-Topic-profiles-configuration#uo-profilename)

[簡介&配置](ZH-TW-UO-Topic-profiles-configuration)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-profileshardname"></a>
### [UO.ProfileShardName](ZH-TW-UO-Topic-profiles-configuration#uo-profileshardname)

[簡介&配置](ZH-TW-UO-Topic-profiles-configuration)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-reqprofile"></a>
### [UO.ReqProfile](ZH-TW-UO-Topic-profiles-configuration#uo-reqprofile)

[簡介&配置](ZH-TW-UO-Topic-profiles-configuration)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-resetprofile"></a>
### [UO.ResetProfile](ZH-TW-UO-Topic-profiles-configuration#uo-resetprofile)

[簡介&配置](ZH-TW-UO-Topic-profiles-configuration)

Resets the **currently loaded ClassicUO/C# character profile** to `default.json` (or built-in defaults when no default file exists). The profile identity is preserved: account/user name, connected server name and character name are copied back into the reset profile. The result is saved to the current server-specific `profile.json`.

<a id="api-uo-saveconfig"></a>
### [UO.SaveConfig](ZH-TW-UO-Topic-profiles-configuration#uo-saveconfig)

[簡介&配置](ZH-TW-UO-Topic-profiles-configuration)

儲存目前配置。

<a id="api-uo-savehotkeys"></a>
### [UO.SaveHotkeys](ZH-TW-UO-Topic-profiles-configuration#uo-savehotkeys)

[簡介&配置](ZH-TW-UO-Topic-profiles-configuration)

Writes the current macro list to the active profile's `macros.xml`. The file is stored under the current server-name/character profile directory.
