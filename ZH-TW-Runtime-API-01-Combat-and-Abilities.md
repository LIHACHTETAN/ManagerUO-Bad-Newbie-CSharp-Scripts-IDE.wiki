[Українська](Runtime-API-01-Combat-and-Abilities) · [Русский](RU-Runtime-API-01-Combat-and-Abilities) · [English](EN-Runtime-API-01-Combat-and-Abilities) · [Deutsch](DE-Runtime-API-01-Combat-and-Abilities) · [Français](FR-Runtime-API-01-Combat-and-Abilities) · [Italiano](IT-Runtime-API-01-Combat-and-Abilities) · [Español](ES-Runtime-API-01-Combat-and-Abilities) · [繁體中文](ZH-TW-Runtime-API-01-Combat-and-Abilities) · [日本語](JA-Runtime-API-01-Combat-and-Abilities) · [한국어](KO-Runtime-API-01-Combat-and-Abilities)

# 運行時API - 戰鬥與能力

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

每個團隊打開一張帶有C#簽名、參數和幾個獨立範例的卡片。

<a id="api-uo-attack"></a>
### [UO.Attack](ZH-TW-UO-Topic-combat#uo-attack)

[戰鬥](ZH-TW-UO-Topic-combat)

將攻擊請求定向到特定的serial。適合當目標已被使用者選擇或被其他團隊找到時；這裡沒有按服裝/距離進行獨立搜尋。


<a id="api-uo-attacknearest"></a>
### [UO.AttackNearest](ZH-TW-UO-Topic-combat#uo-attacknearest)

[戰鬥](ZH-TW-UO-Topic-combat)

選擇一個合適的戰鬥目標並將其傳遞給攻擊處理程序。過濾器限制可接受的字元；自訂classMask設定設備和類別優先級，最近的-類別內的選擇。


<a id="api-uo-iswarmode"></a>
### [UO.IsWarMode](ZH-TW-UO-Topic-combat#uo-iswarmode)

[戰鬥](ZH-TW-UO-Topic-combat)

檢查戰鬥姿態mobile。


<a id="api-uo-lastattack"></a>
### [UO.LastAttack](ZH-TW-UO-Topic-combat#uo-lastattack)

[戰鬥](ZH-TW-UO-Topic-combat)

讀取最後攻擊目標的serial。


<a id="api-uo-setwarmode"></a>
### [UO.SetWarMode](ZH-TW-UO-Topic-combat#uo-setwarmode)

[戰鬥](ZH-TW-UO-Topic-combat)

請求角色的戰鬥或和平模式。


<a id="api-uo-warmode"></a>
### [UO.WarMode](ZH-TW-UO-Topic-combat#uo-warmode)

[戰鬥](ZH-TW-UO-Topic-combat)

讀取或查詢角色的戰鬥模式。


<a id="api-uo-wartargetid"></a>
### [UO.WarTargetID](ZH-TW-UO-Topic-combat#uo-wartargetid)

[戰鬥](ZH-TW-UO-Topic-combat)

讀取最後攻擊目標的serial。
