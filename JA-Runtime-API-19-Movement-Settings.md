[Українська](Runtime-API-19-Movement-Settings) · [Русский](RU-Runtime-API-19-Movement-Settings) · [English](EN-Runtime-API-19-Movement-Settings) · [Deutsch](DE-Runtime-API-19-Movement-Settings) · [Français](FR-Runtime-API-19-Movement-Settings) · [Italiano](IT-Runtime-API-19-Movement-Settings) · [Español](ES-Runtime-API-19-Movement-Settings) · [繁體中文](ZH-TW-Runtime-API-19-Movement-Settings) · [日本語](JA-Runtime-API-19-Movement-Settings) · [한국어](KO-Runtime-API-19-Movement-Settings)

# ランタイム API — モーション設定

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

各チームは、C#-署名、パラメーター、およびいくつかの独立した例を含むカードを開きます。



<!-- PATHFINDING-INITIAL-SETTINGS -->
### 経路探索の初期設定

新しいスクリプト実行コンテキストでは、`UO.moveHeuristicMult()` は `120`、`UO.moveTurnCost()` は `14` です。スクリプトで明示的に設定した値は、その後の移動コマンドでも保持されます。倍率 `100` は対角線を考慮した通常の距離推定を使います。大きい倍率は一般に探索を速めますが、最短経路を保証しません。小さい値では計算時間が大きく増える場合があります。旋回コスト `0` は方向変更への追加ペナルティを無効にします。これらは経路探索の設定であり、キャラクターの速度や `UO.LimitMove` の距離制限とは別です。

```csharp
int previousHeuristic = (int)UO.moveHeuristicMult();
int previousTurnCost = (int)UO.moveTurnCost();
try
{
    UO.moveHeuristicMult(120);
    UO.moveTurnCost(14);
    UO.Print($"Heuristic: {UO.moveHeuristicMult()}, turn cost: {UO.moveTurnCost()}");
}
finally
{
    UO.moveHeuristicMult(previousHeuristic);
    UO.moveTurnCost(previousTurnCost);
}
```
<!-- /PATHFINDING-INITIAL-SETTINGS -->

<a id="api-uo-movecheckstamina"></a>
### [UO.moveCheckStamina](JA-UO-Topic-movement-Part-2#uo-movecheckstamina)

[移動](JA-UO-Topic-movement)

移動コマンドの最小スタミナ。


<a id="api-uo-moveopendoor"></a>
### [UO.moveOpenDoor](JA-UO-Topic-movement-Part-2#uo-moveopendoor)

[移動](JA-UO-Topic-movement)

進行方向のドアを開けようとします。


<a id="api-uo-movethroughcorner"></a>
### [UO.moveThroughCorner](JA-UO-Topic-movement-Part-2#uo-movethroughcorner)

[移動](JA-UO-Topic-movement)

片側のセルがブロックされた場合のセル間の対角線の解像度。


<a id="api-uo-movethroughnpc"></a>
### [UO.moveThroughNPC](JA-UO-Topic-movement-Part-2#uo-movethroughnpc)

[移動](JA-UO-Topic-movement)

文字を通過する試みを許可します。


<a id="api-uo-setwalkmounttimer"></a>
### [UO.SetWalkMountTimer](JA-UO-Topic-movement-Part-2#uo-setwalkmounttimer)

[移動](JA-UO-Topic-movement)

馬上で歩くときの歩幅を設定します。意図的に速度を落としたり、標準速度に戻したりする場合に使用します。このコマンドでは、標準テンポを超えて動きを速くすることはできません。


<a id="api-uo-setwalkunmounttimer"></a>
### [UO.SetWalkUnmountTimer](JA-UO-Topic-movement-Part-2#uo-setwalkunmounttimer)

[移動](JA-UO-Topic-movement)

歩行ステップ間隔を設定します。意図的に速度を落としたり、標準速度に戻したりする場合に使用します。このコマンドでは、標準テンポを超えて動きを速くすることはできません。
