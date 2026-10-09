# UO.FindCount

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

検索結果の個数、または ID で指定したスタックの数量を読みます。

## 正確な構文

```text
UO.FindCount() -> Integer
UO.FindCount(id:Any) -> Integer
```

## パラメーター

- `id` — FindCount でのみ省略可能。アイテムの serial：Integer、10 進／16 進文字列、lasttarget、lastobject、backpack、または AddObject 名。graphic/type でなく ID を渡します。未知の名前は 0。self はキャラクターなのでここでは 0。省略すると検索オブジェクト数を読みます。

## 戻り値

Integer — FindCount() は見つかったオブジェクト数です。一つのスタックは一つの item と数えます。FindCount(id) はそのアイテムの現在の Amount。未知／削除済み ID とキャラクターでは 0。非スタック品は通常 Amount=1。ID、type、Boolean ではありません。

## 動作

- 通常の FindType（引数 1–5 個）、FindTypeEx、Count/CountEx/CountGround はこのスクリプトの検索結果を置き換えます。一致なしなら結果を空にします。再検索後も必要な値は先に保存します。
- これらの呼び出しは検索、容器の開閉、移動、パケット送信を行わず、クライアントが読み込んだデータを使います。FindCount(id) は事前の検索を必要とせず、その結果も変更しません。
- FindItem/FindCount()/FindFullQuantity は検索時の記録です。FindQuantity と FindCount(id) は現在の数量を読むため、検索後の変更や消失が反映されます。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. FindCount

ID が渡された場合、指定されたスタック内の 1 の数を読み取ります。引数のない形式は、最後の検索のオブジェクトの数という別の意味を保持します。この段階で、`FindCount` が呼び出されます。 FindCount(id) は、GetQuantity(id) を読み取るのと同等で、検索をトリガーせず、FindItem/FindCount()/FindFullQuantity/GetFoundItems を変更しません。 ID は、type ではなく、特定のアイテムの serial を意味します。数量の変更は、次の FindCount(id) の呼び出しに反映されます。削除されたアイテムの数量は 0 です。別のスタックは自動的に検索されません。引数なしの元の互換性は維持されます。FindCount() はオブジェクトをカウントします。 Stealth のヘルプ:  ; FindQuantity() は見つかった 1 つのスタックを読み取り、FindFullQuantity() は最後の検索からのスタックを合計します。データは、このスクリプトの最後の通常検索に属します。 FindType と 1 ～ 5 引数、FindTypeEx、Count/CountEx/CountGround は結果を置き換えます。このスナップショットを変更するために、高度なフィルター処理された文字コマンドは必要ありません。一致するものがない新しい検索では、FindItem、FindCount、および FindFullQuantity がリセットされ、GetFoundItems がクリアされます。結果を単独で読み取るだけでは、新しい検索はトリガーされません。

```csharp
public int FindCount() => bridge.FindCount();
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `FindCount`.

#### 2. FindCount

`FindCount` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。この段階で、`GetQuantity` が呼び出されます。

```csharp
public int FindCount(InjectionValue id) => bridge.GetQuantity(GetObject(id));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `FindCount`.

#### 3. FindCount

`FindCount` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public int FindCount() => _findCount;
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `FindCount`.

#### 4. GetQuantity

`GetQuantity` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public int GetQuantity(int id) => Invoke(() => _world.Items.Get((uint)id) is Item item && !item.IsDestroyed ? item.Amount : 0);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetQuantity`.

外部コマンドの結果: Integer: FindCount(id) - 指定されたスタック内のユニット数 (Amount);通常の単一項目の場合は 1、不明または削除された項目、誤ったエイリアス、または Mobile の場合は 0 になります。 ID のない FindCount() は、最後の検索でのオブジェクトの数です。Amount に関係なく、1 つのスタックが 1 つのオブジェクトとみなされます。たとえば、20、50、100 の 3 つのスタック: FindCount()=3、FindCount(2 番目のスタックの ID)=50、FindFullQuantity()=170。


## 使用例

### 金貨の検索を読む

```vb
# 金貨の検索を読む
#
# 検索結果の個数、または ID で指定したスタックの数量を読みます。
#
# Integer — FindCount() は見つかったオブジェクト数です。一つのスタックは一つの item と数えます。FindCount(id) はそのアイテムの現在の
# Amount。未知／削除済み ID とキャラクターでは 0。非スタック品は通常 Amount=1。ID、type、Boolean ではありません。

SUB Main()
    # type=0x0EED は金貨、color=-1 は任意の色です。この形式の FindType の backpack はバックパック直下を選択します。value に結果を保存し、STR
    # で文字列表示します。

    UO.FindType(0x0EED, -1, 'backpack')
    VAR value = UO.FindCount()
    UO.Print(STR(value))
END SUB
```

**パラメーターと実行の説明:**

- type=0x0EED は金貨、color=-1 は任意の色です。この形式の FindType の backpack はバックパック直下を選択します。value に結果を保存し、STR で文字列表示します。

### オブジェクト数、スタック、合計を比較

```vb
# オブジェクト数、スタック、合計を比較
#
# 検索結果の個数、または ID で指定したスタックの数量を読みます。
#
# Integer — FindCount() は見つかったオブジェクト数です。一つのスタックは一つの item と数えます。FindCount(id) はそのアイテムの現在の
# Amount。未知／削除済み ID とキャラクターでは 0。非スタック品は通常 Amount=1。ID、type、Boolean ではありません。

SUB Main()
    # 四つとも同じ検索の後に読みます。50 個のスタックが二つなら、個数=2、最初のスタック=50、合計=100。FindItem は最初のスタック固有の ID で、type ではありません。

    UO.FindType(0x0EED, -1, 'backpack')
    UO.Print(STR(UO.FindCount()))
    UO.Print(STR(UO.FindQuantity()))
    UO.Print(STR(UO.FindFullQuantity()))
    UO.Print('0x' + Hex(UO.FindItem()))
END SUB
```

**パラメーターと実行の説明:**

- 四つとも同じ検索の後に読みます。50 個のスタックが二つなら、個数=2、最初のスタック=50、合計=100。FindItem は最初のスタック固有の ID で、type ではありません。

### 別の検索の前に値を保存

```vb
# 別の検索の前に値を保存
#
# 検索結果の個数、または ID で指定したスタックの数量を読みます。
#
# Integer — FindCount() は見つかったオブジェクト数です。一つのスタックは一つの item と数えます。FindCount(id) はそのアイテムの現在の
# Amount。未知／削除済み ID とキャラクターでは 0。非スタック品は通常 Amount=1。ID、type、Boolean ではありません。

SUB Main()
    # 最初の type は金貨、0x0F7A は別の試薬です。二度目の FindType が検索結果を置き換えます。saved は古い値を保ち、最後の読み取りは新しい結果を使います。

    UO.FindType(0x0EED, -1, 'backpack')
    VAR saved = UO.FindCount()
    UO.FindType(0x0F7A, -1, 'backpack')
    UO.Print(STR(saved))
    UO.Print(STR(UO.FindCount()))
END SUB
```

**パラメーターと実行の説明:**

- 最初の type は金貨、0x0F7A は別の試薬です。二度目の FindType が検索結果を置き換えます。saved は古い値を保ち、最後の読み取りは新しい結果を使います。

### ID から直接数量を読む

```vb
# ID から直接数量を読む
#
# 検索結果の個数、または ID で指定したスタックの数量を読みます。
#
# Integer — FindCount() は見つかったオブジェクト数です。一つのスタックは一つの item と数えます。FindCount(id) はそのアイテムの現在の
# Amount。未知／削除済み ID とキャラクターでは 0。非スタック品は通常 Amount=1。ID、type、Boolean ではありません。

SUB Main()
    # lasttarget はゲーム内で選択済みのアイテムを指す必要があります。新しいターゲットカーソルは出ません。FindCount(id) は現在のスタックを読み、対象がなければ 0
    # を返し、検索結果を保持します。

    VAR id = lasttarget
    VAR amount = UO.FindCount(id)
    UO.Print(STR(amount))
END SUB
```

**パラメーターと実行の説明:**

- lasttarget はゲーム内で選択済みのアイテムを指す必要があります。新しいターゲットカーソルは出ません。FindCount(id) は現在のスタックを読み、対象がなければ 0 を返し、検索結果を保持します。

---

[ru](API-UO-FindCount) · [en](API-UO-FindCount-en) · [uk](API-UO-FindCount-uk) · [de](API-UO-FindCount-de) · [fr](API-UO-FindCount-fr) · [it](API-UO-FindCount-it) · [es](API-UO-FindCount-es) · [zh-tw](API-UO-FindCount-zh-tw) · [ja](API-UO-FindCount-ja) · [ko](API-UO-FindCount-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
