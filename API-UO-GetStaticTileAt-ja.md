# UO.GetStaticTileAt

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

選択したセルの地上の単一レコードの拡張レコードを返します。

## 正確な構文

```text
UO.GetStaticTileAt(x:Any, y:Any, index:Any) -> Any
UO.GetStaticTileAt(x:Any, y:Any, map:Any, index:Any) -> Any
```

## パラメーター

- `x` — 現在ロードされているマップの X セル。ガンプ内の位置ではなく、世界座標。
- `y` — 現在ロードされているマップの Y セル。ガンプ内の位置ではなく、世界座標。
- `map` — カード番号。この引数が選択したフォームに存在しない場合は、現在のマップが使用されます。実際のクライアントは、現在ロードされているマップからタイルを読み取るだけです。
- `index` — 結果内のレコードのシリアル番号は、0 から始まる GetStaticTiles です。これは graphic や Z ではなく、また機器のレイヤーでもありません。 3 引数の形式では、index が 3 番目になります。 4 引数の形式で、3 番目は map、4 番目は index です。

## 戻り値

1 つのレコードの 11 フィールドからの Array。インデックスは 0 で始まります。

- `[0] kind` - String: "land"、"static" または "object"。
- `[1] serial` - Integer: serial 動的アイテム。 land/static の場合は、0 と同等です。
- `[2] graphic` - Integer: type グラフィックス。
- `[3] x`、`[4] y` - Integer: セルの世界座標。
- `[5] z` - Integer: ワールドベースの高さ。
- `[6] hue` - Integer: 地面 0 に近い色。
- `[7] flags` - Integer: 下位 32 フラグ ビット tiledata。
- `[8] name` - String: tiledata からの名前。
- `[9] layer` - Integer: 0 の地上近くの tiledata の機器の層。静的インデックスではありません。
- `[10] height` - Integer: tiledata からの graphic の高さ、地面 0 付近。座標 Z ではありません。

空の `[]` 配列は、エントリがない、またはアクセスできないカード/セルを意味します。 GetStaticTileAt の場合、負の/大きすぎる index も `[]` になります。インデックス オーバーフローでは、他の人のエントリは選択されません。

## 動作

- データは現在ロードされているマップを参照します。別のカードまたは到達不能なセルがあると、空の配列になります。直接タイル クエリでは、さらにマップの不一致が報告される場合があります。 GetWorldCell および GetWorldTilesArray は、そのようなメッセージを表示せずに、すぐに空の配列を返します。
- 配列インデックスは 0 で始まります。フィールドを読み取る前に、GetArrayLength を確認してください。 Z は世界の高さを意味します。 layer は tiledata の機器のプロパティであり、index はセル エントリのシリアル番号です。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. GetStaticTileAt

選択したセルの地上の単一レコードの拡張レコードを返します。データは現在ロードされているマップを参照します。別のカードまたは到達不能なセルがあると、空の配列になります。直接タイル クエリでは、さらにマップの不一致が報告される場合があります。 GetWorldCell および GetWorldTilesArray は、そのようなメッセージを表示せずに、すぐに空の配列を返します。配列インデックスは 0 で始まります。フィールドを読み取る前に、GetArrayLength を確認してください。 Z は世界の高さを意味します。 layer は tiledata からの機器のプロパティであり、index はセル エントリのシリアル番号です。

```csharp
public InjectionValue GetStaticTileAt(InjectionValue x, InjectionValue y, InjectionValue index)
            => GetStaticTileAt(x, y, new InjectionValue(bridge.WorldNumber), index);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `GetStaticTileAt`.

#### 2. GetStaticTileAt

`GetStaticTileAt` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。この段階で、`GetStaticTiles` が呼び出されます。

```csharp
public InjectionValue GetStaticTileAt(InjectionValue x, InjectionValue y, InjectionValue map, InjectionValue index)
        {
            int cellX = NumberConversions.ToInt(x);
            int cellY = NumberConversions.ToInt(y);
            int[] statics = bridge.GetStaticTiles(cellX, cellY, NumberConversions.ToInt(map)) ?? Array.Empty<int>();
            int tileIndex = NumberConversions.ToInt(index);
            if (tileIndex < 0 || tileIndex >= statics.Length / 3)
                return new InjectionValue(Array.Empty<InjectionValue>());
            int offset = tileIndex * 3;
            return offset + 2 < statics.Length
                ? BuildWorldTileRecord("static", 0, statics[offset], cellX, cellY, statics[offset + 1], statics[offset + 2], 1)
                : new InjectionValue(Array.Empty<InjectionValue>());
        }
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `GetStaticTileAt`.

#### 3. GetStaticTiles

`GetStaticTiles` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public int[] GetStaticTiles(int x, int y, int map) => Invoke(() =>
        {
            if (_world.Map == null || map != _world.MapIndex)
            {
                Error($"UO.GetStaticTiles: map {map} is not the currently loaded map {_world.MapIndex}");
                return Array.Empty<int>();
            }
            var result = new List<int>();
            for (GameObject tile = _world.Map.GetTile(x, y); tile != null; tile = tile.TNext)
            {
                if (tile is Static or Multi or Item)
                {
                    result.Add(tile.Graphic);
                    result.Add(tile.Z);
                    result.Add(tile.Hue);
                }
            }
            return result.ToArray();
        });
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetStaticTiles`.

外部コマンドの結果: 1 つのレコードの 11 フィールドからの Array。インデックスは 0 で始まります。

- `[0] kind` - String: "land"、"static" または "object"。
- `[1] serial` - Integer: serial 動的アイテム。 land/static の場合は、0 と同等です。
- `[2] graphic` - Integer: type グラフィックス。
- `[3] x`、`[4] y` - Integer: セルの世界座標。
- `[5] z` - Integer: ワールドベースの高さ。
- `[6] hue` - Integer: 地面 0 に近い色。
- `[7] flags` - Integer: 下位 32 フラグ ビット tiledata。
- `[8] name` - String: tiledata からの名前。
- `[9] layer` - Integer: 0 の地上近くの tiledata の機器の層。静的インデックスではありません。
- `[10] height` - Integer: tiledata からの graphic の高さ、地面 0 付近。座標 Z ではありません。

空の `[]` 配列は、エントリがない、またはアクセスできないカード/セルを意味します。 GetStaticTileAt の場合、負の/大きすぎる index も `[]` になります。インデックス オーバーフローでは、他の人のエントリは選択されません。


## 使用例

### type、Z、レイヤーを個別に読み取る

```vb
# type、Z、レイヤーを個別に読み取る
#
# 選択したセルの地上の単一レコードの拡張レコードを返します。
#
# 1 つのレコードの 11 フィールドからの Array。インデックスは 0 で始まります。
#
# - `[0] kind` - String: "land"、"static" または "object"。
# - `[1] serial` - Integer: serial 動的アイテム。 land/static の場合は、0 と同等です。
# - `[2] graphic` - Integer: type グラフィックス。
# - `[3] x`、`[4] y` - Integer: セルの世界座標。
# - `[5] z` - Integer: ワールドベースの高さ。
# - `[6] hue` - Integer: 地面 0 に近い色。
# - `[7] flags` - Integer: 下位 32 フラグ ビット tiledata。
# - `[8] name` - String: tiledata からの名前。
# - `[9] layer` - Integer: 0 の地上近くの tiledata の機器の層。静的インデックスではありません。
# - `[10] height` - Integer: tiledata からの graphic の高さ、地面 0 付近。座標 Z ではありません。
#
# 空の `[]` 配列は、エントリがない、またはアクセスできないカード/セルを意味します。 GetStaticTileAt の場合、負の/大きすぎる index も `[]`
# になります。インデックス オーバーフローでは、他の人のエントリは選択されません。

SUB Main()
    # x/y — 文字の位置。カードが下げられ、自動的に選択されます。 GetStaticTileAt の場合、index=0 は最初のエントリを意味します。
    # フィールド [2]、[5]、[9] は異なる意味を持ちます。 11 の長さをチェックした後、すべて読み取り専用になります。

    # x/y — 文字の位置。カードが下げられ、自動的に選択されます。 GetStaticTileAt の場合、index=0 は最初のエントリを意味します。
    VAR tile = UO.GetStaticTileAt(UO.GetX(), UO.GetY(), 0)
    IF GetArrayLength(tile) = 11 THEN
        UO.Print('Type: ' + CStr(tile[2]))
        UO.Print('World Z: ' + CStr(tile[5]))
        UO.Print('Equipment layer: ' + CStr(tile[9]))
    ELSE
        UO.Print('Tile is unavailable')
    END IF
END SUB
```

**パラメーターと実行の説明:**

- x/y — 文字の位置。カードが下げられ、自動的に選択されます。 GetStaticTileAt の場合、index=0 は最初のエントリを意味します。
- フィールド [2]、[5]、[9] は異なる意味を持ちます。 11 の長さをチェックした後、すべて読み取り専用になります。

### 名前と身長を取得 graphic

```vb
# 名前と身長を取得 graphic
#
# 選択したセルの地上の単一レコードの拡張レコードを返します。
#
# 1 つのレコードの 11 フィールドからの Array。インデックスは 0 で始まります。
#
# - `[0] kind` - String: "land"、"static" または "object"。
# - `[1] serial` - Integer: serial 動的アイテム。 land/static の場合は、0 と同等です。
# - `[2] graphic` - Integer: type グラフィックス。
# - `[3] x`、`[4] y` - Integer: セルの世界座標。
# - `[5] z` - Integer: ワールドベースの高さ。
# - `[6] hue` - Integer: 地面 0 に近い色。
# - `[7] flags` - Integer: 下位 32 フラグ ビット tiledata。
# - `[8] name` - String: tiledata からの名前。
# - `[9] layer` - Integer: 0 の地上近くの tiledata の機器の層。静的インデックスではありません。
# - `[10] height` - Integer: tiledata からの graphic の高さ、地面 0 付近。座標 Z ではありません。
#
# 空の `[]` 配列は、エントリがない、またはアクセスできないカード/セルを意味します。 GetStaticTileAt の場合、負の/大きすぎる index も `[]`
# になります。インデックス オーバーフローでは、他の人のエントリは選択されません。

SUB Main()
    # 同じ座標が使用されます。 GetStaticTileAt は index=0 と読み取られます。
    # tile[8] は名前文字列、tile[10] は Z ベースではなく、tiledata からの高さの寸法です。

    # 同じ座標が使用されます。 GetStaticTileAt は index=0 と読み取られます。
    VAR tile = UO.GetStaticTileAt(UO.GetX(), UO.GetY(), 0)
    IF GetArrayLength(tile) = 11 THEN
        UO.Print(tile[8])
        UO.Print('Graphic height: ' + CStr(tile[10]))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 同じ座標が使用されます。 GetStaticTileAt は index=0 と読み取られます。
- tile[8] は名前文字列、tile[10] は Z ベースではなく、tiledata からの高さの寸法です。

### type と座標を使用してターゲットを準備します

```vb
# type と座標を使用してターゲットを準備します
#
# 選択したセルの地上の単一レコードの拡張レコードを返します。
#
# 1 つのレコードの 11 フィールドからの Array。インデックスは 0 で始まります。
#
# - `[0] kind` - String: "land"、"static" または "object"。
# - `[1] serial` - Integer: serial 動的アイテム。 land/static の場合は、0 と同等です。
# - `[2] graphic` - Integer: type グラフィックス。
# - `[3] x`、`[4] y` - Integer: セルの世界座標。
# - `[5] z` - Integer: ワールドベースの高さ。
# - `[6] hue` - Integer: 地面 0 に近い色。
# - `[7] flags` - Integer: 下位 32 フラグ ビット tiledata。
# - `[8] name` - String: tiledata からの名前。
# - `[9] layer` - Integer: 0 の地上近くの tiledata の機器の層。静的インデックスではありません。
# - `[10] height` - Integer: tiledata からの graphic の高さ、地面 0 付近。座標 Z ではありません。
#
# 空の `[]` 配列は、エントリがない、またはアクセスできないカード/セルを意味します。 GetStaticTileAt の場合、負の/大きすぎる index も `[]`
# になります。インデックス オーバーフローでは、他の人のエントリは選択されません。

SUB Main()
    # WaitTargetTile は、フィールド 2…5 から graphic、x、y、z を受け取ります。
    # これは次の target への単なる準備です。この例では、ツールや呪文はトリガーされません。静的値の serial=0 を項目の ID として渡すことはできません。

    # WaitTargetTile は、フィールド 2…5 から graphic、x、y、z を受け取ります。
    VAR tile = UO.GetStaticTileAt(UO.GetX(), UO.GetY(), 0)
    IF GetArrayLength(tile) = 11 THEN
        UO.WaitTargetTile(tile[2], tile[3], tile[4], tile[5])
    END IF
END SUB
```

**パラメーターと実行の説明:**

- WaitTargetTile は、フィールド 2…5 から graphic、x、y、z を受け取ります。
- これは次の target への単なる準備です。この例では、ツールや呪文はトリガーされません。静的値の serial=0 を項目の ID として渡すことはできません。

---

[ru](API-UO-GetStaticTileAt) · [en](API-UO-GetStaticTileAt-en) · [uk](API-UO-GetStaticTileAt-uk) · [de](API-UO-GetStaticTileAt-de) · [fr](API-UO-GetStaticTileAt-fr) · [it](API-UO-GetStaticTileAt-it) · [es](API-UO-GetStaticTileAt-es) · [zh-tw](API-UO-GetStaticTileAt-zh-tw) · [ja](API-UO-GetStaticTileAt-ja) · [ko](API-UO-GetStaticTileAt-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
