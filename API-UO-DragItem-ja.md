# UO.DragItem

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

特定のアイテムを拾い、それを DropItem の runtime に記憶します。

## 正確な構文

```text
UO.DragItem(ObjID:Any, Count:Any) -> Any
```

## パラメーター

- `ObjID` — 特定の項目/文字の Serial: 数字、hex/10 進数文字列、self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus、または保存された名前 AddObject。これはtypeではありません。オブジェクトはロードされている必要があります。続行する前に、Exists を確認してください。
- `Count` — 1 つのスタック内のユニットの数。 0 または負の値はスタック全体を意味します。ポジティブは利用可能な数量によって制限されます。 MassMove を制限するのはスタックの数ではありません。

## 戻り値

Integer 1 — クライアントは上昇を受け入れました。 0 - 項目が見つからないか、PickUp が失敗しました。 Any 互換性メタデータは、任意の結果タイプを意味するものではありません。これはserialではありません。

論理的な結果です。1 = TRUE、0 = FALSE。VAR result = command(...) で保存した後は IF result = TRUE THEN または IF result = 1 THEN、否定時は IF result = FALSE THEN または IF result = 0 THEN と書けます。TRUE/FALSE に引用符は付けません。一度呼び出して保存してください。再呼び出しは動作を繰り返したり、変更後の状態を読んだりする場合があります。

## 動作

- 両方の引数が必要です。確認を待つ機能は組み込まれていません。 Drag(id,amount,timeout) という形式は、ローカル Picking の期待値を追加します。
- キャプチャが成功したら、アクション DropItem を完了します。マウスで手動で選択した項目は、指定された runtime の DragItem メモリを設定しません。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteClientApiCompatibility

特定のアイテムを拾い、それを DropItem および runtime に記憶します。この段階で、`DragItem` が呼び出されます。両方の引数が必要です。確認を待つ機能は組み込まれていません。 Drag(id,amount,timeout) という形式は、ローカル Picking の期待値を追加します。キャプチャが成功したら、アクション DropItem を完了します。マウスで手動で選択した項目は、指定された runtime の DragItem メモリを設定しません。

```csharp
case "dragitem": return new InjectionValue(bridge.DragItem(Arg(0), Arg(1)));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. DragItem

`DragItem` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public int DragItem(int id, int amount)
        {
            bool picked = Invoke(() =>
            {
                Item item = _world.Items.Get((uint)id);
                if (item == null) return false;
                ushort moveAmount = amount <= 0 ? item.Amount : (ushort)Math.Min(item.Amount, amount);
                return GameActions.PickUp(_world, item.Serial, 0, 0, moveAmount);
            });
            _draggedItem = picked ? id : 0;
            return picked ? 1 : 0;
        }
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `DragItem`.

外部コマンドの結果: Integer 1 - クライアントは上昇を受け入れました。 0 - 項目が見つからないか、PickUp が失敗しました。 Any 互換性メタデータは、任意の結果タイプを意味するものではありません。これはserialではありません。


## 使用例

### スタック全体を上げる

```vb
# スタック全体を上げる
#
# 特定のアイテムを拾い、それを DropItem の runtime に記憶します。
#
# Integer 1 — クライアントは上昇を受け入れました。 0 - 項目が見つからないか、PickUp が失敗しました。 Any
# 互換性メタデータは、任意の結果タイプを意味するものではありません。これはserialではありません。
#
# 論理的な結果です。1 = TRUE、0 = FALSE。VAR result = command(...) で保存した後は IF result = TRUE THEN または IF
# result = 1 THEN、否定時は IF result = FALSE THEN または IF result = 0 THEN と書けます。TRUE/FALSE
# に引用符は付けません。一度呼び出して保存してください。再呼び出しは動作を繰り返したり、変更後の状態を読んだりする場合があります。

SUB Main()
    # ObjID=loot から AddObject、Count=0 - スタック全体。
    # 2番目のチームは同じ拾ったアイテムをドロップします。

    # ObjID=loot から AddObject、Count=0 - スタック全体。
    IF UO.DragItem('loot', 0) THEN
        VAR ok = UO.DropItem('backpack', -1, -1, 0)
    END IF
END SUB
```

**パラメーターと実行の説明:**

- ObjID=loot から AddObject、Count=0 - スタック全体。
- 2番目のチームは同じ拾ったアイテムをドロップします。

### ユニットを5つ育てる

```vb
# ユニットを5つ育てる
#
# 特定のアイテムを拾い、それを DropItem の runtime に記憶します。
#
# Integer 1 — クライアントは上昇を受け入れました。 0 - 項目が見つからないか、PickUp が失敗しました。 Any
# 互換性メタデータは、任意の結果タイプを意味するものではありません。これはserialではありません。
#
# 論理的な結果です。1 = TRUE、0 = FALSE。VAR result = command(...) で保存した後は IF result = TRUE THEN または IF
# result = 1 THEN、否定時は IF result = FALSE THEN または IF result = 0 THEN と書けます。TRUE/FALSE
# に引用符は付けません。一度呼び出して保存してください。再呼び出しは動作を繰り返したり、変更後の状態を読んだりする場合があります。

SUB Main()
    # ObjID を serial に置き換えます。 Count=5 は、同じスタックのユニットを指します。
    # 44/55 の場所はバックパックのガンプ内にあります。

    # ObjID を serial に置き換えます。 Count=5 は、同じスタックのユニットを指します。
    IF UO.DragItem(0x40001234, 5) THEN
        VAR ok = UO.DropItem('backpack', 44, 55, 0)
    END IF
END SUB
```

**パラメーターと実行の説明:**

- ObjID を serial に置き換えます。 Count=5 は、同じスタックのユニットを指します。
- 44/55 の場所はバックパックのガンプ内にあります。

### 失敗したキャプチャを表示

```vb
# 失敗したキャプチャを表示
#
# 特定のアイテムを拾い、それを DropItem の runtime に記憶します。
#
# Integer 1 — クライアントは上昇を受け入れました。 0 - 項目が見つからないか、PickUp が失敗しました。 Any
# 互換性メタデータは、任意の結果タイプを意味するものではありません。これはserialではありません。
#
# 論理的な結果です。1 = TRUE、0 = FALSE。VAR result = command(...) で保存した後は IF result = TRUE THEN または IF
# result = 1 THEN、否定時は IF result = FALSE THEN または IF result = 0 THEN と書けます。TRUE/FALSE
# に引用符は付けません。一度呼び出して保存してください。再呼び出しは動作を繰り返したり、変更後の状態を読んだりする場合があります。

SUB Main()
    # picked — Integer 1/0.
    # キャプチャが失敗した後は、DropItem を呼び出さないでください。カーソルは別のアクティビティに属している可能性があります。

    # picked — Integer 1/0.
    VAR picked = UO.DragItem('loot', 0)
    IF picked = 0 THEN
        UO.Print('Item was not picked up')
    ELSE
        VAR ok = UO.DropItem('backpack', -1, -1, 0)
    END IF
END SUB
```

**パラメーターと実行の説明:**

- picked — Integer 1/0.
- キャプチャが失敗した後は、DropItem を呼び出さないでください。カーソルは別のアクティビティに属している可能性があります。

---

[ru](API-UO-DragItem) · [en](API-UO-DragItem-en) · [uk](API-UO-DragItem-uk) · [de](API-UO-DragItem-de) · [fr](API-UO-DragItem-fr) · [it](API-UO-DragItem-it) · [es](API-UO-DragItem-es) · [zh-tw](API-UO-DragItem-zh-tw) · [ja](API-UO-DragItem-ja) · [ko](API-UO-DragItem-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
