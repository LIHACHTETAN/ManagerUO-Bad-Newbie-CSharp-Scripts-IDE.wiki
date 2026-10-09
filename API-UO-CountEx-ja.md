# UO.CountEx

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

検索を実行し、見つかったアイテムの単位を集計します。

## 正確な構文

```text
UO.CountEx(ObjType:Any, Color:Any, Container:Any) -> Integer
```

## パラメーター

- `type` — アイテムの Graphic/type (たとえば、0x0EED)。serial ではありません。 -1 または 0xFFFF - 任意の type。
- `ObjType` — アイテムの Graphic/type (たとえば、0x0EED)。serial ではありません。 -1 または 0xFFFF - 任意の type。
- `color` — Hueアイテム; -1 または 0xFFFF - 任意の色。 Count(type) および CountGround(type) では、デフォルトは -1 です。
- `Color` — Hueアイテム; -1 または 0xFFFF - 任意の色。 Count(type) および CountGround(type) では、デフォルトは -1 です。
- `container` — Count(type,color,container): my または数値 -1 - ルート所有者が self であるすべてのアイテム (機器およびネストされたバッグを含む)。 backpack/serial — 指定されたコンテナーの内容は再帰的です。 UO.Ground()、明示的な 0/"0"、ground または 1 - アイテムと地上の Mobile。 CountEx では、数値の -1 および 0xFFFFFFFF もグランドを意味し、特定の serial は直接の内容のみを意味します。 CountEx は backpack を受け入れ、AddObject という名前を付けます。不明な名前によりスクリプト エラーが発生します。呼び出す前に、受信した serial を確認してください。明示的な null は、欠落しているコンテナではなく地面を選択します。
- `Container` — Count(type,color,container): my または数値 -1 - ルート所有者が self であるすべてのアイテム (機器およびネストされたバッグを含む)。 backpack/serial — 指定されたコンテナーの内容は再帰的です。 UO.Ground()、明示的な 0/"0"、ground または 1 - アイテムと地上の Mobile。 CountEx では、数値の -1 および 0xFFFFFFFF もグランドを意味し、特定の serial は直接の内容のみを意味します。 CountEx は backpack を受け入れ、AddObject という名前を付けます。不明な名前によりスクリプト エラーが発生します。呼び出す前に、受信した serial を確認してください。明示的な null は、欠落しているコンテナではなく地面を選択します。

## 戻り値

Integer - 見つかったアイテムの max(1, Amount) の合計。各 Mobile は 1 を追加します。 0 は一致しません。これはユニットの数であり、スタックの数ではありません。 FindItem、FindCount、FindFullQuantity、GetFoundItemsも同時に更新されます。

## 動作

- Count は、1 つまたは 2 つの引数を指定して、機器やネストされたバッグなど、self が所有するアイテムを検索します。 CountGround は常に土地を検索します。これには Mobile の一致も含まれますが、self は除外されます。
- Count(type,color,serial) は、ネストされたバッグ、CountEx(type,color,serial) をバイパスします - 直接の内容のみです。制限 FindDistance/FindVertical は土地に適用されます。 Ignore は見つかったオブジェクトに適用されます。
- 結果は、すでに受信したコンテナの内容によって異なります。完全なインベントリを自動的に開くことも、サーバーへのリクエストもありません。
- この場合、Basic CountEx は、Count と同じように検索結果全体を置き換えます。これは、検索フィールドが復元される Stealth CountEx ヘルプとは異なります。古い ID 配列がまだ必要な場合は、カウントする前に UO.GetFoundItems() を保存します。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteClientApiCompatibility

検索を実行し、見つかったアイテムの単位を集計します。この段階では、`FindType`、`FindFullQuantity` が呼び出されます。 Count は、1 つまたは 2 つの引数を指定して、機器やネストされたバッグなど、self が所有するアイテムを検索します。 CountGround は常に土地を検索します。これには Mobile の一致も含まれますが、self は除外されます。 Count(type,color,serial) はネストされたバッグ、CountEx(type,color,serial) をバイパスします - 直接の内容のみ。制限 FindDistance/FindVertical は陸上に適用されます。 Ignore は見つかったオブジェクトに適用されます。結果は、すでに受信したコンテナの内容によって異なります。完全なインベントリを自動的に開くことも、サーバーへのリクエストもありません。この Basic では、Count と同様に、検索結果全体が CountEx に置き換えられます。これは、検索フィールドが復元される Stealth CountEx ヘルプとは異なります。古い ID 配列がまだ必要かどうかをカウントする前に、UO.GetFoundItems() を保存します。

```csharp
case "countex":
                    bridge.FindType(ResolveType(arguments[0]), Arg(1), StealthContainer(2), -1, false);
                    return new InjectionValue(bridge.FindFullQuantity());
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. ResolveType

`ResolveType` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
private int ResolveType(string type) => ResolveType(new InjectionValue(type));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ResolveType`.

#### 3. ResolveType

`ResolveType` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。 `Types` のステータスが読み取られるか変更されます。

```csharp
private int ResolveType(InjectionValue type)
        {
            if (type.Kind == InjectionValueKind.String && state.Types.TryGet(type.String, out int graphic))
                return graphic;
            return NumberConversions.ToInt(type);
        }
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ResolveType`.

#### 4. ResolveType

`ResolveType` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。この段階では、`IsTargeting`、`GetWaitTargetQueue`、`CancelTarget` が呼び出されます。

```csharp
targetTypeValue,
                ResolveType(type),
                NumberConversions.ToInt(x),
                NumberConversions.ToInt(y),
                NumberConversions.ToInt(z)
            );
        }

        public int IsTargeting() => bridge.IsTargeting();

        public void CancelTarget()
        {
            var waitTargetQueue = bridge.GetWaitTargetQueue();
            if (waitTargetQueue.Length > 0 || bridge.IsTargeting() != 0)
            {
                bridge.CancelTarget();
                SystemMessage("Targeting cancelled");
            }
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ResolveType`.

#### 5. FindType

`FindType` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。 `IgnoreTypeLists`、`SelectedIgnoreList`のステータスを読み取りまたは変更します。

```csharp
public int FindType(int type, int color, int containerId, int range, bool recursive)
        {
            return Invoke(() =>
            {
                ResetFindResults();
                IgnoreTypeFilter ignoredTypes = State.IgnoreTypeLists.FilterFor(State.SelectedIgnoreList);
                int effectiveRange = ResolveFindRange(range);

                foreach (Item item in _world.Items.Values)
                {
                    if (!MatchesFindIdentity(item, type, color, ignoredTypes)
                        || !MatchesFindContainer(item, containerId, effectiveRange, recursive))
                    {
                        continue;
                    }

                    RegisterFound(item);
                }

                // Mobiles (players, NPCs and monsters) live in World.Mobiles rather
                // than World.Items. Basic treats a mobile as a ground/world object,
                // so include it whenever FindType searches the ground.
                if (IsGroundFindContainer(containerId))
                {
                    foreach (Mobile mobile in _world.Mobiles.Values)
                    {
                        if (!MatchesFindMobile(mobile, type, color, effectiveRange, ignoredTypes))
                        {
                            continue;
                        }

                        RegisterFound(mobile);
                    }
                }

                return _findItem;
            });
        }
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `FindType`.

#### 6. FindFullQuantity

`FindFullQuantity` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public int FindFullQuantity() => _findFullQuantity;
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `FindFullQuantity`.

#### 7. IsTargeting

`IsTargeting` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public int IsTargeting() => Invoke(() => _world.TargetManager.IsTargeting ? 1 : 0);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `IsTargeting`.

#### 8. GetWaitTargetQueue

`GetWaitTargetQueue` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。この段階で、`GetPendingTargetSerials` が呼び出されます。

```csharp
public int[] GetWaitTargetQueue() => _manager.GetPendingTargetSerials();
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetWaitTargetQueue`.

#### 9. CancelTarget

`CancelTarget` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。この段階で、`ClearPendingTargets` が呼び出されます。

```csharp
public void CancelTarget() => Invoke(() =>
        {
            _manager.ClearPendingTargets();
            _world.TargetManager.CancelTarget();
        });
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `CancelTarget`.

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
    # type=0x0EED、color=-1。エリア - バックパック;再帰性 Count/CountEx の違いを考慮してください。
    # 1000 の 1 つのスタックでは、1 ではなく、units=1000 になります。

    # type=0x0EED、color=-1。エリア - バックパック;再帰性 Count/CountEx の違いを考慮してください。
    VAR units = UO.CountEx(0x0EED, -1, 'backpack')
    UO.Print('Units: ' + STR(units))
END SUB
```

**パラメーターと実行の説明:**

- type=0x0EED、color=-1。エリア - バックパック;再帰性 Count/CountEx の違いを考慮してください。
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
    VAR units = UO.CountEx(0x0EED, -1, 'backpack')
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
    VAR units = UO.CountEx(0x0EED, -1, 'backpack')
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

[ru](API-UO-CountEx) · [en](API-UO-CountEx-en) · [uk](API-UO-CountEx-uk) · [de](API-UO-CountEx-de) · [fr](API-UO-CountEx-fr) · [it](API-UO-CountEx-it) · [es](API-UO-CountEx-es) · [zh-tw](API-UO-CountEx-zh-tw) · [ja](API-UO-CountEx-ja) · [ko](API-UO-CountEx-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
