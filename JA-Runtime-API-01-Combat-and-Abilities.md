[Українська](Runtime-API-01-Combat-and-Abilities) · [Русский](RU-Runtime-API-01-Combat-and-Abilities) · [English](EN-Runtime-API-01-Combat-and-Abilities) · [Deutsch](DE-Runtime-API-01-Combat-and-Abilities) · [Français](FR-Runtime-API-01-Combat-and-Abilities) · [Italiano](IT-Runtime-API-01-Combat-and-Abilities) · [Español](ES-Runtime-API-01-Combat-and-Abilities) · [繁體中文](ZH-TW-Runtime-API-01-Combat-and-Abilities) · [日本語](JA-Runtime-API-01-Combat-and-Abilities) · [한국어](KO-Runtime-API-01-Combat-and-Abilities)

# ランタイム API - 戦闘と能力

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

各チームは、C#-署名、パラメーター、およびいくつかの独立した例を含むカードを開きます。

<a id="api-uo-attack"></a>
### [UO.Attack](JA-UO-Topic-combat#uo-attack)

[戦闘](JA-UO-Topic-combat)

攻撃リクエストを特定の serial に送信します。ターゲットがユーザーによってすでに選択されているか、別のチームによって見つかっている場合に適しています。ここでは、服装/距離による独立した検索はありません。


<a id="api-uo-attacknearest"></a>
### [UO.AttackNearest](JA-UO-Topic-combat#uo-attacknearest)

[戦闘](JA-UO-Topic-combat)

適切な戦闘ターゲットを 1 つ選択し、それを攻撃ハンドラーに渡します。フィルターは受け入れられる文字を制限します。カスタム classMask は、装備とクラスの優先順位、クラス内の最も近い選択肢を設定します。


<a id="api-uo-iswarmode"></a>
### [UO.IsWarMode](JA-UO-Topic-combat#uo-iswarmode)

[戦闘](JA-UO-Topic-combat)

戦闘態勢mobileを確認します。


<a id="api-uo-lastattack"></a>
### [UO.LastAttack](JA-UO-Topic-combat#uo-lastattack)

[戦闘](JA-UO-Topic-combat)

最後の攻撃ターゲットのserialを読み取ります。


<a id="api-uo-setwarmode"></a>
### [UO.SetWarMode](JA-UO-Topic-combat#uo-setwarmode)

[戦闘](JA-UO-Topic-combat)

キャラクターの戦闘モードまたは平和モードを要求します。


<a id="api-uo-warmode"></a>
### [UO.WarMode](JA-UO-Topic-combat#uo-warmode)

[戦闘](JA-UO-Topic-combat)

キャラクターの戦闘モードを読み取るかクエリします。


<a id="api-uo-wartargetid"></a>
### [UO.WarTargetID](JA-UO-Topic-combat#uo-wartargetid)

[戦闘](JA-UO-Topic-combat)

最後の攻撃ターゲットのserialを読み取ります。
