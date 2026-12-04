[Українська](API-UO-FollowAccuracyZ) · [Русский](RU-API-UO-FollowAccuracyZ) · [English](EN-API-UO-FollowAccuracyZ) · [Deutsch](DE-API-UO-FollowAccuracyZ) · [Français](FR-API-UO-FollowAccuracyZ) · [Italiano](IT-API-UO-FollowAccuracyZ) · [Español](ES-API-UO-FollowAccuracyZ) · [繁體中文](ZH-TW-API-UO-FollowAccuracyZ) · [日本語](JA-API-UO-FollowAccuracyZ) · [한국어](KO-API-UO-FollowAccuracyZ)

# UO.FollowAccuracyZ

[UO API](JA-Runtime-API-Alphabetical-Index) · [UO.Follow](JA-UO-Topic-movement#uo-follow)

キャラクターや NPC の ID を指定した `Follow` で許容する最大 Z 高度差を取得または設定します。

V65.0.6 から利用できます。

```csharp
int UO.FollowAccuracyZ();
int UO.FollowAccuracyZ(int accuracyZ);
```

## 引数

- `accuracyZ` — `0` から `255` までの整数。`0` は同じ高さを要求します。既定値は `16` です。

## 戻り値

引数なしでは現在値を取得します。引数を渡した場合は設定後の値を返します。

## 動作

同じスクリプト実行内で、その後に ID を指定して開始する `Follow` に適用されます。実行中の経路は開始時の値を保持します。座標指定の `Follow` では、数値の Z は正確な高さを指定し、`"all"` は到達可能な高さを許容します。`distance` は引き続き X/Y の許容範囲を指定します。

新しい許容差を現在の対象に適用するには、値を設定してから同じ ID で `UO.Follow(serial, distance, running)` を一度呼び出します。`0` から `255` の範囲外の値を指定するとスクリプトエラーになり、以前の許容差が維持されます。

## 例

```csharp
// Read and temporarily set the maximum Z difference for Follow by ID.
int savedAccuracyZ = UO.FollowAccuracyZ();
try
{
    UO.Print($"FollowAccuracyZ = {UO.FollowAccuracyZ(5)}");
}
finally
{
    UO.FollowAccuracyZ(savedAccuracyZ);
}
```

Z の許容差を 5 にして `Follow` を開始するには、先に追従するキャラクターまたは NPC を選択します。

```csharp
int serial = UO.LastTarget();
if (serial != 0)
{
    UO.FollowAccuracyZ(5);
    UO.Print($"Follow = {UO.Follow(serial, 1, true)}");
}
```

[UO.Follow](JA-UO-Topic-movement#uo-follow) · [UO.FollowState](JA-API-UO-FollowState)
