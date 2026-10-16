[Українська](Runtime-API-11-Casting-Commands) · [Русский](RU-Runtime-API-11-Casting-Commands) · [English](EN-Runtime-API-11-Casting-Commands) · [Deutsch](DE-Runtime-API-11-Casting-Commands) · [Français](FR-Runtime-API-11-Casting-Commands) · [Italiano](IT-Runtime-API-11-Casting-Commands) · [Español](ES-Runtime-API-11-Casting-Commands) · [繁體中文](ZH-TW-Runtime-API-11-Casting-Commands) · [日本語](JA-Runtime-API-11-Casting-Commands) · [한국어](KO-Runtime-API-11-Casting-Commands)

# 運行時 API — 投射指令

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

每個團隊打開一張帶有C#簽名、參數和幾個獨立範例的卡片。

<a id="api-uo-cast"></a>
### [UO.Cast](ZH-TW-UO-Topic-magic#uo-cast)

[魔法](ZH-TW-UO-Topic-magic)

請求使用名字咒語。恰好一個參數：spellName，例如UO.Cast("Heal")。單獨選擇目標：使用滑鼠使用出現的十字線或經過WaitTargetObject之前的Cast。接受請求並不確認效果成功。


<a id="api-uo-castability"></a>
### [UO.CastAbility](ZH-TW-UO-Topic-magic#uo-castability)

[魔法](ZH-TW-UO-Topic-magic)

透過切換當前武器的選定能力 UseAbility：再次呼叫已選擇的能力會刪除選擇。


<a id="api-uo-casttoobject"></a>
### [UO.CastToObject](ZH-TW-UO-Topic-magic#uo-casttoobject)

[魔法](ZH-TW-UO-Topic-magic)

放置一個等待的物體目標並按名稱或數字ID發送咒語。


<a id="api-uo-isactivespellability"></a>
### [UO.IsActiveSpellAbility](ZH-TW-UO-Topic-magic#uo-isactivespellability)

[魔法](ZH-TW-UO-Topic-magic)

检查服务器是否已报告所选能力/法术的活动状态。在重新激活引導能力之前很有用。它不会打开任何东西，不会施放或选择目标。


<a id="api-uo-ticksspell"></a>
### [UO.TicksSpell](ZH-TW-UO-Topic-magic#uo-ticksspell)

[魔法](ZH-TW-UO-Topic-magic)

讀取保存的標記TicksSpell。
