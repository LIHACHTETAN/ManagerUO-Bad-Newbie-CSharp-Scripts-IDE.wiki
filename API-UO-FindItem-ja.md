# UO.FindItem

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

直前の検索で最初に見つかったオブジェクトの serial を読みます。

## 正確な構文

```text
UO.FindItem() -> Any
```

## パラメーター

引数はありません。

## 戻り値

Integer — 最初のオブジェクトの serial/ID。結果がなければ 0。graphic/type ではありません。FindType と異なり、16 進文字列ではなく数値を返します。

## 動作

- 通常の FindType（引数 1–5 個）、FindTypeEx、Count/CountEx/CountGround はこのスクリプトの検索結果を置き換えます。一致なしなら結果を空にします。再検索後も必要な値は先に保存します。
- これらの呼び出しは検索、容器の開閉、移動、パケット送信を行わず、クライアントが読み込んだデータを使います。FindCount(id) は事前の検索を必要とせず、その結果も変更しません。
- FindItem/FindCount()/FindFullQuantity は検索時の記録です。FindQuantity と FindCount(id) は現在の数量を読むため、検索後の変更や消失が反映されます。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteClientApiCompatibility

最後の通常検索の最初の結果の serial を読み取ります。データは、このスクリプトの最後の通常検索に属します。 FindType と 1 ～ 5 引数、FindTypeEx、Count/CountEx/CountGround は結果を置き換えます。このスナップショットを変更するために、高度なフィルター処理された文字コマンドは必要ありません。一致しない新しい検索では、FindItem、FindCount、および FindFullQuantity がリセットされ、GetFoundItems がクリアされます。結果を単独で読み取るだけでは、新しい検索はトリガーされません。

```csharp
case "finditem": return new InjectionValue(bridge.FindItem);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

外部コマンドの結果: Integer - 最初に見つかったオブジェクトの serial/ID、結果がない場合は 0。これは数値 serial ですが、FindType は hex 文字列または空の文字列を返します。 type を返しません。


## 使用例

### 金貨の検索を読む

```vb
# 金貨の検索を読む
#
# 直前の検索で最初に見つかったオブジェクトの serial を読みます。
#
# Integer — 最初のオブジェクトの serial/ID。結果がなければ 0。graphic/type ではありません。FindType と異なり、16
# 進文字列ではなく数値を返します。

SUB Main()
    # type=0x0EED は金貨、color=-1 は任意の色です。この形式の FindType の backpack はバックパック直下を選択します。value に結果を保存し、STR
    # で文字列表示します。

    UO.FindType(0x0EED, -1, 'backpack')
    VAR value = UO.FindItem()
    UO.Print(STR(value))
END SUB
```

**パラメーターと実行の説明:**

- type=0x0EED は金貨、color=-1 は任意の色です。この形式の FindType の backpack はバックパック直下を選択します。value に結果を保存し、STR で文字列表示します。

### オブジェクト数、スタック、合計を比較

```vb
# オブジェクト数、スタック、合計を比較
#
# 直前の検索で最初に見つかったオブジェクトの serial を読みます。
#
# Integer — 最初のオブジェクトの serial/ID。結果がなければ 0。graphic/type ではありません。FindType と異なり、16
# 進文字列ではなく数値を返します。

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
# 直前の検索で最初に見つかったオブジェクトの serial を読みます。
#
# Integer — 最初のオブジェクトの serial/ID。結果がなければ 0。graphic/type ではありません。FindType と異なり、16
# 進文字列ではなく数値を返します。

SUB Main()
    # 最初の type は金貨、0x0F7A は別の試薬です。二度目の FindType が検索結果を置き換えます。saved は古い値を保ち、最後の読み取りは新しい結果を使います。

    UO.FindType(0x0EED, -1, 'backpack')
    VAR saved = UO.FindItem()
    UO.FindType(0x0F7A, -1, 'backpack')
    UO.Print(STR(saved))
    UO.Print(STR(UO.FindItem()))
END SUB
```

**パラメーターと実行の説明:**

- 最初の type は金貨、0x0F7A は別の試薬です。二度目の FindType が検索結果を置き換えます。saved は古い値を保ち、最後の読み取りは新しい結果を使います。

---

[ru](API-UO-FindItem) · [en](API-UO-FindItem-en) · [uk](API-UO-FindItem-uk) · [de](API-UO-FindItem-de) · [fr](API-UO-FindItem-fr) · [it](API-UO-FindItem-it) · [es](API-UO-FindItem-es) · [zh-tw](API-UO-FindItem-zh-tw) · [ja](API-UO-FindItem-ja) · [ko](API-UO-FindItem-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
