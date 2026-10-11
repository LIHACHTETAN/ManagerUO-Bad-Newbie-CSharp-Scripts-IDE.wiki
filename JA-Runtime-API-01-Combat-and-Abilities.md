[Українська](Runtime-API-01-Combat-and-Abilities) · [Русский](RU-Runtime-API-01-Combat-and-Abilities) · [English](EN-Runtime-API-01-Combat-and-Abilities) · [Deutsch](DE-Runtime-API-01-Combat-and-Abilities) · [Français](FR-Runtime-API-01-Combat-and-Abilities) · [Italiano](IT-Runtime-API-01-Combat-and-Abilities) · [Español](ES-Runtime-API-01-Combat-and-Abilities) · [繁體中文](ZH-TW-Runtime-API-01-Combat-and-Abilities) · [日本語](JA-Runtime-API-01-Combat-and-Abilities) · [한국어](KO-Runtime-API-01-Combat-and-Abilities)

# ランタイム API - 戦闘と能力

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

各チームは、C#-署名、パラメーター、およびいくつかの独立した例を含むカードを開きます。

<a id="api-uo-attack"></a>
### [UO.Attack](JA-UO-Topic-combat#uo-attack)

[戦闘](JA-UO-Topic-combat)

指定されたObjIDを持つ携帯電話を攻撃します。

<a id="api-uo-attacknearest"></a>
### [UO.AttackNearest](JA-UO-Topic-combat#uo-attacknearest)

[戦闘](JA-UO-Topic-combat)

悪名によってキャラクターを選択し、距離、body、maxZ、最近接、色、classMask、aliveOnly、visibleOnly を追加フィルターして、攻撃リクエストを送信します。 classMask は、装備されている機器とその優先順位のカスタム ルールを選択します。ルールは UO.SetClassMask 経由で作成されます。戻り値がゼロ以外 - 選択された serial; 0 - 適切なターゲットがありません。 1–9 引数をサポートします。

<a id="api-uo-iswarmode"></a>
### [UO.IsWarMode](JA-UO-Topic-combat#uo-iswarmode)

[戦闘](JA-UO-Topic-combat)

true、選択したキャラクターまたはクリーチャーが戦闘モードの場合。それ以外の場合は、false。

<a id="api-uo-lastattack"></a>
### [UO.LastAttack](JA-UO-Topic-combat#uo-lastattack)

[戦闘](JA-UO-Topic-combat)

キャラクターが最後に攻撃したモバイルのシリアル番号 (ID) を返します。

<a id="api-uo-setwarmode"></a>
### [UO.SetWarMode](JA-UO-Topic-combat#uo-setwarmode)

[戦闘](JA-UO-Topic-combat)

キャラクターの戦争モード (戦闘態勢) を有効または無効にします。

<a id="api-uo-warmode"></a>
### [UO.WarMode](JA-UO-Topic-combat#uo-warmode)

[戦闘](JA-UO-Topic-combat)

1 をオンにするか、0 をオフにするか、フリップ戦闘モードを切り替えます。

<a id="api-uo-wartargetid"></a>
### [UO.WarTargetID](JA-UO-Topic-combat#uo-wartargetid)

[戦闘](JA-UO-Topic-combat)

現在の戦闘ターゲット (現在攻撃されているモバイル) の serial (ID) を返します。
