# UO.CountGround

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

検索を実行し、見つかったアイテムの単位を集計します。

## 正確な構文

```text
UO.CountGround(type:Any) -> Integer
UO.CountGround(type:Any, color:Any) -> Integer
```

## パラメーター

- `type` — アイテムの Graphic/type (たとえば、0x0EED)。serial ではありません。 -1 または 0xFFFF - 任意の type。
- `ObjType` — アイテムの Graphic/type (たとえば、0x0EED)。serial ではありません。 -1 または 0xFFFF - 任意の type。
- `color` — Hueアイテム; -1 または 0xFFFF - 任意の色。 Count(type) および CountGround(type) では、デフォルトは -1 です。
- `Color` — Hueアイテム; -1 または 0xFFFF - 任意の色。 Count(type) および CountGround(type) では、デフォルトは -1 です。

## 戻り値

Integer - 見つかったアイテムの max(1, Amount) の合計。各 Mobile は 1 を追加します。 0 は一致しません。これはユニットの数であり、スタックの数ではありません。 FindItem、FindCount、FindFullQuantity、GetFoundItemsも同時に更新されます。

## 動作

- Count は、1 つまたは 2 つの引数を指定して、機器やネストされたバッグなど、self が所有するアイテムを検索します。 CountGround は常に土地を検索します。これには Mobile の一致も含まれますが、self は除外されます。
- Count(type,color,serial) は、ネストされたバッグ、CountEx(type,color,serial) をバイパスします - 直接の内容のみです。制限 FindDistance/FindVertical は土地に適用されます。 Ignore は見つかったオブジェクトに適用されます。
- 結果は、すでに受信したコンテナの内容によって異なります。完全なインベントリを自動的に開くことも、サーバーへのリクエストもありません。
- この場合、Basic CountEx は、Count と同じように検索結果全体を置き換えます。これは、検索フィールドが復元される Stealth CountEx ヘルプとは異なります。古い ID 配列がまだ必要な場合は、カウントする前に UO.GetFoundItems() を保存します。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. CountGround

検索を実行し、見つかったアイテムの単位を集計します。 Count は、1 つまたは 2 つの引数を指定して、機器やネストされたバッグなど、self が所有するアイテムを検索します。 CountGround は常に土地を検索します。これには Mobile の一致も含まれますが、self は除外されます。 Count(type,color,serial) は、ネストされたバッグ、CountEx(type,color,serial) をバイパスします - 直接の内容のみ。制限 FindDistance/FindVertical は陸上に適用されます。 Ignore は見つかったオブジェクトに適用されます。結果は、すでに受信したコンテナの内容によって異なります。完全なインベントリを自動的に開くことも、サーバーへのリクエストもありません。この場合、Basic CountEx は、Count と同様に検索結果全体を置き換えます。これは、検索フィールドが復元される Stealth CountEx ヘルプとは異なります。古い ID 配列がまだ必要かどうかをカウントする前に、UO.GetFoundItems() を保存します。

```csharp
public int CountGround(InjectionValue type)
            => CountGround(type, new InjectionValue(-1));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `CountGround`.

#### 2. CountGround

`CountGround` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。この段階で、`Count` が呼び出されます。

```csharp
public int CountGround(InjectionValue type, InjectionValue color)
            => bridge.Count(ResolveType(type), NumberConversions.ToInt(color), 1);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `CountGround`.

#### 3. Count

`Count` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。 `FindDistance` のステータスが読み取られるか変更されます。

```csharp
public int Count(int type, int color, int containerId)
        {
            FindType(type, color, containerId, State.FindDistance, true);
            return _findFullQuantity;
        }
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `Count`.

外部コマンドの結果: Integer - 見つかったアイテムの max(1, Amount) の合計。各 Mobile は 1 を追加します。 0 は一致しません。これはユニットの数であり、スタックの数ではありません。 FindItem、FindCount、FindFullQuantity、GetFoundItemsも同時に更新されます。


## 使用例

### ゴールドの単位を数える

```vb
# ゴールドの単位を数える
#
# 検索を実行し、見つかったアイテムの単位を集計します。
#
# Integer - 見つかったアイテムの max(1, Amount) の合計。各 Mobile は 1 を追加します。 0
# は一致しません。これはユニットの数であり、スタックの数ではありません。
# FindItem、FindCount、FindFullQuantity、GetFoundItemsも同時に更新されます。

SUB Main()
    # type=0x0EED、color=-1。エリアはキャラクターの隣の土地です。
    # 1000 の 1 つのスタックでは、1 ではなく、units=1000 になります。

    # type=0x0EED、color=-1。エリアはキャラクターの隣の土地です。
    VAR units = UO.CountGround(0x0EED, -1)
    UO.Print('Units: ' + STR(units))
END SUB
```

**パラメーターと実行の説明:**

- type=0x0EED、color=-1。エリアはキャラクターの隣の土地です。
- 1000 の 1 つのスタックでは、1 ではなく、units=1000 になります。

### 単位とオブジェクトの数を個別に表示する

```vb
# 単位とオブジェクトの数を個別に表示する
#
# 検索を実行し、見つかったアイテムの単位を集計します。
#
# Integer - 見つかったアイテムの max(1, Amount) の合計。各 Mobile は 1 を追加します。 0
# は一致しません。これはユニットの数であり、スタックの数ではありません。
# FindItem、FindCount、FindFullQuantity、GetFoundItemsも同時に更新されます。

SUB Main()
    # FindCount は、Count の直後、別の検索の前に読み取られます。
    # 50 の 2 つのスタックにより、2 items および 100 units が生成されます。

    # FindCount は、Count の直後、別の検索の前に読み取られます。
    VAR units = UO.CountGround(0x0EED, -1)
    VAR items = UO.FindCount()
    UO.Print(STR(items) + ' items, ' + STR(units) + ' units')
END SUB
```

**パラメーターと実行の説明:**

- FindCount は、Count の直後、別の検索の前に読み取られます。
- 50 の 2 つのスタックにより、2 items および 100 units が生成されます。

### 十分な量がある場合にのみ続行してください

```vb
# 十分な量がある場合にのみ続行してください
#
# 検索を実行し、見つかったアイテムの単位を集計します。
#
# Integer - 見つかったアイテムの max(1, Amount) の合計。各 Mobile は 1 を追加します。 0
# は一致しません。これはユニットの数であり、スタックの数ではありません。
# FindItem、FindCount、FindFullQuantity、GetFoundItemsも同時に更新されます。

SUB Main()
    # この例では、100 が単位のしきい値です。
    # これはスナップショットのチェックであり、アイテムの予約ではありません。数量はレビューと転送の間に変更される可能性があります。

    # この例では、100 が単位のしきい値です。
    VAR units = UO.CountGround(0x0EED, -1)
    IF units >= 100 THEN
        UO.Print('Enough units known to the client')
    ELSE
        UO.Print('Not enough known units')
    END IF
END SUB
```

**パラメーターと実行の説明:**

- この例では、100 が単位のしきい値です。
- これはスナップショットのチェックであり、アイテムの予約ではありません。数量はレビューと転送の間に変更される可能性があります。

---

[ru](API-UO-CountGround) · [en](API-UO-CountGround-en) · [uk](API-UO-CountGround-uk) · [de](API-UO-CountGround-de) · [fr](API-UO-CountGround-fr) · [it](API-UO-CountGround-it) · [es](API-UO-CountGround-es) · [zh-tw](API-UO-CountGround-zh-tw) · [ja](API-UO-CountGround-ja) · [ko](API-UO-CountGround-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
