# UO.DropItem

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

同じ runtime 内の Drag/DragItem によって以前に正常に取得されたアイテムをリセットします。

## 正確な構文

```text
UO.DropItem(MoveIntoID:Any, X:Any, Y:Any, Z:Any) -> Any
```

## パラメーター

- `MoveIntoID` — 宛先 Serial、backpack、またはセット名 AddObject。 0という数字は地球を意味します。 self ではなく backpack を使用する: この低レベルの引数は、self を serial 文字に解決します。
- `X` — コンテナの場合 - ガンプ内の場所 (-1/65535 自動的に)。地球のために - 世界X。
- `Y` — コンテナの場合 - ガンプ内の場所 (-1/65535 自動的に)。地球のために - 世界Y。
- `Z` — 落下高さ;コンテナ内では通常 0、地上では実際のポイントは Z です。

## 戻り値

Integer 1 - リセットが送信され、カーソルは Dropped とマークされます。 0 - 成功した DragItem が存在しないか、カーソルが変更されているか使用できないか、または割り当てが無効です。 Any 互換性メタデータによってこの結果は変わりません。これは数量や serial ではありません。

論理的な結果です。1 = TRUE、0 = FALSE。VAR result = command(...) で保存した後は IF result = TRUE THEN または IF result = 1 THEN、否定時は IF result = FALSE THEN または IF result = 0 THEN と書けます。TRUE/FALSE に引用符は付けません。一度呼び出して保存してください。再呼び出しは動作を繰り返したり、変更後の状態を読んだりする場合があります。

## 動作

- 4 つの引数はすべて必須です。このオプションはアイテムを再取得しません。 Drop および MoveItem は、serial 経由で完全な転送を実行します。
- 保持しているのがこのruntimeに記憶されているオブジェクトであることが確認されます。他人が持って行った物や手で持った物は、誤って落としてはいけません。
- 送信後、キャプチャメモリはクリアされます。 GrabDelay を設定すると、スクリプト フローに一時停止が追加されます。復帰後にサーバー障害が発生する可能性があります。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteClientApiCompatibility

同じ runtime 内の Drag/DragItem によって以前に正常に取得されたアイテムをリセットします。この段階で、`DropDraggedItem` が呼び出されます。 4 つの引数はすべて必須です。このオプションはアイテムを再取得しません。 Drop および MoveItem は、serial 経由で完全な転送を実行します。保持しているのはこのruntimeに記憶されているオブジェクトであることが確認されます。他人が持って行った物や手で持った物は、誤って落としてはいけません。送信後、キャプチャメモリはクリアされます。 GrabDelay をインストールすると、スクリプト フローに一時停止が追加されます。復帰後にサーバー障害が発生する可能性があります。

```csharp
case "dropitem": return new InjectionValue(bridge.DropDraggedItem(Arg(0), Arg(1), Arg(2), Arg(3)));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. DropDraggedItem

`DropDraggedItem` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。この段階で、`Get` が呼び出されます。 `GrabDelay` のステータスが読み取られるか変更されます。

```csharp
public int DropDraggedItem(int targetContainerId, int x, int y, int z)
        {
            int item = _draggedItem;
            if (item == 0)
            {
                Error("UO.DropItem: DragItem must successfully pick up an item first.");
                return 0;
            }
            bool dropped = Invoke(() =>
            {
                var hold = Client.UO?.World?.ItemHold;
                if (hold == null || !hold.Enabled || hold.Serial != (uint)item || hold.IsFixedPosition
                    || targetContainerId == item
                    || (targetContainerId > 0 && _world.Get((uint)targetContainerId) == null))
                    return false;
                GameActions.DropItem((uint)item, x, y, z, (uint)Math.Max(0, targetContainerId));
                return hold.Dropped;
            });
            if (dropped) _draggedItem = 0;
            if (dropped && State.GrabDelay > 0)
                Wait(State.GrabDelay);
            return dropped ? 1 : 0;
        }
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `DropDraggedItem`.

外部コマンドの結果: Integer 1 - リセットが送信され、カーソルは Dropped とマークされます。 0 - 成功した DragItem が存在しないか、カーソルが変更されているか使用できないか、または割り当てが無効です。 Any 互換性メタデータはこの結果を変更しません。これは数量や serial ではありません。


## 使用例

### バックパックへの自動配置

```vb
# バックパックへの自動配置
#
# 同じ runtime 内の Drag/DragItem によって以前に正常に取得されたアイテムをリセットします。
#
# Integer 1 - リセットが送信され、カーソルは Dropped とマークされます。 0 - 成功した DragItem
# が存在しないか、カーソルが変更されているか使用できないか、または割り当てが無効です。 Any 互換性メタデータによってこの結果は変わりません。これは数量や serial ではありません。
#
# 論理的な結果です。1 = TRUE、0 = FALSE。VAR result = command(...) で保存した後は IF result = TRUE THEN または IF
# result = 1 THEN、否定時は IF result = FALSE THEN または IF result = 0 THEN と書けます。TRUE/FALSE
# に引用符は付けません。一度呼び出して保存してください。再呼び出しは動作を繰り返したり、変更後の状態を読んだりする場合があります。

SUB Main()
    # MoveIntoID=backpack, X/Y=-1, Z=0.
    # キャプチャが成功したことはリリース前に検証されます。

    # MoveIntoID=backpack, X/Y=-1, Z=0.
    IF UO.DragItem('loot', 0) THEN
        VAR ok = UO.DropItem('backpack', -1, -1, 0)
    END IF
END SUB
```

**パラメーターと実行の説明:**

- MoveIntoID=backpack, X/Y=-1, Z=0.
- キャプチャが成功したことはリリース前に検証されます。

### 胸の中の空間

```vb
# 胸の中の空間
#
# 同じ runtime 内の Drag/DragItem によって以前に正常に取得されたアイテムをリセットします。
#
# Integer 1 - リセットが送信され、カーソルは Dropped とマークされます。 0 - 成功した DragItem
# が存在しないか、カーソルが変更されているか使用できないか、または割り当てが無効です。 Any 互換性メタデータによってこの結果は変わりません。これは数量や serial ではありません。
#
# 論理的な結果です。1 = TRUE、0 = FALSE。VAR result = command(...) で保存した後は IF result = TRUE THEN または IF
# result = 1 THEN、否定時は IF result = FALSE THEN または IF result = 0 THEN と書けます。TRUE/FALSE
# に引用符は付けません。一度呼び出して保存してください。再呼び出しは動作を繰り返したり、変更後の状態を読んだりする場合があります。

SUB Main()
    # chest は AddObject によって指定されます。 X=60/Y=70 - 彼のガンプの座標。
    # amount=10 は Drag を指します。DropItem には独自の数量がありません。

    # chest は AddObject によって指定されます。 X=60/Y=70 - 彼のガンプの座標。
    IF UO.Drag('loot', 10) THEN
        VAR ok = UO.DropItem('chest', 60, 70, 0)
    END IF
END SUB
```

**パラメーターと実行の説明:**

- chest は AddObject によって指定されます。 X=60/Y=70 - 彼のガンプの座標。
- amount=10 は Drag を指します。DropItem には独自の数量がありません。

### キャラクターの下の地面に置きます

```vb
# キャラクターの下の地面に置きます
#
# 同じ runtime 内の Drag/DragItem によって以前に正常に取得されたアイテムをリセットします。
#
# Integer 1 - リセットが送信され、カーソルは Dropped とマークされます。 0 - 成功した DragItem
# が存在しないか、カーソルが変更されているか使用できないか、または割り当てが無効です。 Any 互換性メタデータによってこの結果は変わりません。これは数量や serial ではありません。
#
# 論理的な結果です。1 = TRUE、0 = FALSE。VAR result = command(...) で保存した後は IF result = TRUE THEN または IF
# result = 1 THEN、否定時は IF result = FALSE THEN または IF result = 0 THEN と書けます。TRUE/FALSE
# に引用符は付けません。一度呼び出して保存してください。再呼び出しは動作を繰り返したり、変更後の状態を読んだりする場合があります。

SUB Main()
    # MoveIntoID=0 は明らかに土地を選択しています。
    # X/Y/Z はワールド ポイントであり、コンテナ座標ではありません。

    # MoveIntoID=0 は明らかに土地を選択しています。
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR z = UO.GetZ()
    IF UO.DragItem('loot', 0) THEN
        VAR ok = UO.DropItem(0, x, y, z)
    END IF
END SUB
```

**パラメーターと実行の説明:**

- MoveIntoID=0 は明らかに土地を選択しています。
- X/Y/Z はワールド ポイントであり、コンテナ座標ではありません。

---

[ru](API-UO-DropItem) · [en](API-UO-DropItem-en) · [uk](API-UO-DropItem-uk) · [de](API-UO-DropItem-de) · [fr](API-UO-DropItem-fr) · [it](API-UO-DropItem-it) · [es](API-UO-DropItem-es) · [zh-tw](API-UO-DropItem-zh-tw) · [ja](API-UO-DropItem-ja) · [ko](API-UO-DropItem-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
