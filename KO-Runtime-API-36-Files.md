[Українська](Runtime-API-36-Files) · [Русский](RU-Runtime-API-36-Files) · [English](EN-Runtime-API-36-Files) · [Deutsch](DE-Runtime-API-36-Files) · [Français](FR-Runtime-API-36-Files) · [Italiano](IT-Runtime-API-36-Files) · [Español](ES-Runtime-API-36-Files) · [繁體中文](ZH-TW-Runtime-API-36-Files) · [日本語](JA-Runtime-API-36-Files) · [한국어](KO-Runtime-API-36-Files)

# 런타임 API — 파일

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

각 팀은 C# 서명, 매개변수 및 몇 가지 독립적인 예시가 포함된 카드를 엽니다.

<a id="api-uo-changeprofile"></a>
### [UO.ChangeProfile](KO-API-UO-ChangeProfile)

[프로필 및 구성](KO-UO-Topic-profiles-configuration)

**연결 끊김** C#/ClassicUO 프로필 선택을 현재 서버의 다른 기존 캐릭터 프로필로 전환합니다. 프로필과 함께 저장된 문자 메타데이터는 다음 로그인/재접속을 구성하는 데 사용됩니다. 새 선택 사항이 적용되기 전에 현재 프로필이 저장되고 언로드됩니다.

<a id="api-uo-extchangeprofile"></a>
### [UO.ExtChangeProfile](KO-API-UO-ExtChangeProfile)

[프로필 및 구성](KO-UO-Topic-profiles-configuration)

Extended profile selection for a disconnected client. The command validates that the target profile exists beneath the selected server-name folder, saves/unloads the current profile, stores the selected shard in ClassicUO settings and supplies the target character to the real login character-selection flow.

<a id="api-uo-getprofile"></a>
### [UO.GetProfile](KO-API-UO-GetProfile)

[프로필 및 구성](KO-UO-Topic-profiles-configuration)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-loadhotkeys"></a>
### [UO.LoadHotkeys](KO-API-UO-LoadHotkeys)

[프로필 및 구성](KO-UO-Topic-profiles-configuration)

Reloads the macro/hotkey definitions for the **current profile** from `macros.xml`. Because profile storage is server-scoped, the file is read from the active server-name profile folder for the current character.

<a id="api-uo-profilename"></a>
### [UO.ProfileName](KO-API-UO-ProfileName)

[프로필 및 구성](KO-UO-Topic-profiles-configuration)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-profileshardname"></a>
### [UO.ProfileShardName](KO-API-UO-ProfileShardName)

[프로필 및 구성](KO-UO-Topic-profiles-configuration)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-reqprofile"></a>
### [UO.ReqProfile](KO-API-UO-ReqProfile)

[프로필 및 구성](KO-UO-Topic-profiles-configuration)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-resetprofile"></a>
### [UO.ResetProfile](KO-API-UO-ResetProfile)

[프로필 및 구성](KO-UO-Topic-profiles-configuration)

Resets the **currently loaded ClassicUO/C# character profile** to `default.json` (or built-in defaults when no default file exists). The profile identity is preserved: account/user name, connected server name and character name are copied back into the reset profile. The result is saved to the current server-specific `profile.json`.

<a id="api-uo-saveconfig"></a>
### [UO.SaveConfig](KO-API-UO-SaveConfig)

[프로필 및 구성](KO-UO-Topic-profiles-configuration)

현재 구성을 저장합니다.

<a id="api-uo-savehotkeys"></a>
### [UO.SaveHotkeys](KO-API-UO-SaveHotkeys)

[프로필 및 구성](KO-UO-Topic-profiles-configuration)

Writes the current macro list to the active profile's `macros.xml`. The file is stored under the current server-name/character profile directory.
