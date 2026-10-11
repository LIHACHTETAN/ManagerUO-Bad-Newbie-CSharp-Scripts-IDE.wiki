[Українська](Runtime-API-18-Skills) · [Русский](RU-Runtime-API-18-Skills) · [English](EN-Runtime-API-18-Skills) · [Deutsch](DE-Runtime-API-18-Skills) · [Français](FR-Runtime-API-18-Skills) · [Italiano](IT-Runtime-API-18-Skills) · [Español](ES-Runtime-API-18-Skills) · [繁體中文](ZH-TW-Runtime-API-18-Skills) · [日本語](JA-Runtime-API-18-Skills) · [한국어](KO-Runtime-API-18-Skills)

# 運行時 API - 技能

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

每個團隊打開一張帶有C#簽名、參數和幾個獨立範例的卡片。

<a id="api-uo-getskillcap"></a>
### [UO.GetSkillCap](ZH-TW-UO-Topic-skills#uo-getskillcap)

[技能](ZH-TW-UO-Topic-skills)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getskillcurrentvalue"></a>
### [UO.GetSkillCurrentValue](ZH-TW-UO-Topic-skills#uo-getskillcurrentvalue)

[技能](ZH-TW-UO-Topic-skills)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getskilllockstate"></a>
### [UO.GetSkillLockState](ZH-TW-UO-Topic-skills#uo-getskilllockstate)

[技能](ZH-TW-UO-Topic-skills)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getskillvalue"></a>
### [UO.GetSkillValue](ZH-TW-UO-Topic-skills#uo-getskillvalue)

[技能](ZH-TW-UO-Topic-skills)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-setskilllockstate"></a>
### [UO.SetSkillLockState](ZH-TW-UO-Topic-skills#uo-setskilllockstate)

[技能](ZH-TW-UO-Topic-skills)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-skilllockstate"></a>
### [UO.SkillLockState](ZH-TW-UO-Topic-skills#uo-skilllockstate)

[技能](ZH-TW-UO-Topic-skills)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-skillval"></a>
### [UO.SkillVal](ZH-TW-UO-Topic-skills#uo-skillval)

[技能](ZH-TW-UO-Topic-skills)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-ticksskill"></a>
### [UO.TicksSkill](ZH-TW-UO-Topic-skills#uo-ticksskill)

[技能](ZH-TW-UO-Topic-skills)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-useskill"></a>
### [UO.UseSkill](ZH-TW-UO-Topic-skills#uo-useskill)

[技能](ZH-TW-UO-Topic-skills)

發送使用咒語/技能的請求。如果用戶端接受請求，則帶有一個參數的字串形式傳回 1；如果名稱未知或被拒絕，則傳回 0。這並不是對伺服器成功生效的確認。帶有目標的表單首先將目標排隊，然後調度操作。帶有 target=0/-1 的緊湊形式使用過濾器搜尋字元；直接使用顯式serial。最後一個標誌UO.Wait/waitTarget允許等待目標隊列被消耗長達1000毫秒；超時則回傳0，並清空隊列。該標誌不是以毫秒為單位的持續時間。
