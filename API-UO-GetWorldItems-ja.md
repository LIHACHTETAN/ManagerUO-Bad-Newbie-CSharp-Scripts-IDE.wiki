# UO.GetWorldItems

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

ワールド アイテムまたは選択したコンテナの配列 ID を返します。

## 正確な構文

```text
UO.GetWorldItems() -> Any
UO.GetWorldItems(type:Any) -> Any
UO.GetWorldItems(type:Any, color:Any) -> Any
UO.GetWorldItems(type:Any, color:Any, distance:Any) -> Any
UO.GetWorldItems(type:Any, color:Any, distance:Any, container:Any) -> Any
UO.GetWorldItems(type:Any, color:Any, distance:Any, container:Any, nearest:Any) -> Any
UO.GetWorldItems(type:Any, color:Any, distance:Any, container:Any, nearest:Any, maxZ:Any) -> Any
```

## パラメーター

- `type` — フィルターされたフォームの最初の引数: graphic/type、-1 または 0xFFFF - 任意。これはserialではありません。すべての引数を指定しない場合は、フィルタリングのない別のフォームが使用されます。
- `color` — Hue;デフォルトの-1、任意の色。 0xFFFF は、任意の hue も受け入れます。
- `distance` — X/Y に従ったセルの半径。負の値または不在の場合は、FindDistance を使用します。 0 は同じセルを意味します。コンテナの場合、内部の X/Y ではなく、コンテナまでの距離がチェックされます。
- `container` — デフォルトは地球です。 ground、数値 0/1 およびその文字列 - グランド。 backpack、my、および数値 -1 はバックパックの直接の内容です。 Serial/hex-コンテナの文字列/エイリアス - その直接の内容。 self は、親が文字である項目を選択します。未知の名前と行方不明のバックパックは、土地ではなく空の配列を与えます。
- `nearest` — デフォルトはFALSEです。 TRUE は距離で並べ替え、次に数値 serial で並べ替えます。 1 つのコンテナーの場合、すべての結果の距離は同じです。
- `maxZ` — selfに対する許容高低差。負の値または不在の場合は、FindVertical を使用します。 0 には同じ高さが必要です。コンテナでは、コンテナ自体の高さが考慮されます。

## 戻り値

Array<Integer> - type、座標、または Amount ではなく、serial/ID アイテム。一致しない空の Array。 GetWorldItems() は、Ignore/range/height を指定せずに、コンテナーの外にロードされたすべてのアイテムを返します。 GetWorldItems(type,...) は、リストされているフィルターと Ignore を使用します。 NPC/選手はどのフォームにも含まれません。

## 動作

- クライアントによって既にダウンロードされているデータが読み込まれます。このコマンドは、コンテナを開いたり、アイテムを移動したり、サーバー全体からオブジェクトをダウンロードしたりしません。
- Array は、0 のインデックスを持つ配列です。 VARに保存し、アクセスする前にGetArrayLengthを確認してください。スナップショットを作成した後、要素が世界から消える場合があります。アクションを実行する前に、Exists(serial) を確認してください。
- FindItem/FindCount/GetFoundItems の画像は変わりません。チームは容器を開けたり、封入された袋を調べたりすることはありません。
- 制限を無効にするには、-1 だけでは不十分です。これは、無限の半径ではなく、現在の設定の選択です。希望する非負の distance/maxZ を指定するか、読み込まれたすべての土地アイテムに対して引数なしの形式を使用します。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

ワールド アイテムまたは選択したコンテナの配列 ID を返します。

登録フォーム:
```text
UO.GetWorldItems() -> Any
UO.GetWorldItems(type:Any) -> Any
UO.GetWorldItems(type:Any, color:Any) -> Any
UO.GetWorldItems(type:Any, color:Any, distance:Any) -> Any
UO.GetWorldItems(type:Any, color:Any, distance:Any, container:Any) -> Any
UO.GetWorldItems(type:Any, color:Any, distance:Any, container:Any, nearest:Any) -> Any
UO.GetWorldItems(type:Any, color:Any, distance:Any, container:Any, nearest:Any, maxZ:Any) -> Any
```

クライアントによって既にダウンロードされているデータが読み込まれます。このコマンドは、コンテナを開いたり、アイテムを移動したり、サーバー全体からオブジェクトをダウンロードしたりしません。

テストされたフラグメント C#:
```csharp
case "getworlditems":
                    return new InjectionValue(bridge.GetWorldItems().Select(serial => new InjectionValue(serial)).ToArray());
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. RegisterCompactSearchApi

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

Array は、0 のインデックスを持つ配列です。 VARに保存し、アクセスする前にGetArrayLengthを確認してください。スナップショットを作成した後、要素が世界から消える場合があります。アクションを実行する前に、Exists(serial) を確認してください。

テストされたフラグメント C#:
```csharp
                string[] names = { "type", "color", "distance", "container", "nearest", "maxZ" };
                targetMetadata.Add(new NativeSubrutineDefinition("UO.GetWorldItems", capturedArity,
                    values => CompactGetWorldItems(values), names.Take(capturedArity).ToArray(), null));
            }

```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `RegisterCompactSearchApi`.

#### 3. GetWorldItems

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

FindItem/FindCount/GetFoundItems の画像は変わりません。チームは容器を開けたり、封入された袋を調べたりすることはありません。

テストされたフラグメント C#:
```csharp
public int[] GetWorldItems() => Invoke(() => _world.Items.Values
            .Where(item => !item.IsDestroyed && item.OnGround)
            .Select(item => (int)item.Serial).ToArray());
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetWorldItems`.

#### 4. GetFindVertical

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

制限を無効にするには、-1 だけでは不十分です。これは、無限の半径ではなく、現在の設定の選択です。希望する非負の distance/maxZ を指定するか、読み込まれたすべての土地アイテムに対して引数なしの形式を使用します。

テストされたフラグメント C#:
```csharp
public int GetFindVertical() => State.FindVertical;
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetFindVertical`.

Array<Integer> - type、座標、または Amount ではなく、serial/ID アイテム。一致しない空の Array。 GetWorldItems() は、Ignore/range/height を指定せずに、コンテナーの外にロードされたすべてのアイテムを返します。 GetWorldItems(type,...) は、リストされているフィルターと Ignore を使用します。 NPC/選手はどのフォームにも含まれません。


## 使用例

### ロードされたすべての土地アイテムを数える

```vb
# ロードされたすべての土地アイテムを数える
#
# ワールド アイテムまたは選択したコンテナの配列 ID を返します。
#
# Array<Integer> - type、座標、または Amount ではなく、serial/ID アイテム。空のArrayなし
# 偶然。 GetWorldItems() はコンテナの外にロードされたすべてのアイテムを返します。
# Ignore/範囲/高度; GetWorldItems(type,...) は、リストされたフィルターと Ignore を使用します。
# NPC/選手はどのフォームにも含まれません。

SUB Main()
    # パラメーターなし: フィルターのない特別なフォーム。
    # 結果は、すべてのマップまたはサーバー アイテムを意味するわけではありません。 Ignore はここでは適用されません。

    VAR items = UO.GetWorldItems()
    UO.Print(STR(GetArrayLength(items)))
END SUB
```

**パラメーターと実行の説明:**

- パラメーターなし: フィルターのない特別なフォーム。
- 結果は、すべてのマップまたはサーバー アイテムを意味するわけではありません。 Ignore はここでは適用されません。

### 目的のタイプと色の最も近いスタックを見つけます

```vb
# 目的のタイプと色の最も近いスタックを見つけます
#
# ワールド アイテムまたは選択したコンテナの配列 ID を返します。
#
# Array<Integer> - type、座標、または Amount ではなく、serial/ID アイテム。空のArrayなし
# 偶然。 GetWorldItems() はコンテナの外にロードされたすべてのアイテムを返します。
# Ignore/範囲/高度; GetWorldItems(type,...) は、リストされたフィルターと Ignore を使用します。
# NPC/選手はどのフォームにも含まれません。

SUB Main()
    # type=0x0EED - ゴールド、color=-1 - 任意。 distance=5、container=ground、nearest=TRUE、maxZ=3。
    # 最初のエントリは、最もよく一致する無視できない項目です。距離が壁をチェックしない、または
    # 転送の可用性。

    VAR items = UO.GetWorldItems(0x0EED, -1, 5, 'ground', TRUE, 3)
    IF GetArrayLength(items) > 0 THEN
        VAR item = items[0]
        IF UO.Exists(item) THEN
            UO.Print('Nearest ID: 0x' + Hex(item))
        END IF
    END IF
END SUB
```

**パラメーターと実行の説明:**

- type=0x0EED - ゴールド、color=-1 - 任意。 distance=5、container=ground、nearest=TRUE、maxZ=3。
- 最初のエントリは、最もよく一致する無視できない項目です。距離によって壁が確認されたり、アクセシビリティが確保されたりすることはありません。

### バックパックの直接の内容を計算する

```vb
# バックパックの直接の内容を計算する
#
# ワールド アイテムまたは選択したコンテナの配列 ID を返します。
#
# Array<Integer> - type、座標、または Amount ではなく、serial/ID アイテム。空のArrayなし
# 偶然。 GetWorldItems() はコンテナの外にロードされたすべてのアイテムを返します。
# Ignore/範囲/高度; GetWorldItems(type,...) は、リストされたフィルターと Ignore を使用します。
# NPC/選手はどのフォームにも含まれません。

SUB Main()
    # 任意の type/color。 myはバックパックを選びます。距離 20 と差 Z 255 はコンテナを指します。
    # FALSE は元の順序を保持します。
    # スタック内の直線やネストされたバッグの内容ではなく、直線 items がカウントされます。バックパックなしで
    # 空の Array を返します。

    VAR items = UO.GetWorldItems(-1, -1, 20, 'my', FALSE, 255)
    UO.Print(STR(GetArrayLength(items)))
END SUB
```

**パラメーターと実行の説明:**

- 任意の type/color。 myはバックパックを選びます。距離 20 と差 Z 255 はコンテナを指します。 FALSE は元の順序を維持します。
- スタック内の直線やネストされたバッグの内容ではなく、直線 items がカウントされます。バックパックがなければ、空の Array が返却されます。

---

[ru](API-UO-GetWorldItems) · [en](API-UO-GetWorldItems-en) · [uk](API-UO-GetWorldItems-uk) · [de](API-UO-GetWorldItems-de) · [fr](API-UO-GetWorldItems-fr) · [it](API-UO-GetWorldItems-it) · [es](API-UO-GetWorldItems-es) · [zh-tw](API-UO-GetWorldItems-zh-tw) · [ja](API-UO-GetWorldItems-ja) · [ko](API-UO-GetWorldItems-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
