# UO.GetLandscapeTile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

現在のカードの 1 つのセルのランドを読み取ります。

## 正確な構文

```text
UO.GetLandscapeTile(x:Any, y:Any, map:Any) -> Any
```

## パラメーター

- `x` — 現在ロードされているマップの X セル。ガンプ内の位置ではなく、世界座標。
- `y` — 現在ロードされているマップの Y セル。ガンプ内の位置ではなく、世界座標。
- `map` — カード番号。この引数が選択したフォームに存在しない場合は、現在のマップが使用されます。実際のクライアントは、現在ロードされているマップからタイルを読み取るだけです。

## 戻り値

3 つの Integer からの Array: `[0] graphic` - type 土地。 `[1] z` - 地球の世界高度。 `[2] flags` — tiledata フラグの下位 32 ビット。カード/タイルが利用できない場合、または土地がない場合は、空の配列 `[]` が返されます。これはフラットなレコードであり、3 つのタイルのリストではありません。

## 動作

- データは現在ロードされているマップを参照します。別のカードまたは到達不能なセルがあると、空の配列になります。直接タイル クエリでは、さらにマップの不一致が報告される場合があります。 GetWorldCell および GetWorldTilesArray は、そのようなメッセージを表示せずに、すぐに空の配列を返します。
- 配列インデックスは 0 で始まります。フィールドを読み取る前に、GetArrayLength を確認してください。 Z は世界の高さを意味します。 layer は tiledata の機器のプロパティであり、index はセル エントリのシリアル番号です。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. GetLandscapeTile

現在のカードの 1 つのセルのランドを読み取ります。この段階で、`GetLandscapeTile` が呼び出されます。データは現在ロードされているマップを参照します。別のカードまたは到達不能なセルがあると、空の配列になります。直接タイル クエリでは、さらにマップの不一致が報告される場合があります。 GetWorldCell および GetWorldTilesArray は、そのようなメッセージを表示せずに、すぐに空の配列を返します。配列インデックスは 0 で始まります。フィールドを読む前に、GetArrayLength を確認してください。 Z は世界の高さを意味します。 layer は tiledata からの機器のプロパティであり、index はセル エントリのシリアル番号です。

```csharp
public InjectionValue GetLandscapeTile(InjectionValue x, InjectionValue y, InjectionValue map)
            => ToArray(bridge.GetLandscapeTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map)));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `GetLandscapeTile`.

#### 2. GetLandscapeTile

`GetLandscapeTile` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public int[] GetLandscapeTile(int x, int y, int map) => Invoke(() =>
        {
            if (_world.Map == null || map != _world.MapIndex)
            {
                Error($"UO.GetLandscapeTile: map {map} is not the currently loaded map {_world.MapIndex}");
                return Array.Empty<int>();
            }
            for (GameObject tile = _world.Map.GetTile(x, y); tile != null; tile = tile.TNext)
            {
                if (tile is Land land)
                    return new[] { (int)land.Graphic, (int)land.Z, unchecked((int)(ulong)land.TileData.Flags) };
            }
            return Array.Empty<int>();
        });
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetLandscapeTile`.

外部チームの結果: Integer 3 台中 Array: `[0] graphic` - type が着地。 `[1] z` - 地球の世界高度。 `[2] flags` — tiledata フラグの下位 32 ビット。カード/タイルが利用できない場合、または土地がない場合は、空の配列 `[]` が返されます。これはフラットなレコードであり、3 つのタイルのリストではありません。


## 使用例

### キャラクターの下の地面を表示する

```vb
# キャラクターの下の地面を表示する
#
# 現在のカードの 1 つのセルのランドを読み取ります。
#
# 3 つの Integer からの Array: `[0] graphic` - type 土地。 `[1] z` - 地球の世界高度。 `[2] flags` — tiledata
# フラグの下位 32 ビット。カード/タイルが利用できない場合、または土地がない場合は、空の配列 `[]` が返されます。これはフラットなレコードであり、3
# つのタイルのリストではありません。

SUB Main()
    # x/y はキャラクターの位置から取得されます。 map=WorldNum() は現在のカードを選択します。
    # インデックス付けの前に、3 つのフィールドの存在がチェックされます。 land[0] - graphic、land[1] - Z。

    # x/y はキャラクターの位置から取得されます。 map=WorldNum() は現在のカードを選択します。
    VAR land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum())
    IF GetArrayLength(land) >= 3 THEN
        UO.Print('Graphic: ' + CStr(land[0]))
        UO.Print('Ground Z: ' + CStr(land[1]))
    ELSE
        UO.Print('Land is unavailable')
    END IF
END SUB
```

**パラメーターと実行の説明:**

- x/y はキャラクターの位置から取得されます。 map=WorldNum() は現在のカードを選択します。
- インデックス付けの前に、3 つのフィールドの存在がチェックされます。 land[0] - graphic、land[1] - Z。

### 隣接するセルの高さを比較する

```vb
# 隣接するセルの高さを比較する
#
# 現在のカードの 1 つのセルのランドを読み取ります。
#
# 3 つの Integer からの Array: `[0] graphic` - type 土地。 `[1] z` - 地球の世界高度。 `[2] flags` — tiledata
# フラグの下位 32 ビット。カード/タイルが利用できない場合、または土地がない場合は、空の配列 `[]` が返されます。これはフラットなレコードであり、3
# つのタイルのリストではありません。

SUB Main()
    # x+1 - 隣接セル、 y そして map 保存されます。
    # deltaZ は土地とキャラクターを比較します。これは合格可能性テストではありません。ブリッジと静電気は別々にカウントされます。

    # x+1 - 隣接セル、 y そして map 保存されます。
    VAR land = UO.GetLandscapeTile(UO.GetX() + 1, UO.GetY(), UO.WorldNum())
    IF GetArrayLength(land) >= 3 THEN
        VAR deltaZ = land[1] - UO.GetZ()
        UO.Print('Ground height difference: ' + CStr(deltaZ))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- x+1 - 隣接セル、 y そして map 保存されます。
- deltaZ は土地とキャラクターを比較します。これは合格可能性テストではありません。ブリッジと静電気は別々にカウントされます。

### 見つかった土地の名前を読んでください

```vb
# 見つかった土地の名前を読んでください
#
# 現在のカードの 1 つのセルのランドを読み取ります。
#
# 3 つの Integer からの Array: `[0] graphic` - type 土地。 `[1] z` - 地球の世界高度。 `[2] flags` — tiledata
# フラグの下位 32 ビット。カード/タイルが利用できない場合、または土地がない場合は、空の配列 `[]` が返されます。これはフラットなレコードであり、3
# つのタイルのリストではありません。

SUB Main()
    # group=0 は土地を選択します。 land[0] - graphic。
    # GetTileName はテキストを返しますが、GetLandscapeTile は配列を返します。

    # group=0 は土地を選択します。 land[0] - graphic。
    VAR land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum())
    IF GetArrayLength(land) >= 3 THEN
        VAR name = UO.GetTileName(0, land[0])
        UO.Print(name)
    END IF
END SUB
```

**パラメーターと実行の説明:**

- group=0 は土地を選択します。 land[0] - graphic。
- GetTileName はテキストを返しますが、GetLandscapeTile は配列を返します。

---

[ru](API-UO-GetLandscapeTile) · [en](API-UO-GetLandscapeTile-en) · [uk](API-UO-GetLandscapeTile-uk) · [de](API-UO-GetLandscapeTile-de) · [fr](API-UO-GetLandscapeTile-fr) · [it](API-UO-GetLandscapeTile-it) · [es](API-UO-GetLandscapeTile-es) · [zh-tw](API-UO-GetLandscapeTile-zh-tw) · [ja](API-UO-GetLandscapeTile-ja) · [ko](API-UO-GetLandscapeTile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
