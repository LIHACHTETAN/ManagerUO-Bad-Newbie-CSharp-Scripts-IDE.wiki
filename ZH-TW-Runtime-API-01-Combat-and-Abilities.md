[Українська](Runtime-API-01-Combat-and-Abilities) · [Русский](RU-Runtime-API-01-Combat-and-Abilities) · [English](EN-Runtime-API-01-Combat-and-Abilities) · [Deutsch](DE-Runtime-API-01-Combat-and-Abilities) · [Français](FR-Runtime-API-01-Combat-and-Abilities) · [Italiano](IT-Runtime-API-01-Combat-and-Abilities) · [Español](ES-Runtime-API-01-Combat-and-Abilities) · [繁體中文](ZH-TW-Runtime-API-01-Combat-and-Abilities) · [日本語](JA-Runtime-API-01-Combat-and-Abilities) · [한국어](KO-Runtime-API-01-Combat-and-Abilities)

# 運行時API - 戰鬥與能力

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

每個團隊打開一張帶有C#簽名、參數和幾個獨立範例的卡片。

<a id="api-uo-attack"></a>
### [UO.Attack](ZH-TW-UO-Topic-combat#uo-attack)

[戰鬥](ZH-TW-UO-Topic-combat)

攻擊指定ObjID的手機。

<a id="api-uo-attacknearest"></a>
### [UO.AttackNearest](ZH-TW-UO-Topic-combat#uo-attacknearest)

[戰鬥](ZH-TW-UO-Topic-combat)

根據知名度和附加過濾器距離、body、maxZ、最近、顏色、classMask、aliveOnly、visibleOnly 選擇一個角色，然後發送攻擊請求。 classMask選擇裝備裝備的自訂規則及其優先順序；規則是透過UO.SetClassMask創建的。傳回值非零－選擇serial； 0 - 沒有適當的目標。支援 1–9 參數。

<a id="api-uo-iswarmode"></a>
### [UO.IsWarMode](ZH-TW-UO-Topic-combat#uo-iswarmode)

[戰鬥](ZH-TW-UO-Topic-combat)

true，如果所選角色或生物處於戰鬥模式；否則false。

<a id="api-uo-lastattack"></a>
### [UO.LastAttack](ZH-TW-UO-Topic-combat#uo-lastattack)

[戰鬥](ZH-TW-UO-Topic-combat)

傳回角色攻擊的最後一個行動裝置的序號（ID）。

<a id="api-uo-setwarmode"></a>
### [UO.SetWarMode](ZH-TW-UO-Topic-combat#uo-setwarmode)

[戰鬥](ZH-TW-UO-Topic-combat)

啟用或停用角色的戰爭模式（戰鬥姿態）。

<a id="api-uo-warmode"></a>
### [UO.WarMode](ZH-TW-UO-Topic-combat#uo-warmode)

[戰鬥](ZH-TW-UO-Topic-combat)

開啟1，關閉0，或切換翻轉戰鬥模式。

<a id="api-uo-wartargetid"></a>
### [UO.WarTargetID](ZH-TW-UO-Topic-combat#uo-wartargetid)

[戰鬥](ZH-TW-UO-Topic-combat)

返回目前戰鬥目標（目前被攻擊的行動裝置）的serial（ID）。
