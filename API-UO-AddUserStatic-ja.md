# UO.AddUserStatic

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

カスタム静的エントリをローカル スクリプト状態に追加します。数値 graphic は、pathfinder で障害物をローカルにチェックするために使用されます。オブジェクトはサーバー上に作成されません。番号なしのテキストを使用した 2 つの引数の呼び出しでは、legacy 値が保持され、静的値が pathfinder に追加されません。

## 正確な構文

```text
UO.AddUserStatic(StaticItem:Any, WorldNum:Any) -> Any
UO.AddUserStatic(graphic:Any, x:Any, y:Any, z:Any, hue:Any, map:Any) -> Integer
```

## パラメーター

- `StaticItem` — 数値 graphic または legacy テキスト値。
- `WorldNum` — 記録用のマップ インデックスまたはローカル静的。
- `graphic` — `0` から `65535` までの ID 静的値。
- `z` — 高さ。 pathfinder に追加される場合、値は signed byte の範囲に制限されます。
- `hue` — hue;追加する場合は、`0` ～ `65535` の範囲に限定されます。
- `map` — マップインデックス。マネージャー処理の場合、範囲は `0` ～ `255` に制限されます。
- `x` — 世界の X ユーザー統計。 Integer。マネージャーは、現在ロードされているマップ内の座標を受け入れます。
- `y` — 世界の Y ユーザー統計。 Integer。マネージャーは、現在ロードされているマップ内の座標を受け入れます。

## 戻り値

肯定的な ID がエントリを作成しました。 6 パラメーター形式の場合、負の `graphic`、`x`、`y`、または `map`、および `65535` を超える `graphic` は、`-1` になります。 ID は、`UO.UserStaticExists`、`UO.RemoveUserStatic` に渡すことも、legacy エントリの確認/削除に使用することもできます。返された ID 自体は、静的がサーバー上で表示または適用されることを確認しません。

## 動作

- - `UO.AddUserStatic('tree', 0)` - `tree` は数値ではないため、元の値のペアを runtime 状態の legacy レコードとして保存します。 pathfinderは使用しません。
- 数値 graphic を使用した 2 つのパラメーター呼び出しは、この graphic のスタティックをキャラクターの現在の座標に、キャラクターの `z` および hue `0` とともに追加します。
- 6 つのパラメーターの呼び出しは、指定された graphic、座標、高さ、hue、およびマップを使用して静的を追加します。 Pathfinding は、アクティブ カード上でのみ、クライアント tiledata の graphic フラグに従ってこれを考慮します。

これらのエントリはスクリプト クライアントに対してローカルです。ゲーム オブジェクトの作成、ネットワーク リクエストの作成、shard のデータの変更は行いません。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteClientApiCompatibility

カスタム静的エントリをローカル スクリプト状態に追加します。数値 graphic は、pathfinder によるローカル障害物のチェックに使用されます。オブジェクトはサーバー上に作成されません。番号なしのテキストを使用した 2 つの引数の呼び出しでは、legacy 値が保持され、静的値が pathfinder に追加されません。この段階では、`GetX`、`GetY`、`GetZ` が呼び出されます。 `NextUserStaticId`、`UserStatics`のステータスを読み取りまたは変更します。エラー分岐は NativeSubrutineException をスローします: 条件はコードで指定されます。 - `UO.AddUserStatic('tree', 0)` - `tree` は数値ではないため、元の値のペアを runtime 状態の legacy レコードとして保存します。 pathfinderは使用しません。
- 数値 graphic を使用した 2 つのパラメーター呼び出しは、この graphic のスタティックをキャラクターの現在の座標に、キャラクターの `z` および hue `0` とともに追加します。
- 6 つのパラメーターの呼び出しは、指定された graphic、座標、高さ、hue、およびマップを使用して静的を追加します。 Pathfinding は、アクティブ カード上でのみ、クライアント tiledata の graphic フラグに従ってこれを考慮します。

これらのエントリはスクリプト クライアントに対してローカルです。ゲーム オブジェクトの作成、ネットワーク リクエストの作成、shard のデータの変更は行いません。

```csharp
case "adduserstatic":
                {
                    int map = Arg(1, bridge.WorldNumber);
                    if (arguments[0].Kind != InjectionValueKind.Array)
                    {
                        int graphic = 0;
                        if (arguments[0].Kind == InjectionValueKind.String &&
                            !NumberConversions.TryStr2Int(arguments[0].String, out graphic))
                        {
                            int legacyId = state.NextUserStaticId++;
                            state.UserStatics[legacyId] = Text(0) + "|" + Text(1);
                            return new InjectionValue(legacyId);
                        }
                        graphic = arguments[0].Kind == InjectionValueKind.String
                            ? graphic
                            : NumberConversions.ToInt(arguments[0]);
                        return new InjectionValue(AddUserStatic(graphic, bridge.GetX(bridge.Self), bridge.GetY(bridge.Self),
                            bridge.GetZ(bridge.Self), 0, map));
                    }
                    if (arguments[0].Array.Length < 4)
                        throw new NativeSubrutineException("AddUserStatic expects [graphic,x,y,z,color] and world number, or graphic,x,y,z,color,world.");
                    InjectionValue[] item = arguments[0].Array;
                    return new InjectionValue(AddUserStatic(
                        NumberConversions.ToInt(item[0]), NumberConversions.ToInt(item[1]), NumberConversions.ToInt(item[2]),
                        NumberConversions.ToInt(item[3]), item.Length > 4 ? NumberConversions.ToInt(item[4]) : 0, map));
                }
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. Register

`Register` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
            metadata.Add(new NativeSubrutineDefinition("UO.UserStaticExists", (Func<InjectionValue, int>)UserStaticExists));
            metadata.Add(new NativeSubrutineDefinition("UO.AddUserStatic", 6, values => new InjectionValue(AddUserStatic(
                    NumberConversions.ToInt(values[0]), NumberConversions.ToInt(values[1]), NumberConversions.ToInt(values[2]),
                    NumberConversions.ToInt(values[3]), NumberConversions.ToInt(values[4]), NumberConversions.ToInt(values[5]))),
                new[] { "graphic", "x", "y", "z", "hue", "map" },
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `Register`.

#### 3. AddUserStatic

`AddUserStatic` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。この段階で、`AddUserStatic` が呼び出されます。 `NextUserStaticId`、`UserStatics`のステータスを読み出しまたは変更します。

```csharp
private int AddUserStatic(int graphic, int x, int y, int z, int hue, int map)
        {
            if (graphic < 0 || graphic > ushort.MaxValue || x < 0 || y < 0 || map < 0)
                return -1;
            int id = state.NextUserStaticId++;
            state.UserStatics[id] = string.Join("|", graphic, x, y, z, hue, map);
            bridge.AddUserStatic(id, graphic, x, y, z, hue, map);
            return id;
        }
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `AddUserStatic`.

#### 4. AddUserStatic

`AddUserStatic` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
internal void AddUserStatic(int id, int graphic, int x, int y, int z, int hue, int map)
        {
            if (id <= 0 || graphic < 0 || graphic > ushort.MaxValue || x < 0 || x > ushort.MaxValue
                || y < 0 || y > ushort.MaxValue || map < 0 || map > byte.MaxValue)
                return;
            _userStatics[id] = new UserStaticInfo(id, (ushort)graphic, (ushort)x, (ushort)y,
                (sbyte)Math.Clamp(z, sbyte.MinValue, sbyte.MaxValue), (ushort)Math.Clamp(hue, 0, ushort.MaxValue), (byte)map);
        }
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; 機能 `AddUserStatic`.

#### 5. GetX

`GetX` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetX`.

#### 6. GetY

`GetY` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetY`.

#### 7. GetZ

`GetZ` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public int GetZ(int id) => WithEntity(id, e => e.Z);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetZ`.

#### 8. AddUserStatic

`AddUserStatic` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。この段階で、`AddUserStatic` が呼び出されます。

```csharp
public void AddUserStatic(int id, int graphic, int x, int y, int z, int hue, int map) =>
            Invoke(() => _manager.AddUserStatic(id, graphic, x, y, z, hue, map));
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `AddUserStatic`.

外部コマンドの結果: 作成されたレコードの正の ID。 6 パラメーター形式の場合、負の `graphic`、`x`、`y`、または `map`、および `65535` を超える `graphic` は、`-1` になります。 ID は、`UO.UserStaticExists`、`UO.RemoveUserStatic` に渡すことも、legacy エントリの確認/削除に使用することもできます。返された ID 自体は、静的がサーバー上で表示または適用されることを確認しません。


## 使用例

### ペアを legacy-data として保存します。テキスト StaticItem は、pathfinder の障害を作成しません。

```vb
# ペアを legacy-data として保存します。テキスト StaticItem は、pathfinder の障害を作成しません。
#
# カスタム静的エントリをローカル スクリプト状態に追加します。数値 graphic は、pathfinder
# で障害物をローカルにチェックするために使用されます。オブジェクトはサーバー上に作成されません。番号なしのテキストを使用した 2 つの引数の呼び出しでは、legacy 値が保持され、静的値が
# pathfinder に追加されません。
#
# 肯定的な ID がエントリを作成しました。 6 パラメーター形式の場合、負の `graphic`、`x`、`y`、または `map`、および `65535` を超える `graphic`
# は、`-1` になります。 ID は、`UO.UserStaticExists`、`UO.RemoveUserStatic` に渡すことも、legacy
# エントリの確認/削除に使用することもできます。返された ID 自体は、静的がサーバー上で表示または適用されることを確認しません。

SUB Main()
    # ペアを legacy-data として保存します。テキスト StaticItem は、pathfinder の障害を作成しません。

    # ペアを legacy-data として保存します。テキスト StaticItem は、pathfinder の障害を作成しません。
    VAR legacyId = UO.AddUserStatic('tree', 0)
    UO.Print(CStr(legacyId))
END SUB
```

**パラメーターと実行の説明:**

- ペアを legacy-data として保存します。テキスト StaticItem は、pathfinder の障害を作成しません。

### 現在のマップ上のキャラクターの位置に数値 graphic が追加されます。

```vb
# 現在のマップ上のキャラクターの位置に数値 graphic が追加されます。
#
# カスタム静的エントリをローカル スクリプト状態に追加します。数値 graphic は、pathfinder
# で障害物をローカルにチェックするために使用されます。オブジェクトはサーバー上に作成されません。番号なしのテキストを使用した 2 つの引数の呼び出しでは、legacy 値が保持され、静的値が
# pathfinder に追加されません。
#
# 肯定的な ID がエントリを作成しました。 6 パラメーター形式の場合、負の `graphic`、`x`、`y`、または `map`、および `65535` を超える `graphic`
# は、`-1` になります。 ID は、`UO.UserStaticExists`、`UO.RemoveUserStatic` に渡すことも、legacy
# エントリの確認/削除に使用することもできます。返された ID 自体は、静的がサーバー上で表示または適用されることを確認しません。

SUB Main()
    # 現在のマップ上のキャラクターの位置に数値 graphic が追加されます。

    # 現在のマップ上のキャラクターの位置に数値 graphic が追加されます。
    VAR staticId = UO.AddUserStatic(0x0CCA, UO.GetWorldNum())
    UO.Print(CStr(staticId))
END SUB
```

**パラメーターと実行の説明:**

- 現在のマップ上のキャラクターの位置に数値 graphic が追加されます。

### ローカル static graphic を指定された位置および指定されたマップに明示的に追加します。

```vb
# ローカル static graphic を指定された位置および指定されたマップに明示的に追加します。
#
# カスタム静的エントリをローカル スクリプト状態に追加します。数値 graphic は、pathfinder
# で障害物をローカルにチェックするために使用されます。オブジェクトはサーバー上に作成されません。番号なしのテキストを使用した 2 つの引数の呼び出しでは、legacy 値が保持され、静的値が
# pathfinder に追加されません。
#
# 肯定的な ID がエントリを作成しました。 6 パラメーター形式の場合、負の `graphic`、`x`、`y`、または `map`、および `65535` を超える `graphic`
# は、`-1` になります。 ID は、`UO.UserStaticExists`、`UO.RemoveUserStatic` に渡すことも、legacy
# エントリの確認/削除に使用することもできます。返された ID 自体は、静的がサーバー上で表示または適用されることを確認しません。

SUB Main()
    # ローカル static graphic を指定された位置および指定されたマップに明示的に追加します。

    # ローカル static graphic を指定された位置および指定されたマップに明示的に追加します。
    VAR staticId = UO.AddUserStatic(0x0CCA, UO.GetX(), UO.GetY(), UO.GetZ(), 0, UO.GetWorldNum())
    UO.Print(CStr(staticId))
END SUB
```

**パラメーターと実行の説明:**

- ローカル static graphic を指定された位置および指定されたマップに明示的に追加します。

---

[ru](API-UO-AddUserStatic) · [en](API-UO-AddUserStatic-en) · [uk](API-UO-AddUserStatic-uk) · [de](API-UO-AddUserStatic-de) · [fr](API-UO-AddUserStatic-fr) · [it](API-UO-AddUserStatic-it) · [es](API-UO-AddUserStatic-es) · [zh-tw](API-UO-AddUserStatic-zh-tw) · [ja](API-UO-AddUserStatic-ja) · [ko](API-UO-AddUserStatic-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
