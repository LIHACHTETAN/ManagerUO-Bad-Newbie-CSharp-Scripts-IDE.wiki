# UO.GetMultiAllParts

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

ある家のコンポーネントの記録を読み取ります。

## 正確な構文

```text
UO.GetMultiAllParts(MultiID:Any) -> Any
```

## パラメーター

- `MultiID` — 特定のオブジェクトの Serial/ID: Integer、10 進数/hex 文字列、または確立されたエイリアス self、backpack、lasttarget、lastobject、または名前 AddObject。これはgraphic/typeではありません。 HouseManagerにはIDが家にロードされている必要があります。

## 戻り値

Array<Array<Integer>>。各行には 9 フィールドが含まれます: [0] graphic/type コンポーネント、[1] hue、[2] ワールド X、[3] ワールド Y、[4] ワールド Z、 [5] multiOffsetX - multi からの X のオフセット、[6] multiOffsetY - Y のオフセット、[7] multiOffsetZ - Z のオフセット、[8] multiSerial -自宅のserial。コンポーネントはありません - 空の Array。 Graphic は ID ではありません。ここでは、個々の静的コンポーネントには独自の serial がありません。

## 動作

- クライアントによって既にダウンロードされているデータが読み込まれます。このコマンドは、コンテナを開いたり、アイテムを移動したり、サーバー全体からオブジェクトをダウンロードしたりしません。
- Array は、0 のインデックスを持つ配列です。 VARに保存し、アクセスする前にGetArrayLengthを確認してください。スナップショットを作成した後、要素が世界から消える場合があります。アクションを実行する前に、Exists(serial) を確認してください。
- 既知の削除されていないコンポーネント HouseManager が返されます。個別の静的カードと land は、このリストには含まれていません。行はスナップショットです。固定順序または Z による並べ替えは保証されません。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteClientApiCompatibility

ある家のコンポーネントの記録を読み取ります。この段階で、`GetMultiAllParts` が呼び出されます。クライアントによって既にダウンロードされているデータが読み込まれます。このコマンドは、コンテナを開いたり、アイテムを移動したり、サーバー全体からオブジェクトをダウンロードしたりしません。 Array は、0 のインデックスを持つ配列です。 VARに保存し、アクセスする前にGetArrayLengthを確認してください。スナップショットを作成した後、要素が世界から消える場合があります。アクションを実行する前に、Exists(serial) を確認してください。既知の削除されていない HouseManager コンポーネントが返されます。個別の静的カードと land は、このリストには含まれていません。行はスナップショットです。固定順序または Z による並べ替えは保証されません。

```csharp
case "getmultiallparts":
                    return new InjectionValue((bridge.GetMultiAllParts(Arg(0)) ?? Array.Empty<int[]>())
                        .Select(part => new InjectionValue((part ?? Array.Empty<int>()).Select(value => new InjectionValue(value)).ToArray())).ToArray());
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. GetMultiAllParts

`GetMultiAllParts` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public int[][] GetMultiAllParts(int multiId) => Invoke(() =>
        {
            if (!_world.HouseManager.TryGetHouse(unchecked((uint)multiId), out House house))
                return Array.Empty<int[]>();

            return house.Components
                .Where(component => component != null && !component.IsDestroyed)
                .Select(component => new[]
                {
                    (int)component.Graphic,
                    (int)component.Hue,
                    (int)component.X,
                    (int)component.Y,
                    (int)component.Z,
                    component.MultiOffsetX,
                    component.MultiOffsetY,
                    component.MultiOffsetZ,
                    multiId
                })
                .ToArray();
        });
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetMultiAllParts`.

外部コマンドの結果: Array<Array<Integer>>。各行には 9 フィールドが含まれます: [0] graphic/type コンポーネント、[1] hue、[2] ワールド X、[3] ワールド Y、[4] ワールド Z、 [5] multiOffsetX - multi からの X のオフセット、[6] multiOffsetY - Y のオフセット、[7] multiOffsetZ - Z のオフセット、[8] multiSerial -自宅のserial。コンポーネントはありません - 空の Array。 Graphic は ID ではありません。ここでは、個々の静的コンポーネントには独自の serial がありません。


## 使用例

### コンポーネントを数える

```vb
# コンポーネントを数える
#
# ある家のコンポーネントの記録を読み取ります。
#
# Array<Array<Integer>>。各行には 9 フィールドが含まれます: [0] graphic/type コンポーネント、[1] hue、[2] ワールド X、[3] ワールド
# Y、[4] ワールド Z、 [5] multiOffsetX - multi からの X のオフセット、[6] multiOffsetY - Y のオフセット、[7]
# multiOffsetZ - Z のオフセット、[8] multiSerial -自宅のserial。コンポーネントはありません - 空の Array。 Graphic は ID
# ではありません。ここでは、個々の静的コンポーネントには独自の serial がありません。

SUB Main()
    # まず、ロードされたハウスが選択されます。
    # 長さはコンポーネントの数であり、高さやハウスの数ではありません。

    # まず、ロードされたハウスが選択されます。
    VAR houses = UO.GetMultis()
    IF GetArrayLength(houses) = 0 THEN
        RETURN
    END IF
    VAR parts = UO.GetMultiAllParts(houses[0])
    UO.Print(STR(GetArrayLength(parts)))
END SUB
```

**パラメーターと実行の説明:**

- まず、ロードされたハウスが選択されます。
- 長さはコンポーネントの数であり、高さやハウスの数ではありません。

### graphic と最初のコンポーネントの位置を読み取ります

```vb
# graphic と最初のコンポーネントの位置を読み取ります
#
# ある家のコンポーネントの記録を読み取ります。
#
# Array<Array<Integer>>。各行には 9 フィールドが含まれます: [0] graphic/type コンポーネント、[1] hue、[2] ワールド X、[3] ワールド
# Y、[4] ワールド Z、 [5] multiOffsetX - multi からの X のオフセット、[6] multiOffsetY - Y のオフセット、[7]
# multiOffsetZ - Z のオフセット、[8] multiSerial -自宅のserial。コンポーネントはありません - 空の Array。 Graphic は ID
# ではありません。ここでは、個々の静的コンポーネントには独自の serial がありません。

SUB Main()
    # parts[0] は配列の最初の行です。彼女の [0] - type、[2]/[3]/[4] - 世界 X/Y/Z。
    # インデックス [5]/[6]/[7] には、代わりに相対オフセットが含まれます。

    # parts[0] は配列の最初の行です。彼女の [0] - type、[2]/[3]/[4] - 世界 X/Y/Z。
    VAR houses = UO.GetMultis()
    IF GetArrayLength(houses) = 0 THEN
        RETURN
    END IF
    VAR parts = UO.GetMultiAllParts(houses[0])
    IF GetArrayLength(parts) > 0 THEN
        VAR part = parts[0]
        UO.Print('Type: 0x' + Hex(part[0]))
        UO.Print(STR(part[2]) + ',' + STR(part[3]) + ',' + STR(part[4]))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- parts[0] は配列の最初の行です。彼女の [0] - type、[2]/[3]/[4] - 世界 X/Y/Z。
- インデックス [5]/[6]/[7] には、代わりに相対オフセットが含まれます。

### コンポーネントをバイパスして所有者を推定する

```vb
# コンポーネントをバイパスして所有者を推定する
#
# ある家のコンポーネントの記録を読み取ります。
#
# Array<Array<Integer>>。各行には 9 フィールドが含まれます: [0] graphic/type コンポーネント、[1] hue、[2] ワールド X、[3] ワールド
# Y、[4] ワールド Z、 [5] multiOffsetX - multi からの X のオフセット、[6] multiOffsetY - Y のオフセット、[7]
# multiOffsetZ - Z のオフセット、[8] multiSerial -自宅のserial。コンポーネントはありません - 空の Array。 Graphic は ID
# ではありません。ここでは、個々の静的コンポーネントには独自の serial がありません。

SUB Main()
    # [8] - 自宅の serial、[7] - Z コンポーネントをオフセットします。
    # ホームで serial を期待するコマンドに part[0] を渡さないでください。これは別のコンポーネントの graphic です。

    # [8] - 自宅の serial、[7] - Z コンポーネントをオフセットします。
    VAR houses = UO.GetMultis()
    IF GetArrayLength(houses) = 0 THEN
        RETURN
    END IF
    VAR parts = UO.GetMultiAllParts(houses[0])
    VAR i = 0
    WHILE i < GetArrayLength(parts)
        VAR part = parts[i]
        UO.Print('Multi: 0x' + Hex(part[8]) + ', offset Z: ' + STR(part[7]))
        i = i + 1
    WEND
END SUB
```

**パラメーターと実行の説明:**

- [8] - 自宅の serial、[7] - Z コンポーネントをオフセットします。
- ホームで serial を期待するコマンドに part[0] を渡さないでください。これは別のコンポーネントの graphic です。

---

[ru](API-UO-GetMultiAllParts) · [en](API-UO-GetMultiAllParts-en) · [uk](API-UO-GetMultiAllParts-uk) · [de](API-UO-GetMultiAllParts-de) · [fr](API-UO-GetMultiAllParts-fr) · [it](API-UO-GetMultiAllParts-it) · [es](API-UO-GetMultiAllParts-es) · [zh-tw](API-UO-GetMultiAllParts-zh-tw) · [ja](API-UO-GetMultiAllParts-ja) · [ko](API-UO-GetMultiAllParts-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
