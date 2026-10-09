# UO.GetQuantity

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

1 つのアイテムスタック内のユニット数を読み取ります。

## 正確な構文

```text
UO.GetQuantity(ObjID:Any) -> Any
UO.GetQuantity(id:Integer) -> Integer
UO.GetQuantity(id:String) -> Integer
```

## パラメーター

- `id` — graphic/type ではなく、Serial/ID オブジェクト。番号、hex 文字列、標準名 self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse または名前 AddObject。エイリアスを設定する必要があります。 Existsで存在を確認します。引数なしで登録されたフォームは self を使用します。このコマンドには id が必要です。
- `ObjID` — graphic/type ではなく、Serial/ID オブジェクト。番号、hex 文字列、標準名 self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse または名前 AddObject。エイリアスを設定する必要があります。 Existsで存在を確認します。引数なしで登録されたフォームは self を使用します。このコマンドには id が必要です。

## 戻り値

Integer — 特定の項目のフィールド Amount。 1000 ユニットのスタックは通常、1000 を返します。単品 - 1。未知の serial および文字の場合、0 が返されます。これはチェスト内の子アイテムの数ではなく、MassMove コマンドの items 制限でもありません。

## 動作

- クライアントがすでに知っている最新のデータが読み取られます。更新リクエストはサーバーに送信されません。
- 不明なオブジェクトおよびまだ取得されていないプロパティは、null/空の値を持つ可能性があります。 Exists と特定のアクションの条件を確認してください。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. GetQuantity

1 つのアイテムスタック内のユニット数を読み取ります。クライアントがすでに知っている最新のデータが読み取られます。更新リクエストはサーバーに送信されません。不明なオブジェクトおよびまだ取得されていないプロパティは、null/空の値を持つ可能性があります。 Exists と特定のアクションの条件を確認してください。

```csharp
public int GetQuantity(string id) => GetQuantity(GetObject(id));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `GetQuantity`.

#### 2. GetQuantity

`GetQuantity` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。この段階で、`GetQuantity` が呼び出されます。

```csharp
public int GetQuantity(int id) => bridge.GetQuantity(id);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `GetQuantity`.

#### 3. ExecuteClientApiCompatibility

`ExecuteClientApiCompatibility` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。この段階で、`GetQuantity` が呼び出されます。

```csharp
case "getquantity": return new InjectionValue(bridge.GetQuantity(Arg(0)));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 4. GetQuantity

`GetQuantity` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public int GetQuantity(int id) => Invoke(() => _world.Items.Get((uint)id) is Item item && !item.IsDestroyed ? item.Amount : 0);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetQuantity`.

外部コマンドの結果: Integer - 特定の項目のフィールド Amount。 1000 ユニットのスタックは通常、1000 を返します。単品 - 1。未知の serial および文字の場合、0 が返されます。これはチェスト内の子アイテムの数ではなく、MassMove コマンドの items 制限でもありません。


## 使用例

### 見つかったスタックのサイズを表示する

```vb
# 見つかったスタックのサイズを表示する
#
# 1 つのアイテムスタック内のユニット数を読み取ります。
#
# Integer — 特定の項目のフィールド Amount。 1000 ユニットのスタックは通常、1000 を返します。単品 - 1。未知の serial および文字の場合、0
# が返されます。これはチェスト内の子アイテムの数ではなく、MassMove コマンドの items 制限でもありません。

SUB Main()
    # FindType は、バックパック内の任意の色の type ゴールドを探しています。
    # gold には 1 つの serial が含まれるため、amount は見つかった 1 つのスタックにのみ適用されます。

    # FindType は、バックパック内の任意の色の type ゴールドを探しています。
    VAR gold = UO.FindType(0x0EED, -1, 'backpack')
    IF gold <> '' THEN
        VAR amount = UO.GetQuantity(gold)
        UO.Print('Units in this stack: ' + STR(amount))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- FindType は、バックパック内の任意の色の type ゴールドを探しています。
- gold には 1 つの serial が含まれるため、amount は見つかった 1 つのスタックにのみ適用されます。

### 最低数量を確認する

```vb
# 最低数量を確認する
#
# 1 つのアイテムスタック内のユニット数を読み取ります。
#
# Integer — 特定の項目のフィールド Amount。 1000 ユニットのスタックは通常、1000 を返します。単品 - 1。未知の serial および文字の場合、0
# が返されます。これはチェスト内の子アイテムの数ではなく、MassMove コマンドの items 制限でもありません。

SUB Main()
    # id=sample - 最後に使用されたアイテム。
    # 50 は、このスタック内のものを意味します。個々の items の 50 はここではカウントされません。

    # id=sample - 最後に使用されたアイテム。
    VAR sample = UO.GetSerial('lastobject')
    IF UO.Exists(sample) THEN
        IF UO.GetQuantity(sample) >= 50 THEN
            UO.Print('At least 50 units in this item')
        END IF
    END IF
END SUB
```

**パラメーターと実行の説明:**

- id=sample - 最後に使用されたアイテム。
- 50 は、このスタック内のものを意味します。個々の items の 50 はここではカウントされません。

### スタック数とユニットを区別する

```vb
# スタック数とユニットを区別する
#
# 1 つのアイテムスタック内のユニット数を読み取ります。
#
# Integer — 特定の項目のフィールド Amount。 1000 ユニットのスタックは通常、1000 を返します。単品 - 1。未知の serial および文字の場合、0
# が返されます。これはチェスト内の子アイテムの数ではなく、MassMove コマンドの items 制限でもありません。

SUB Main()
    # FindCount は最後の検索結果を指します。 GetQuantity - 1 つの serial に。
    # 数値は大きく異なる場合があります。 MassMove quantity は、スタックを含む items 全体を制限します。

    # FindCount は最後の検索結果を指します。 GetQuantity - 1 つの serial に。
    VAR item = UO.FindType(0x0EED, -1, 'backpack')
    VAR stacks = UO.FindCount()
    IF item <> '' THEN
        VAR units = UO.GetQuantity(item)
        UO.Print('Matching items: ' + STR(stacks))
        UO.Print('Units in selected item: ' + STR(units))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- FindCount は最後の検索結果を指します。 GetQuantity - 1 つの serial に。
- 数値は大きく異なる場合があります。 MassMove quantity は、スタックを含む items 全体を制限します。

---

[ru](API-UO-GetQuantity) · [en](API-UO-GetQuantity-en) · [uk](API-UO-GetQuantity-uk) · [de](API-UO-GetQuantity-de) · [fr](API-UO-GetQuantity-fr) · [it](API-UO-GetQuantity-it) · [es](API-UO-GetQuantity-es) · [zh-tw](API-UO-GetQuantity-zh-tw) · [ja](API-UO-GetQuantity-ja) · [ko](API-UO-GetQuantity-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
