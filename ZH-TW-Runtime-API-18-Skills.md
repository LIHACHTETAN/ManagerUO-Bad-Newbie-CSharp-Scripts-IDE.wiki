[Українська](Runtime-API-18-Skills) · [Русский](RU-Runtime-API-18-Skills) · [English](EN-Runtime-API-18-Skills) · [Deutsch](DE-Runtime-API-18-Skills) · [Français](FR-Runtime-API-18-Skills) · [Italiano](IT-Runtime-API-18-Skills) · [Español](ES-Runtime-API-18-Skills) · [繁體中文](ZH-TW-Runtime-API-18-Skills) · [日本語](JA-Runtime-API-18-Skills) · [한국어](KO-Runtime-API-18-Skills)

# 運行時 API - 技能

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

每個團隊打開一張帶有C#簽名、參數和幾個獨立範例的卡片。

<a id="api-uo-getskillcap"></a>
### [UO.GetSkillCap](ZH-TW-UO-Topic-skills#uo-getskillcap)

[技能](ZH-TW-UO-Topic-skills)

讀取從伺服器收到的技能限制。


<a id="api-uo-getskillcurrentvalue"></a>
### [UO.GetSkillCurrentValue](ZH-TW-UO-Topic-skills#uo-getskillcurrentvalue)

[技能](ZH-TW-UO-Topic-skills)

讀取帶有修飾符的技能的有效值。


<a id="api-uo-getskilllockstate"></a>
### [UO.GetSkillLockState](ZH-TW-UO-Topic-skills#uo-getskilllockstate)

[技能](ZH-TW-UO-Topic-skills)

讀取本地技能變更模式。


<a id="api-uo-getskillvalue"></a>
### [UO.GetSkillValue](ZH-TW-UO-Topic-skills#uo-getskillvalue)

[技能](ZH-TW-UO-Topic-skills)

讀取沒有修飾符的技能的基礎值。


<a id="api-uo-setskilllockstate"></a>
### [UO.SetSkillLockState](ZH-TW-UO-Topic-skills#uo-setskilllockstate)

[技能](ZH-TW-UO-Topic-skills)

請求更改技能模式。


<a id="api-uo-skilllockstate"></a>
### [UO.SkillLockState](ZH-TW-UO-Topic-skills#uo-skilllockstate)

[技能](ZH-TW-UO-Topic-skills)

請求更改技能模式。


<a id="api-uo-skillval"></a>
### [UO.SkillVal](ZH-TW-UO-Topic-skills#uo-skillval)

[技能](ZH-TW-UO-Topic-skills)

讀取技能或其模式/成長的遺留價值。


<a id="api-uo-ticksskill"></a>
### [UO.TicksSkill](ZH-TW-UO-Topic-skills#uo-ticksskill)

[技能](ZH-TW-UO-Topic-skills)

讀取保存的標記TicksSkill。


<a id="api-uo-useskill"></a>
### [UO.UseSkill](ZH-TW-UO-Topic-skills#uo-useskill)

[技能](ZH-TW-UO-Topic-skills)

要求伺服器按名稱使用該技能。僅有一個參數：skillName。 UO.UseSkill("Hiding")試圖隱藏自己的性格。如果技能需要目標，請透過遊戲瞄準器選擇它，或提前使用單獨的命令WaitTargetObject選擇它。
