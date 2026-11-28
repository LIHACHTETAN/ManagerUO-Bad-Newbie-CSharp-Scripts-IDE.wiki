[Українська](Runtime-API-11-Casting-Commands) · [Русский](RU-Runtime-API-11-Casting-Commands) · [English](EN-Runtime-API-11-Casting-Commands) · [Deutsch](DE-Runtime-API-11-Casting-Commands) · [Français](FR-Runtime-API-11-Casting-Commands) · [Italiano](IT-Runtime-API-11-Casting-Commands) · [Español](ES-Runtime-API-11-Casting-Commands) · [繁體中文](ZH-TW-Runtime-API-11-Casting-Commands) · [日本語](JA-Runtime-API-11-Casting-Commands) · [한국어](KO-Runtime-API-11-Casting-Commands)

# ランタイム API — キャスト コマンド

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

各チームは、C#-署名、パラメーター、およびいくつかの独立した例を含むカードを開きます。

<a id="api-uo-cast"></a>
### [UO.Cast](JA-UO-Topic-magic#uo-cast)

[魔法](JA-UO-Topic-magic)

名前で呪文の使用を要求します。パラメーターは 1 つだけです: spellName (例: UO.Cast("Heal"))。ターゲットは個別に選択されます。マウスで表示された十字線を使用するか、Cast の前に WaitTargetObject を使用します。リクエストを受け入れても、効果が成功したことは確認されません。


<a id="api-uo-castability"></a>
### [UO.CastAbility](JA-UO-Topic-magic#uo-castability)

[魔法](JA-UO-Topic-magic)

UseAbility を介して、現在の武器の現在選択されている能力を切り替えます。すでに選択されている能力を再度呼び出すと、その選択が解除されます。


<a id="api-uo-casttoobject"></a>
### [UO.CastToObject](JA-UO-Topic-magic#uo-casttoobject)

[魔法](JA-UO-Topic-magic)

待機オブジェクトのターゲットを配置し、名前または数値 ID で呪文を送信します。


<a id="api-uo-isactivespellability"></a>
### [UO.IsActiveSpellAbility](JA-UO-Topic-magic#uo-isactivespellability)

[魔法](JA-UO-Topic-magic)

サーバーが選択した能力/呪文のアクティブ状態を報告したかどうかを確認します。チャネリングされたアビリティを再アクティブ化する前に役立ちます。何もオンにせず、ターゲットをキャストしたり選択したりしません。


<a id="api-uo-ticksspell"></a>
### [UO.TicksSpell](JA-UO-Topic-magic#uo-ticksspell)

[魔法](JA-UO-Topic-magic)

保存されたマークTicksSpellを読み取ります。
