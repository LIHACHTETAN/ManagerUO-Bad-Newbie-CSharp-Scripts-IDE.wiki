[Українська](Runtime-API-28-State-Flags) · [Русский](RU-Runtime-API-28-State-Flags) · [English](EN-Runtime-API-28-State-Flags) · [Deutsch](DE-Runtime-API-28-State-Flags) · [Français](FR-Runtime-API-28-State-Flags) · [Italiano](IT-Runtime-API-28-State-Flags) · [Español](ES-Runtime-API-28-State-Flags) · [繁體中文](ZH-TW-Runtime-API-28-State-Flags) · [日本語](JA-Runtime-API-28-State-Flags) · [한국어](KO-Runtime-API-28-State-Flags)

# 運行時 API — 狀態標誌

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

每個團隊打開一張帶有C#簽名、參數和幾個獨立範例的卡片。

<a id="api-uo-alive"></a>
### [UO.Alive](ZH-TW-UO-Topic-character#uo-alive)

[人物](ZH-TW-UO-Topic-character)

讀取目前角色/客戶端狀態或執行階段的註冊值。類型在簽名中指定；要編寫，請使用適當的 Set 方法（如果已註冊）。

<a id="api-uo-dead"></a>
### [UO.Dead](ZH-TW-UO-Topic-character#uo-dead)

[人物](ZH-TW-UO-Topic-character)

若角色死亡則回傳true，否則回傳false。

<a id="api-uo-getalive"></a>
### [UO.GetAlive](ZH-TW-UO-Topic-character#uo-getalive)

[人物](ZH-TW-UO-Topic-character)

讀取目前角色/客戶端狀態或執行階段的註冊值。類型在簽名中指定；要編寫，請使用適當的 Set 方法（如果已註冊）。

<a id="api-uo-getdead"></a>
### [UO.GetDead](ZH-TW-UO-Topic-character#uo-getdead)

[人物](ZH-TW-UO-Topic-character)

讀取目前角色/客戶端狀態或執行階段的註冊值。類型在簽名中指定；要編寫，請使用適當的 Set 方法（如果已註冊）。

<a id="api-uo-gethidden"></a>
### [UO.GetHidden](ZH-TW-UO-Topic-character-Part-2#uo-gethidden)

[人物](ZH-TW-UO-Topic-character)

讀取目前角色/客戶端狀態或執行階段的註冊值。類型在簽名中指定；要編寫，請使用適當的 Set 方法（如果已註冊）。

<a id="api-uo-getpoisoned"></a>
### [UO.GetPoisoned](ZH-TW-UO-Topic-character-Part-2#uo-getpoisoned)

[人物](ZH-TW-UO-Topic-character)

讀取目前角色/客戶端狀態或執行階段的註冊值。類型在簽名中指定；要編寫，請使用適當的 Set 方法（如果已註冊）。

<a id="api-uo-hidden"></a>
### [UO.Hidden](ZH-TW-UO-Topic-character-Part-3#uo-hidden)

[人物](ZH-TW-UO-Topic-character)

手機被隱藏，使用IsHidden。

<a id="api-uo-isalive"></a>
### [UO.IsAlive](ZH-TW-UO-Topic-character-Part-3#uo-isalive)

[人物](ZH-TW-UO-Topic-character)

讀取目前角色/客戶端狀態或執行階段的註冊值。類型在簽名中指定；要編寫，請使用適當的 Set 方法（如果已註冊）。

<a id="api-uo-isdead"></a>
### [UO.IsDead](ZH-TW-UO-Topic-character-Part-3#uo-isdead)

[人物](ZH-TW-UO-Topic-character)

手機沒電了，否則false。

<a id="api-uo-ishidden"></a>
### [UO.IsHidden](ZH-TW-UO-Topic-character-Part-3#uo-ishidden)

[人物](ZH-TW-UO-Topic-character)

行動裝置被隱藏（不可見），否則false。

<a id="api-uo-ispoisoned"></a>
### [UO.IsPoisoned](ZH-TW-UO-Topic-character-Part-3#uo-ispoisoned)

[人物](ZH-TW-UO-Topic-character)

手機中毒，否則false。

<a id="api-uo-poison"></a>
### [UO.Poison](ZH-TW-UO-Topic-character-Part-4#uo-poison)

[人物](ZH-TW-UO-Topic-character)

對毒瓶和物品施加技能中毒。

<a id="api-uo-poisoned"></a>
### [UO.Poisoned](ZH-TW-UO-Topic-character-Part-4#uo-poisoned)

[人物](ZH-TW-UO-Topic-character)

如果自己的角色目前中毒，則回傳 true ，否則回傳 false 。

<a id="api-uo-ticksdead"></a>
### [UO.TicksDead](ZH-TW-UO-Topic-character-Part-4#uo-ticksdead)

[人物](ZH-TW-UO-Topic-character)

在死亡狀態下第一次讀取時，儲存 UO.Timer 並傳回該標籤。這些只是十分之一秒，而不是從死亡那一刻算起的持續時間；沒有死亡記錄則為0。
