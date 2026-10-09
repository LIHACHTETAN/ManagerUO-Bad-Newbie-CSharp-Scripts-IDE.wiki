# UO.GetWorldCell

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

選択したエリアの拡張地上レコード、地上レコード、およびロードされたワールド アイテムを読み取ります。

## 正確な構文

```text
UO.GetWorldCell(x:Any, y:Any) -> Any
UO.GetWorldCell(x:Any, y:Any, map:Any) -> Any
```

## パラメーター

- `x` — 現在ロードされているマップの X セル。ガンプ内の位置ではなく、世界座標。
- `y` — 現在ロードされているマップの Y セル。ガンプ内の位置ではなく、世界座標。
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

#### 1. GetWorldCell

選択したエリアの拡張地上レコード、地上レコード、およびロードされたワールド アイテムを読み取ります。

登録フォーム:
```text
UO.GetWorldCell(x:Any, y:Any) -> Any
UO.GetWorldCell(x:Any, y:Any, map:Any) -> Any
```

データは現在ロードされているマップを参照します。別のカードまたは到達不能なセルがあると、空の配列になります。直接タイル クエリでは、さらにマップの不一致が報告される場合があります。 GetWorldCell および GetWorldTilesArray は、そのようなメッセージを表示せずに、すぐに空の配列を返します。

テストされたフラグメント C#:
```csharp
public InjectionValue GetWorldCell(InjectionValue x, InjectionValue y)
            => GetWorldCell(x, y, new InjectionValue(bridge.WorldNumber));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `GetWorldCell`.

#### 2. GetWorldCell

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

配列インデックスは 0 で始まります。フィールドを読み取る前に、GetArrayLength を確認してください。 Z は世界の高さを意味します。 layer は tiledata の機器のプロパティであり、index はセル エントリのシリアル番号です。

テストされたフラグメント C#:
```csharp
public InjectionValue GetWorldCell(InjectionValue x, InjectionValue y, InjectionValue map)
            => BuildWorldCell(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map), true);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `GetWorldCell`.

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

    VAR cells = UO.GetWorldCell(UO.GetX(), UO.GetY())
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

    VAR cells = UO.GetWorldCell(UO.GetX(), UO.GetY())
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

    VAR cells = UO.GetWorldCell(UO.GetX(), UO.GetY())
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

[ru](API-UO-GetWorldCell) · [en](API-UO-GetWorldCell-en) · [uk](API-UO-GetWorldCell-uk) · [de](API-UO-GetWorldCell-de) · [fr](API-UO-GetWorldCell-fr) · [it](API-UO-GetWorldCell-it) · [es](API-UO-GetWorldCell-es) · [zh-tw](API-UO-GetWorldCell-zh-tw) · [ja](API-UO-GetWorldCell-ja) · [ko](API-UO-GetWorldCell-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
