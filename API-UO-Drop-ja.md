# UO.Drop

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

指定されたアイテムの完全な転送を実行します。デフォルトでは、キャラクターの下の地面に転送されます。

## 正確な構文

```text
UO.Drop(ObjID:Any, Count:Any, X:Any, Y:Any, Z:Any) -> Any
UO.Drop(object:Any) -> Integer
UO.Drop(object:Any, count:Any) -> Integer
UO.Drop(object:Any, count:Any, destination:Any) -> Integer
```

## パラメーター

- `object` — 特定の項目/文字の Serial: 数字、hex/10 進数文字列、self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus、または保存された名前 AddObject。これはtypeではありません。オブジェクトはロードされている必要があります。続行する前に、Exists を確認してください。
- `ObjID` — 特定の項目/文字の Serial: 数字、hex/10 進数文字列、self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus、または保存された名前 AddObject。これはtypeではありません。オブジェクトはロードされている必要があります。続行する前に、Exists を確認してください。
- `count` — 1 つのスタック内のユニットの数。 0 または負の値はスタック全体を意味します。ポジティブは利用可能な数量によって制限されます。 MassMove を制限するのはスタックの数ではありません。 count を省略した短い形式では、0 と同じになります。
- `Count` — 1 つのスタック内のユニットの数。 0 または負の値はスタック全体を意味します。ポジティブは利用可能な数量によって制限されます。 MassMove を制限するのはスタックの数ではありません。 count を省略した短い形式では、0 と同じになります。
- `destination` — 3 つの引数を持つ形式の場合のみ: Serial コンテナーまたはセット名 AddObject。 backpack/self/my はバックパックを選択し、receiving/catchbag ～ SetCatchBag はバックパックなしを選択します。 lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus は、正しいコンテナーに解決された場合に有効です。 ground または 0 は明らかに土地を選択します。 -1は以前のバックパックセレクターです。不明な名前または指定されていない名前を指定すると、アイテムがキャプチャされる前にエラーが発生します。宛先引数を指定しないと、バックパックが使用されます。
- `X` — 5 引数形式のみ: 世界 X 地球上の目的地。
- `Y` — 5 つの引数形式の場合は World Y。
- `Z` — 5 引数形式のワールド高さ。

## 戻り値

Integer 1 - 完全な転送リクエストがクライアントによって受け入れられました。 0 - 失敗しました。 5 つの引数の互換性のあるフォームには Any のメタデータがありますが、実際には Integer 1/0 も返します。これは以前に取得した DragItem へのリセットではありません。それには DropItem を使用してください。

論理的な結果です。1 = TRUE、0 = FALSE。VAR result = command(...) で保存した後は IF result = TRUE THEN または IF result = 1 THEN、否定時は IF result = FALSE THEN または IF result = 0 THEN と書けます。TRUE/FALSE に引用符は付けません。一度呼び出して保存してください。再呼び出しは動作を繰り返したり、変更後の状態を読んだりする場合があります。

## 動作

- 1、2、3、5 引数を使用して登録されたフォーム。引数が 4 つある形式はありません。
- Drop(item) はスタック全体をその下の地面に転送します。 Drop(item,count) は単位を指定します。 Drop(item,count,destination) はコンテナーを許可します。
- Drop(item,count,X,Y,Z) は常に土地を意味します。ガンプ座標を持つコンテナーの場合は、MoveItem を使用します。
- 制限の解除、DropCheckCoord、サーバーチェックが適用されます。チームは納品の個別の確認を待ちません。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteLegacyManualAlias

指定されたアイテムの完全な転送を実行します。デフォルトでは、キャラクターの下の地面に転送されます。 1、2、3、および 5 引数を使用して登録されたフォーム。引数が 4 つある形式はありません。 Drop(item) はスタック全体をその下の地面に転送します。 Drop(item,count) は単位を指定します。 Drop(item,count,destination) はコンテナーを許可します。 Drop(item,count,X,Y,Z) は常に土地を意味します。ガンプ座標を持つコンテナーの場合は、MoveItem を使用します。解除制限、DropCheckCoord、サーバーチェックが適用されます。チームは納品の個別の確認を待ちません。

```csharp
case "drop":
                    if (arguments.Length > 0)
                        return new InjectionValue(MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, arguments.Length > 2 ? arguments[2] : new InjectionValue("ground")));
                    return InjectionValue.False;
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteLegacyManualAlias`.

#### 2. ExecuteClientApiCompatibility

`ExecuteClientApiCompatibility` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
case "drop": return new InjectionValue(MoveItemChecked(Arg(0), Arg(1), 0, Arg(2), Arg(3), Arg(4)) ? 1 : 0);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 3. MoveItemChecked

`MoveItemChecked` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。この段階では、`GetX`、`GetY`、`MoveItem` が呼び出されます。 `DropCheckCoord` のステータスが読み取られるか変更されます。

```csharp
private bool MoveItemChecked(int id, int amount, int targetContainer, int x, int y, int z)
        {
            if (id == 0)
                return false;
            if (targetContainer == 0 && state.DropCheckCoord != 0)
            {
                int playerX = bridge.GetX(bridge.Self);
                int playerY = bridge.GetY(bridge.Self);
                if (Math.Max(Math.Abs(x - playerX), Math.Abs(y - playerY)) > 2)
                {
                    SystemMessage("Drop cancelled: destination is more than 2 tiles away (DropCheckCoord is enabled).");
                    return false;
                }
            }

            return bridge.MoveItem(id, amount, targetContainer, x, y, z) != 0;
        }
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `MoveItemChecked`.

#### 4. GetX

`GetX` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetX`.

#### 5. GetY

`GetY` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetY`.

#### 6. MoveItem

`MoveItem` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
return MoveItem(id, amount, destination);
        }
        public int MoveItem(int id, int amount, int targetContainerId)
        {
            bool moved = Invoke(() =>
            {
                // Keep the implicit grab-bag default for bridge callers, but never
                // silently redirect an explicitly requested missing destination.
                int destination = targetContainerId;
                if (destination == 0)
                    destination = (int)(ProfileManager.CurrentProfile?.GrabBagSerial ?? 0);
                if (destination == 0)
                    destination = (int)(_world.Player?.FindItemByLayer(Layer.Backpack)?.Serial ?? 0);
                return destination != 0 && TryMoveItemRequest(id, amount, destination, -1, -1, 0);
            }
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `MoveItem`.

#### 7. MoveItem

`MoveItem` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。 `GrabDelay` のステータスが読み取られるか変更されます。

```csharp
public int MoveItem(int id, int amount, int targetContainerId)
        {
            bool moved = Invoke(() =>
            {
                // Keep the implicit grab-bag default for bridge callers, but never
                // silently redirect an explicitly requested missing destination.
                int destination = targetContainerId;
                if (destination == 0)
                    destination = (int)(ProfileManager.CurrentProfile?.GrabBagSerial ?? 0);
                if (destination == 0)
                    destination = (int)(_world.Player?.FindItemByLayer(Layer.Backpack)?.Serial ?? 0);
                return destination != 0 && TryMoveItemRequest(id, amount, destination, -1, -1, 0);
            });
            if (moved && State.GrabDelay > 0)
            {
                Wait(State.GrabDelay);
            }
            return moved ? 1 : 0;
        }
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `MoveItem`.

#### 8. MoveItem

`MoveItem` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。 `GrabDelay` のステータスが読み取られるか変更されます。

```csharp
public int MoveItem(int id, int amount, int targetContainerId, int x, int y, int z)
        {
            bool moved = Invoke(() => TryMoveItemRequest(id, amount, targetContainerId, x, y, z));
            if (moved && State.GrabDelay > 0)
            {
                Wait(State.GrabDelay);
            }
            return moved ? 1 : 0;
        }
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `MoveItem`.

外部コマンドの結果: Integer 1 - 完全な転送要求がクライアントによって受け入れられました。 0 - 失敗しました。 5 つの引数の互換性のあるフォームには Any のメタデータがありますが、実際には Integer 1/0 も返します。これは以前に取得した DragItem へのリセットではありません。それには DropItem を使用してください。


## 使用例

### スタック全体があなたの足元にあります

```vb
# スタック全体があなたの足元にあります
#
# 指定されたアイテムの完全な転送を実行します。デフォルトでは、キャラクターの下の地面に転送されます。
#
# Integer 1 - 完全な転送リクエストがクライアントによって受け入れられました。 0 - 失敗しました。 5 つの引数の互換性のあるフォームには Any
# のメタデータがありますが、実際には Integer 1/0 も返します。これは以前に取得した DragItem へのリセットではありません。それには DropItem を使用してください。
#
# 論理的な結果です。1 = TRUE、0 = FALSE。VAR result = command(...) で保存した後は IF result = TRUE THEN または IF
# result = 1 THEN、否定時は IF result = FALSE THEN または IF result = 0 THEN と書けます。TRUE/FALSE
# に引用符は付けません。一度呼び出して保存してください。再呼び出しは動作を繰り返したり、変更後の状態を読んだりする場合があります。

SUB Main()
    # デフォルトでは、object=loot (AddObject 経由)、count=0。
    # 目的地 - 地面上のキャラクターの現在のポイント。

    # デフォルトでは、object=loot (AddObject 経由)、count=0。
    VAR ok = UO.Drop('loot')
END SUB
```

**パラメーターと実行の説明:**

- デフォルトでは、object=loot (AddObject 経由)、count=0。
- 目的地 - 地面上のキャラクターの現在のポイント。

### バックパックに 5 つのユニット

```vb
# バックパックに 5 つのユニット
#
# 指定されたアイテムの完全な転送を実行します。デフォルトでは、キャラクターの下の地面に転送されます。
#
# Integer 1 - 完全な転送リクエストがクライアントによって受け入れられました。 0 - 失敗しました。 5 つの引数の互換性のあるフォームには Any
# のメタデータがありますが、実際には Integer 1/0 も返します。これは以前に取得した DragItem へのリセットではありません。それには DropItem を使用してください。
#
# 論理的な結果です。1 = TRUE、0 = FALSE。VAR result = command(...) で保存した後は IF result = TRUE THEN または IF
# result = 1 THEN、否定時は IF result = FALSE THEN または IF result = 0 THEN と書けます。TRUE/FALSE
# に引用符は付けません。一度呼び出して保存してください。再呼び出しは動作を繰り返したり、変更後の状態を読んだりする場合があります。

SUB Main()
    # count=5 単位の 1 スタック。 destination=backpack。
    # ここの 3 番目の引数は X ではなくコンテナです。

    # count=5 単位の 1 スタック。 destination=backpack。
    VAR ok = UO.Drop('loot', 5, 'backpack')
END SUB
```

**パラメーターと実行の説明:**

- count=5 単位の 1 スタック。 destination=backpack。
- ここの 3 番目の引数は X ではなくコンテナです。

### 地面上の明確な点

```vb
# 地面上の明確な点
#
# 指定されたアイテムの完全な転送を実行します。デフォルトでは、キャラクターの下の地面に転送されます。
#
# Integer 1 - 完全な転送リクエストがクライアントによって受け入れられました。 0 - 失敗しました。 5 つの引数の互換性のあるフォームには Any
# のメタデータがありますが、実際には Integer 1/0 も返します。これは以前に取得した DragItem へのリセットではありません。それには DropItem を使用してください。
#
# 論理的な結果です。1 = TRUE、0 = FALSE。VAR result = command(...) で保存した後は IF result = TRUE THEN または IF
# result = 1 THEN、否定時は IF result = FALSE THEN または IF result = 0 THEN と書けます。TRUE/FALSE
# に引用符は付けません。一度呼び出して保存してください。再呼び出しは動作を繰り返したり、変更後の状態を読んだりする場合があります。

SUB Main()
    # ObjID を serial に置き換えます。 Count=0 スタック全体。 X/Y/Z=1445/1690/0。
    # このフォームの場合、3 番目の値は X です。予備の Drag は必要ありません。

    # ObjID を serial に置き換えます。 Count=0 スタック全体。 X/Y/Z=1445/1690/0。
    VAR ok = UO.Drop(0x40001234, 0, 1445, 1690, 0)
END SUB
```

**パラメーターと実行の説明:**

- ObjID を serial に置き換えます。 Count=0 スタック全体。 X/Y/Z=1445/1690/0。
- このフォームの場合、3 番目の値は X です。予備の Drag は必要ありません。

---

[ru](API-UO-Drop) · [en](API-UO-Drop-en) · [uk](API-UO-Drop-uk) · [de](API-UO-Drop-de) · [fr](API-UO-Drop-fr) · [it](API-UO-Drop-it) · [es](API-UO-Drop-es) · [zh-tw](API-UO-Drop-zh-tw) · [ja](API-UO-Drop-ja) · [ko](API-UO-Drop-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
