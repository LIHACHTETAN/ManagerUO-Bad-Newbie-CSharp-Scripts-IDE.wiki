# UO.GetContent

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

コンテナまたは地上に積まれているアイテムの内容を直接読み取ります。

## 正確な構文

```text
UO.GetContent(ID:Any) -> Any
```

## パラメーター

- `ID` — 特定のオブジェクトの Serial/ID: Integer、10 進数/hex 文字列、または確立されたエイリアス self、backpack、lasttarget、lastobject、または名前 AddObject。これはgraphic/typeではありません。 my/backpackのラインはバックパックを選択します。明示的な 0、"0"、または "ground" のみが土地を選択します。不明なエイリアス、バックパックの欠落、負の ID、または不適切な値の型の場合は、空の配列になります。

## 戻り値

Array<Integer> - 各直接の子項目の serial。 ground/0 の場合 - コンテナ外のアイテム。通常のグランド マーク 0 と 0xFFFFFFFF の両方が考慮されます。エントリがない場合、空の Array が返されます。リストには type ではなく ID が含まれており、レイヤーは含まれていません。

## 動作

- クライアントによって既にダウンロードされているデータが読み込まれます。このコマンドは、コンテナを開いたり、アイテムを移動したり、サーバー全体からオブジェクトをダウンロードしたりしません。
- Array は、0 のインデックスを持つ配列です。 VARに保存し、アクセスする前にGetArrayLengthを確認してください。スナップショットを作成した後、要素が世界から消える場合があります。アクションを実行する前に、Exists(serial) を確認してください。
- ネストされたバッグの再帰的走査、距離による並べ替え、または Ignore または FindDistance/FindVertical フィルターはありません。通常の FindType のスナップショットは変更されません。
- 未開封のチェストは空に見える場合があります。受信したデータがないことは、サーバーが空であることを証明するものではありません。まず開いたコンテナを使用し、中身が入るまで待ちます。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteClientApiCompatibility

コンテナまたは地上に積まれているアイテムの内容を直接読み取ります。この段階では、`GetEquipment`、`GetContent` が呼び出されます。クライアントによって既にダウンロードされているデータが読み込まれます。このコマンドは、コンテナを開いたり、アイテムを移動したり、サーバー全体からオブジェクトをダウンロードしたりしません。 Array は、0 のインデックスを持つ配列です。 VARに保存し、アクセスする前にGetArrayLengthを確認してください。スナップショットを作成した後、要素がワールドから消える場合があります。アクションを実行する前に、Exists(serial) を確認してください。ネストされたバッグの再帰的走査、距離による並べ替え、または Ignore または FindDistance/FindVertical フィルターはありません。通常のFindTypeの写真は変わりません。未開封のチェストは空に見える場合があります。受信したデータがないことは、サーバーが空であることを証明するものではありません。まず開いたコンテナを使用し、中身が入るまで待ちます。

```csharp
case "getcontent":
                case "getequipment":
                {
                    InjectionValue selection = arguments[0];
                    bool ground = false, explicitZero;
                    int container;
                    if (selection.Kind == InjectionValueKind.String)
                    {
                        string text = Text(0).Trim();
                        ground = text.Equals("ground", StringComparison.OrdinalIgnoreCase);
                        explicitZero = NumberConversions.TryStr2Int(text, out int literal) && literal == 0;
                        container = ground ? 0 : text.Equals("my", StringComparison.OrdinalIgnoreCase)
                            ? bridge.Backpack : GetObject(text);
                    }
                    else
                    {
                        if (selection.Kind != InjectionValueKind.Integer && selection.Kind != InjectionValueKind.Decimal)
                            return new InjectionValue(Array.Empty<InjectionValue>());
                        container = Arg(0);
                        explicitZero = selection.Kind == InjectionValueKind.Integer ? selection.Integer == 0 : selection.Decimal == 0d;
                    }
                    // Only an explicit ground/zero selector may query world items.
                    if (container < 0 || container == 0 && !ground && !explicitZero)
                        return new InjectionValue(Array.Empty<InjectionValue>());
                    bool equipment = name.Equals("GetEquipment", StringComparison.OrdinalIgnoreCase);
                    int[] items = equipment
                        ? container == 0 ? Array.Empty<int>() : bridge.GetEquipment(container)
                        : bridge.GetContent(container);
                    return new InjectionValue(items.Select(serial => new InjectionValue(serial)).ToArray());
                }
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. GetObject

`GetObject` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
private int GetObject(InjectionValue name)
        {
            if (TryGetObject(name, out int id))
                return id;
            return -1;
        }
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `GetObject`.

#### 3. GetObject

`GetObject` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public int GetObject(string name)
        {
            if (!TryGetObject(name, out int id))
                return 0;

            return id;
        }
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `GetObject`.

#### 4. GetObject

`GetObject` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
return GetObject(id);
        }

        private int ConvertClientSearchContainer(InjectionValue value)
        {
            int container;
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `GetObject`.

#### 5. GetObject

`GetObject` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public int GetObject(string id)
        {
            if (Objects.TryGet(id, out var value))
                return value;

            if (NumberConversions.TryStr2Int(id, out value))
                return value;

            return 0;
        }
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionRuntime.cs`; 機能 `GetObject`.

#### 6. GetEquipment

`GetEquipment` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public int[] GetEquipment(int mobileId) => Invoke(() => _world.Items.Values
            .Where(item => !item.IsDestroyed && item.Container == (uint)mobileId && item.Layer != Layer.Invalid)
            .Select(item => (int)item.Serial).ToArray());
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetEquipment`.

#### 7. GetContent

`GetContent` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public int[] GetContent(int containerId) => Invoke(() => _world.Items.Values
            .Where(item => !item.IsDestroyed && (containerId == 0 ? item.OnGround : item.Container == (uint)containerId))
            .Select(item => (int)item.Serial).ToArray());
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetContent`.

外部コマンドの結果は次のようになります: Array<Integer> - 各直接の子の serial。 ground/0 の場合 - コンテナ外のアイテム。通常のグランド マーク 0 と 0xFFFFFFFF の両方が考慮されます。エントリがない場合、空の Array が返されます。リストには type ではなく ID が含まれており、レイヤーは含まれていません。


## 使用例

### リストのサイズを取得する

```vb
# リストのサイズを取得する
#
# コンテナまたは地上に積まれているアイテムの内容を直接読み取ります。
#
# Array<Integer> - 各直接の子項目の serial。 ground/0 の場合 - コンテナ外のアイテム。通常のグランド マーク 0 と 0xFFFFFFFF
# の両方が考慮されます。エントリがない場合、空の Array が返されます。リストには type ではなく ID が含まれており、レイヤーは含まれていません。

SUB Main()
    # ID="backpack" - 現在のキャラクターのバックパック、直接ネストされたアイテムのみ。
    # 長さ - レコード数/ID。これはスタック内の Amount の合計ではありません。空のリストでは 0 が与えられます。

    # ID="backpack" - 現在のキャラクターのバックパック、直接ネストされたアイテムのみ。
    VAR items = UO.GetContent('backpack')
    UO.Print(STR(GetArrayLength(items)))
END SUB
```

**パラメーターと実行の説明:**

- ID="backpack" - 現在のキャラクターのバックパック、直接ネストされたアイテムのみ。
- 長さ - レコード数/ID。これはスタック内の Amount の合計ではありません。空のリストでは 0 が与えられます。

### 見つかったすべての ID をバイパスします

```vb
# 見つかったすべての ID をバイパスします
#
# コンテナまたは地上に積まれているアイテムの内容を直接読み取ります。
#
# Array<Integer> - 各直接の子項目の serial。 ground/0 の場合 - コンテナ外のアイテム。通常のグランド マーク 0 と 0xFFFFFFFF
# の両方が考慮されます。エントリがない場合、空の Array が返されます。リストには type ではなく ID が含まれており、レイヤーは含まれていません。

SUB Main()
    # ID="backpack" - 現在のキャラクターのバックパック、直接ネストされたアイテムのみ。
    # items[i] - 数値 serial。 Hex は出力のみに使用されます。ループは最後のインデックスにはアクセスしません。

    # ID="backpack" - 現在のキャラクターのバックパック、直接ネストされたアイテムのみ。
    VAR items = UO.GetContent('backpack')
    VAR i = 0
    WHILE i < GetArrayLength(items)
        UO.Print('0x' + Hex(items[i]))
        i = i + 1
    WEND
END SUB
```

**パラメーターと実行の説明:**

- ID="backpack" - 現在のキャラクターのバックパック、直接ネストされたアイテムのみ。
- items[i] - 数値 serial。 Hex は出力のみに使用されます。ループは最後のインデックスにはアクセスしません。

### 読む前に最初のエントリを確認してください

```vb
# 読む前に最初のエントリを確認してください
#
# コンテナまたは地上に積まれているアイテムの内容を直接読み取ります。
#
# Array<Integer> - 各直接の子項目の serial。 ground/0 の場合 - コンテナ外のアイテム。通常のグランド マーク 0 と 0xFFFFFFFF
# の両方が考慮されます。エントリがない場合、空の Array が返されます。リストには type ではなく ID が含まれており、レイヤーは含まれていません。

SUB Main()
    # ID="backpack" - 現在のキャラクターのバックパック、直接ネストされたアイテムのみ。
    # スナップショット内のレコードと現在のオブジェクトの存在という 2 つの異なることがチェックされます。明示的な並べ替えのない順序は、近いことを意味しません。

    # ID="backpack" - 現在のキャラクターのバックパック、直接ネストされたアイテムのみ。
    VAR items = UO.GetContent('backpack')
    IF GetArrayLength(items) > 0 THEN
        VAR first = items[0]
        IF UO.Exists(first) THEN
            UO.Print(UO.GetName(first))
        END IF
    ELSE
        UO.Print('Empty list')
    END IF
END SUB
```

**パラメーターと実行の説明:**

- ID="backpack" - 現在のキャラクターのバックパック、直接ネストされたアイテムのみ。
- スナップショット内のレコードと現在のオブジェクトの存在という 2 つの異なることがチェックされます。明示的な並べ替えのない順序は、近いことを意味しません。

### ダウンロードしたすべての土地アイテムを取得する

```vb
# ダウンロードしたすべての土地アイテムを取得する
#
# コンテナまたは地上に積まれているアイテムの内容を直接読み取ります。
#
# Array<Integer> - 各直接の子項目の serial。 ground/0 の場合 - コンテナ外のアイテム。通常のグランド マーク 0 と 0xFFFFFFFF
# の両方が考慮されます。エントリがない場合、空の Array が返されます。リストには type ではなく ID が含まれており、レイヤーは含まれていません。

SUB Main()
    # ID="ground" は明らかに土地を選択します。 NPC/プレイヤーはこのリストには含まれていません。
    # ここでの検索範囲は FindDistance に限定されません。フィルタ type と距離には、GetWorldItems(type,color,distance) があります。

    # ID="ground" は明らかに土地を選択します。 NPC/プレイヤーはこのリストには含まれていません。
    VAR groundItems = UO.GetContent('ground')
    UO.Print(STR(GetArrayLength(groundItems)))
END SUB
```

**パラメーターと実行の説明:**

- ID="ground" は明らかに土地を選択します。 NPC/プレイヤーはこのリストには含まれていません。
- ここでの検索範囲は FindDistance に限定されません。フィルタ type と距離には、GetWorldItems(type,color,distance) があります。

---

[ru](API-UO-GetContent) · [en](API-UO-GetContent-en) · [uk](API-UO-GetContent-uk) · [de](API-UO-GetContent-de) · [fr](API-UO-GetContent-fr) · [it](API-UO-GetContent-it) · [es](API-UO-GetContent-es) · [zh-tw](API-UO-GetContent-zh-tw) · [ja](API-UO-GetContent-ja) · [ko](API-UO-GetContent-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
