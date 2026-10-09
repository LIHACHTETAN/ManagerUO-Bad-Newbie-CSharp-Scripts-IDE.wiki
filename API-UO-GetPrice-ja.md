# UO.GetPrice

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

serial 項目に対してクライアントの既知の Item.Price を読み取ります。

## 正確な構文

```text
UO.GetPrice(ObjID:Any) -> Any
```

## パラメーター

- `ObjID` — Serial オブジェクトまたはサポートされている名前 self/backpack/lasttarget/保存されたオブジェクト。 runtime では、数値文字列と 0x 文字列が許可されます。

## 戻り値

Integer - uint Item.Price から int への unchecked 変換。欠落アイテムは 0 を与えます。 2147483647 を超える価格はマイナスの int として表示されます。

## 動作

- チームはベンダーの提案を要求しません。値は、クライアントが以前に受信したデータによって異なります。ゼロは、価格が不明/ゼロであるか、アイテムが存在しないことを示します。オブジェクトを確認するには、Exists を使用します。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteClientApiCompatibility

serial アイテムのクライアントの既知の Item.Price を読み取ります。この段階で、`GetPrice` が呼び出されます。チームはベンダーの提案を要求しません。値は、クライアントが以前に受信したデータによって異なります。ゼロは、価格が不明/ゼロであるか、アイテムが存在しないことを示します。オブジェクトを確認するには、Exists を使用します。

```csharp
case "getprice":
                    return new InjectionValue(bridge.GetPrice(Arg(0)));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. GetPrice

`GetPrice` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public int GetPrice(int objectId) => Invoke(() => unchecked((int)(_world.Items.Get(unchecked((uint)objectId))?.Price ?? 0u)));
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetPrice`.

外部コマンドの結果: Integer - unchecked - uint Item.Price から int への変換。欠落アイテムは 0 を与えます。 2147483647 を超える価格はマイナスの int として表示されます。


## 使用例

### 選択した商品の価格

```vb
# 選択した商品の価格
#
# serial 項目に対してクライアントの既知の Item.Price を読み取ります。
#
# Integer - uint Item.Price から int への unchecked 変換。欠落アイテムは 0 を与えます。 2147483647 を超える価格はマイナスの int
# として表示されます。

SUB Main()
    # 結果は Item.Price にキャッシュされます。

    # 結果は Item.Price にキャッシュされます。
    VAR item = UO.LastTarget()
    IF UO.Exists(item) THEN
        VAR price = UO.GetPrice(item)
        UO.Print(STR(price))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 結果は Item.Price にキャッシュされます。

### ゼロ serial

```vb
# ゼロ serial
#
# serial 項目に対してクライアントの既知の Item.Price を読み取ります。
#
# Integer - uint Item.Price から int への unchecked 変換。欠落アイテムは 0 を与えます。 2147483647 を超える価格はマイナスの int
# として表示されます。

SUB Main()
    # 不足している項目は 0 になります。

    # 不足している項目は 0 になります。
    VAR price = UO.GetPrice(0)
    UO.Print(STR(price))
END SUB
```

**パラメーターと実行の説明:**

- 不足している項目は 0 になります。

### 価格のスナップショット

```vb
# 価格のスナップショット
#
# serial 項目に対してクライアントの既知の Item.Price を読み取ります。
#
# Integer - uint Item.Price から int への unchecked 変換。欠落アイテムは 0 を与えます。 2147483647 を超える価格はマイナスの int
# として表示されます。

SUB Main()
    # 新しい呼び出しのみがモデルを再読み込みします。一時停止自体に料金はかかりません。

    # 新しい呼び出しのみがモデルを再読み込みします。一時停止自体に料金はかかりません。
    VAR item = UO.LastTarget()
    VAR before = UO.GetPrice(item)
    WAIT(500)
    VAR after = UO.GetPrice(item)
    UO.Print(STR(before)+' '+STR(after))
END SUB
```

**パラメーターと実行の説明:**

- 新しい呼び出しのみがモデルを再読み込みします。一時停止自体に料金はかかりません。

---

[ru](API-UO-GetPrice) · [en](API-UO-GetPrice-en) · [uk](API-UO-GetPrice-uk) · [de](API-UO-GetPrice-de) · [fr](API-UO-GetPrice-fr) · [it](API-UO-GetPrice-it) · [es](API-UO-GetPrice-es) · [zh-tw](API-UO-GetPrice-zh-tw) · [ja](API-UO-GetPrice-ja) · [ko](API-UO-GetPrice-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
