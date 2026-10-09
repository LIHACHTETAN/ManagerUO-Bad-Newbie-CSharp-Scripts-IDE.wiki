# UO.GetWorldTilesArray

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

選択したエリアの拡張地上レコード、地上レコード、およびロードされたワールド アイテムを読み取ります。

## 正確な構文

```text
UO.GetWorldTilesArray(minX:Any, minY:Any, maxX:Any, maxY:Any, map:Any) -> Any
```

## パラメーター

- `minX` — 長方形の最初の境界線 X が含まれます。 0…65535。
- `minY` — 長方形の最初の境界線 Y が含まれます。 0…65535。
- `maxX` — 2 番目に含まれる境界線 X。 2 つの X のうち小さい方/大きい方が自動的に選択されます。
- `maxY` — 2 番目に含まれる境界線 Y。 2 つの Y のうち小さい方/大きい方が自動的に選択されます。
- `map` — カード番号。この引数が選択したフォームに存在しない場合は、現在のマップが使用されます。実際のクライアントは、現在ロードされているマップからタイルを読み取るだけです。

## 戻り値

Arrayレコード。各 result[i] 要素の形式は次のとおりです。

1 つのレコードの 11 フィールドからの Array。インデックスは 0 で始まります。

- `[0] kind` - String: "land"、"static" または "object"。
- `[1] serial` - Integer: serial 動的アイテム。 land/static の場合、0 と同等です。
- `[2] graphic` - Integer: type グラフィックス。
- `[3] x`、`[4] y` - Integer: セルの世界座標。
- `[5] z` - Integer: ワールドベースの高さ。
- `[6] hue` - Integer: 地面 0 に近い色。
- `[7] flags` - Integer: 下位 32 フラグ ビット tiledata。
- `[8] name` - String: tiledata からの名前。
- `[9] layer` - Integer: 0 の地上近くの tiledata の機器の層。静的インデックスではありません。
- `[10] height` - Integer: tiledata からの高さ graphic、地面付近 0。 Zを調整していません。

GetArrayLength(result) - セルの数やルート ステップの数ではなく、レコードの数です。結果は空になる可能性があります。 1 つの x/y は、異なる Z を持つ複数のエントリを持つことができます。エントリ "object" には serial があります。エントリ "static" には適切な serial がありません。

## 動作

- データは現在ロードされているマップを参照します。別のカードまたは到達不能なセルがあると、空の配列になります。直接タイル クエリでは、さらにマップの不一致が報告される場合があります。 GetWorldCell および GetWorldTilesArray は、そのようなメッセージを表示せずに、すぐに空の配列を返します。
- 配列インデックスは 0 で始まります。フィールドを読み取る前に、GetArrayLength を確認してください。 Z は世界の高さを意味します。 layer は tiledata の機器のプロパティであり、index はセル エントリのシリアル番号です。
- 静的部分は GetStaticTiles を使用します。現在の選択には Multi/Item も含まれます。ワールド Item は、serial を持つ "object" としてさらに存在する場合があります。各エントリを一意の項目として扱わないでください。
- GetWorldTilesArray は、1 000 000 セルの領域を制限します。 0...65535/map の外側、0...255 の外側の座標を超えると、部分的な配列ではなくコマンド エラーが発生します。頻繁にポーリングを行う場合は、小さなエリアを選択してください。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. GetWorldTilesArray

選択したエリアの拡張地上レコード、地上レコード、およびロードされたワールド アイテムを読み取ります。

登録フォーム:
```text
UO.GetWorldTilesArray(minX:Any, minY:Any, maxX:Any, maxY:Any, map:Any) -> Any
```

データは現在ロードされているマップを参照します。別のカードまたは到達不能なセルがあると、空の配列になります。直接タイル クエリでは、さらにマップの不一致が報告される場合があります。 GetWorldCell および GetWorldTilesArray は、そのようなメッセージを表示せずに、すぐに空の配列を返します。

テストされたフラグメント C#:
```csharp
public InjectionValue GetWorldTilesArray(InjectionValue minX, InjectionValue minY, InjectionValue maxX, InjectionValue maxY, InjectionValue map)
        {
            int firstX = Math.Min(NumberConversions.ToInt(minX), NumberConversions.ToInt(maxX));
            int lastX = Math.Max(NumberConversions.ToInt(minX), NumberConversions.ToInt(maxX));
            int firstY = Math.Min(NumberConversions.ToInt(minY), NumberConversions.ToInt(maxY));
            int lastY = Math.Max(NumberConversions.ToInt(minY), NumberConversions.ToInt(maxY));
            int world = NumberConversions.ToInt(map);
            if (firstX < 0 || firstY < 0 || lastX > ushort.MaxValue || lastY > ushort.MaxValue
                || world < 0 || world > byte.MaxValue)
                throw new NativeSubrutineException("World tile coordinates must be 0..65535 and the map must be 0..255.");
            if (((long)lastX - firstX + 1) * ((long)lastY - firstY + 1) > 1_000_000L)
                throw new NativeSubrutineException("World tile array is limited to 1,000,000 cells per call.");
            // Live world items have no per-result map field. Never combine the
            // current world's items with a request for a different map, or scan
            // every cell only to report the same unloaded-map failure repeatedly.
            if (world != bridge.WorldNumber)
                return new InjectionValue(Array.Empty<InjectionValue>());

            var result = new List<InjectionValue>();
            for (int cellX = firstX; cellX <= lastX; cellX++)
            for (int cellY = firstY; cellY <= lastY; cellY++)
            {
                InjectionValue cell = BuildWorldCell(cellX, cellY, world, false);
                if (cell.Kind == InjectionValueKind.Array)
                    result.AddRange(cell.Array);
            }

            foreach (int serial in bridge.GetWorldItems() ?? Array.Empty<int>())
            {
                int objectX = bridge.GetX(serial);
                int objectY = bridge.GetY(serial);
                if (objectX >= firstX && objectX <= lastX && objectY >= firstY && objectY <= lastY)
                    result.Add(BuildWorldTileRecord("object", serial, bridge.GetGraphics(serial), objectX, objectY,
                        bridge.GetZ(serial), bridge.GetColor(serial), 1));
            }
            return new InjectionValue(result.ToArray());
        }
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `GetWorldTilesArray`.

#### 2. GetWorldItems

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

配列インデックスは 0 で始まります。フィールドを読み取る前に、GetArrayLength を確認してください。 Z は世界の高さを意味します。 layer は tiledata の機器のプロパティであり、index はセル エントリのシリアル番号です。

テストされたフラグメント C#:
```csharp
public int[] GetWorldItems() => Invoke(() => _world.Items.Values
            .Where(item => !item.IsDestroyed && item.OnGround)
            .Select(item => (int)item.Serial).ToArray());
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetWorldItems`.

#### 3. GetX

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

静的部分は GetStaticTiles を使用します。現在の選択には Multi/Item も含まれます。ワールド Item は、serial を持つ "object" としてさらに存在する場合があります。各エントリを一意の項目として扱わないでください。

テストされたフラグメント C#:
```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetX`.

#### 4. GetY

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

GetWorldTilesArray は、1 000 000 セルの領域を制限します。 0...65535/map の外側、または 0...255 の外側の座標を超えると、部分的な配列ではなくコマンド エラーが発生します。頻繁にポーリングを行う場合は、小さなエリアを選択してください。

テストされたフラグメント C#:
```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetY`.

#### 5. GetGraphics

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

GetWorldTilesArray は、1 000 000 セルの領域を制限します。 0...65535/map の外側、または 0...255 の外側の座標を超えると、部分的な配列ではなくコマンド エラーが発生します。頻繁にポーリングを行う場合は、小さなエリアを選択してください。

テストされたフラグメント C#:
```csharp
public int GetGraphics(int id) => WithEntity(id, e => e.Graphic);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetGraphics`.

#### 6. GetZ

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

GetWorldTilesArray は、1 000 000 セルの領域を制限します。 0...65535/map の外側、または 0...255 の外側の座標を超えると、部分的な配列ではなくコマンド エラーが発生します。頻繁にポーリングを行う場合は、小さなエリアを選択してください。

テストされたフラグメント C#:
```csharp
public int GetZ(int id) => WithEntity(id, e => e.Z);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetZ`.

#### 7. GetColor

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

GetWorldTilesArray は、1 000 000 セルの領域を制限します。 0...65535/map の外側、または 0...255 の外側の座標を超えると、部分的な配列ではなくコマンド エラーが発生します。頻繁にポーリングを行う場合は、小さなエリアを選択してください。

テストされたフラグメント C#:
```csharp
public int GetColor(int id) => WithEntity(id, e => e.Hue);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetColor`.

Arrayレコード。各 result[i] 要素の形式は次のとおりです。

1 つのレコードの 11 フィールドからの Array。インデックスは 0 で始まります。

- `[0] kind` - String: "land"、"static" または "object"。
- `[1] serial` - Integer: serial 動的アイテム。 land/static の場合、0 と同等です。
- `[2] graphic` - Integer: type グラフィックス。
- `[3] x`、`[4] y` - Integer: セルの世界座標。
- `[5] z` - Integer: ワールドベースの高さ。
- `[6] hue` - Integer: 地面 0 に近い色。
- `[7] flags` - Integer: 下位 32 フラグ ビット tiledata。
- `[8] name` - String: tiledata からの名前。
- `[9] layer` - Integer: 0 の地上近くの tiledata の機器の層。静的インデックスではありません。
- `[10] height` - Integer: tiledata からの高さ graphic、地面付近 0。 Zを調整していません。

GetArrayLength(result) - セルの数やルート ステップの数ではなく、レコードの数です。結果は空になる可能性があります。 1 つの x/y は、異なる Z を持つ複数のエントリを持つことができます。エントリ "object" には serial があります。エントリ "static" には適切な serial がありません。


## 使用例

### レコードのカウントとリスト化

```vb
# レコードのカウントとリスト化
#
# 拡張地上レコード、地上レコード、およびロードされたワールド アイテムを読み取ります。
# 選択したエリア。
#
# Array レコード。 result[i] の各要素の形式は次のとおりです。
#
# 1 つのレコードの 11 フィールドからの Array。インデックスは 0 で始まります。
#
# - `[0] kind` - String: "land"、"static"、または "object"。
# - `[1] serial` - Integer: serial 動的アイテム。 land/static の場合、0 と同じになります。
# - `[2] graphic` - Integer: type グラフィックス。
# - `[3] x`、`[4] y` - Integer: セルの世界座標。
# - `[5] z` - Integer: ワールドのベースの高さ。
# - `[6] hue` - Integer: 地面 0 に近い色。
# - `[7] flags` - Integer: tiledata フラグの下位 32 ビット。
# - `[8] name` - String: tiledata からの名前。
# - `[9] layer` - Integer: tiledata の機器の層、地上 0 の近く。静的インデックスではありません。
# - `[10] height` - Integer: tiledata からの高さ graphic、地面 0 付近。座標 Z ではありません。
#
# GetArrayLength(result) - セルの数やルート ステップの数ではなく、レコードの数です。結果
# 空いている可能性があります。 1 つの x/y には、異なる Z を持つ複数のレコードを持つことができます。エントリ "object"
# serial があります。エントリ "static" には適切な serial がありません。

SUB Main()
    # GetWorldCell は 1 つのセルを読み取ります。この例の GetWorldTilesArray は、正方形 3×3 を読み取ります。
    # 境界線も含まれていました。
    # cells[i] はネストされた配列です。 tile[0] - カテゴリ、[2] - graphic、[5] - Z。

    VAR cells = UO.GetWorldTilesArray(UO.GetX() - 1, UO.GetY() - 1, UO.GetX() + 1, UO.GetY() + 1, UO.WorldNum())
    VAR i = 0
    WHILE i < GetArrayLength(cells)
        VAR tile = cells[i]
        UO.Print(tile[0] + ': ' + CStr(tile[2]) + ', Z=' + CStr(tile[5]))
        i = i + 1
    WEND
END SUB
```

**パラメーターと実行の説明:**

- GetWorldCell は 1 つのセルを読み取ります。この例の GetWorldTilesArray は、境界線が有効になっている正方形 3×3 を読み取ります。
- cells[i] はネストされた配列です。 tile[0] - カテゴリ、[2] - graphic、[5] - Z。

### serial 項目を持つエントリのみを表示

```vb
# serial 項目を持つエントリのみを表示
#
# 拡張地上レコード、地上レコード、およびロードされたワールド アイテムを読み取ります。
# 選択したエリア。
#
# Array レコード。 result[i] の各要素の形式は次のとおりです。
#
# 1 つのレコードの 11 フィールドからの Array。インデックスは 0 で始まります。
#
# - `[0] kind` - String: "land"、"static"、または "object"。
# - `[1] serial` - Integer: serial 動的アイテム。 land/static の場合、0 と同じになります。
# - `[2] graphic` - Integer: type グラフィックス。
# - `[3] x`、`[4] y` - Integer: セルの世界座標。
# - `[5] z` - Integer: ワールドのベースの高さ。
# - `[6] hue` - Integer: 地面 0 に近い色。
# - `[7] flags` - Integer: tiledata フラグの下位 32 ビット。
# - `[8] name` - String: tiledata からの名前。
# - `[9] layer` - Integer: tiledata の機器の層、地上 0 の近く。静的インデックスではありません。
# - `[10] height` - Integer: tiledata からの高さ graphic、地面 0 付近。座標 Z ではありません。
#
# GetArrayLength(result) - セルの数やルート ステップの数ではなく、レコードの数です。結果
# 空いている可能性があります。 1 つの x/y には、異なる Z を持つ複数のレコードを持つことができます。エントリ "object"
# serial があります。エントリ "static" には適切な serial がありません。

SUB Main()
    # 領域はコンテナではなく座標によって選択されます。
    # kind="object" をチェックすると、シリアル項目が接地/静的から分離されます。 [1]にはserialが含まれます。

    VAR cells = UO.GetWorldTilesArray(UO.GetX() - 1, UO.GetY() - 1, UO.GetX() + 1, UO.GetY() + 1, UO.WorldNum())
    VAR i = 0
    WHILE i < GetArrayLength(cells)
        VAR tile = cells[i]
        IF tile[0] = 'object' THEN
            UO.Print('Object serial: ' + CStr(tile[1]))
        END IF
        i = i + 1
    WEND
END SUB
```

**パラメーターと実行の説明:**

- 領域はコンテナではなく座標によって選択されます。
- kind="object" をチェックすると、シリアル項目が接地/静的から分離されます。 [1]にはserialが含まれます。

### 文字の高さでエントリを選択

```vb
# 文字の高さでエントリを選択
#
# 拡張地上レコード、地上レコード、およびロードされたワールド アイテムを読み取ります。
# 選択したエリア。
#
# Array レコード。 result[i] の各要素の形式は次のとおりです。
#
# 1 つのレコードの 11 フィールドからの Array。インデックスは 0 で始まります。
#
# - `[0] kind` - String: "land"、"static"、または "object"。
# - `[1] serial` - Integer: serial 動的アイテム。 land/static の場合、0 と同じになります。
# - `[2] graphic` - Integer: type グラフィックス。
# - `[3] x`、`[4] y` - Integer: セルの世界座標。
# - `[5] z` - Integer: ワールドのベースの高さ。
# - `[6] hue` - Integer: 地面 0 に近い色。
# - `[7] flags` - Integer: tiledata フラグの下位 32 ビット。
# - `[8] name` - String: tiledata からの名前。
# - `[9] layer` - Integer: tiledata の機器の層、地上 0 の近く。静的インデックスではありません。
# - `[10] height` - Integer: tiledata からの高さ graphic、地面 0 付近。座標 Z ではありません。
#
# GetArrayLength(result) - セルの数やルート ステップの数ではなく、レコードの数です。結果
# 空いている可能性があります。 1 つの x/y には、異なる Z を持つ複数のレコードを持つことができます。エントリ "object"
# serial があります。エントリ "static" には適切な serial がありません。

SUB Main()
    # tile[5] と GetZ() は、同じワールド高さ単位で比較されます。
    # Z の等価性はベースをフィルタリングしますが、フロア全体が通過可能または一致することを意味するものではありません。

    VAR cells = UO.GetWorldTilesArray(UO.GetX() - 1, UO.GetY() - 1, UO.GetX() + 1, UO.GetY() + 1, UO.WorldNum())
    VAR i = 0
    WHILE i < GetArrayLength(cells)
        VAR tile = cells[i]
        IF tile[5] = UO.GetZ() THEN
            UO.Print(tile[8])
        END IF
        i = i + 1
    WEND
END SUB
```

**パラメーターと実行の説明:**

- tile[5] と GetZ() は、同じワールド高さ単位で比較されます。
- Z の等価性はベースをフィルタリングしますが、フロア全体が通過可能または一致することを意味するものではありません。

---

[ru](API-UO-GetWorldTilesArray) · [en](API-UO-GetWorldTilesArray-en) · [uk](API-UO-GetWorldTilesArray-uk) · [de](API-UO-GetWorldTilesArray-de) · [fr](API-UO-GetWorldTilesArray-fr) · [it](API-UO-GetWorldTilesArray-it) · [es](API-UO-GetWorldTilesArray-es) · [zh-tw](API-UO-GetWorldTilesArray-zh-tw) · [ja](API-UO-GetWorldTilesArray-ja) · [ko](API-UO-GetWorldTilesArray-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
