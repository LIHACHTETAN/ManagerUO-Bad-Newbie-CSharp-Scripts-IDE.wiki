[Українська](Runtime-API-11-Casting-Commands) · [Русский](RU-Runtime-API-11-Casting-Commands) · [English](EN-Runtime-API-11-Casting-Commands) · [Deutsch](DE-Runtime-API-11-Casting-Commands) · [Français](FR-Runtime-API-11-Casting-Commands) · [Italiano](IT-Runtime-API-11-Casting-Commands) · [Español](ES-Runtime-API-11-Casting-Commands) · [繁體中文](ZH-TW-Runtime-API-11-Casting-Commands) · [日本語](JA-Runtime-API-11-Casting-Commands) · [한국어](KO-Runtime-API-11-Casting-Commands)

# 運行時 API — 投射指令

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

每個團隊打開一張帶有C#簽名、參數和幾個獨立範例的卡片。

<a id="api-uo-cast"></a>
### [UO.Cast](ZH-TW-UO-Topic-magic#uo-cast)

[魔法](ZH-TW-UO-Topic-magic)

發送使用咒語/技能的請求。如果用戶端接受請求，則帶有一個參數的字串形式傳回 1；如果名稱未知或被拒絕，則傳回 0。這並不是對伺服器成功生效的確認。帶有目標的表單首先將目標排隊，然後調度操作。帶有 target=0/-1 的緊湊形式使用過濾器搜尋字元；直接使用顯式serial。最後一個標誌UO.Wait/waitTarget允許等待目標隊列被消耗長達1000毫秒；超時則回傳0，並清空隊列。該標誌不是以毫秒為單位的持續時間。

<a id="api-uo-castability"></a>
### [UO.CastAbility](ZH-TW-UO-Topic-magic#uo-castability)

[魔法](ZH-TW-UO-Topic-magic)

通过名称或数字ID激活武器能力。 CastAbility 是UseAbility 的別名。如果 ID 无效/无字符，则返回 0；接受请求并不能保证成功命中服务器。

<a id="api-uo-casttoobject"></a>
### [UO.CastToObject](ZH-TW-UO-Topic-magic#uo-casttoobject)

[魔法](ZH-TW-UO-Topic-magic)

Queues/sets the object target and submits the spell through the ClassicUO cast bridge. The target UO.Wait is cancelled when the cast request itself is rejected so a failed `CastToObject` does not leave a stale target trap behind.

<a id="api-uo-isactivespellability"></a>
### [UO.IsActiveSpellAbility](ZH-TW-UO-Topic-magic#uo-isactivespellability)

[魔法](ZH-TW-UO-Topic-magic)

如果指定的咒語或能力目前在角色上處於活動狀態，則傳回 true ，否則傳回 false 。

<a id="api-uo-ticksspell"></a>
### [UO.TicksSpell](ZH-TW-UO-Topic-magic#uo-ticksspell)

[魔法](ZH-TW-UO-Topic-magic)

傳回接受轉換請求時UO.Timer的儲存值。單位是十分之一秒；不確認咒語的結果。
