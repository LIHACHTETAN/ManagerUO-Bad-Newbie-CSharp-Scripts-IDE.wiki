# UO.FindFullQuantity

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

直前の検索で保存された合計数量を読みます。

## 正確な構文

```text
UO.FindFullQuantity() -> Any
```

## パラメーター

引数はありません。

## 戻り値

Integer — 検索したアイテムの max(1, Amount) の合計に、見つかったキャラクター一体につき 1 を加えます。結果なしは 0。50 個のスタック二つなら 100、FindCount() は 2。検索時に保存された合計です。

## 動作

- 通常の FindType（引数 1–5 個）、FindTypeEx、Count/CountEx/CountGround はこのスクリプトの検索結果を置き換えます。一致なしなら結果を空にします。再検索後も必要な値は先に保存します。
- これらの呼び出しは検索、容器の開閉、移動、パケット送信を行わず、クライアントが読み込んだデータを使います。FindCount(id) は事前の検索を必要とせず、その結果も変更しません。
- FindItem/FindCount()/FindFullQuantity は検索時の記録です。FindQuantity と FindCount(id) は現在の数量を読むため、検索後の変更や消失が反映されます。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteClientApiCompatibility

最後の検索スナップショット内のユニットの合計数を読み取ります。この段階で、`FindFullQuantity` が呼び出されます。データは、このスクリプトの最後の通常検索に属します。 FindType と 1 ～ 5 引数、FindTypeEx、Count/CountEx/CountGround は結果を置き換えます。このスナップショットを変更するために、高度なフィルター処理された文字コマンドは必要ありません。一致しない新しい検索では、FindItem、FindCount、および FindFullQuantity がリセットされ、GetFoundItems がクリアされます。結果を単独で読み取るだけでは、新しい検索はトリガーされません。

```csharp
case "findfullquantity": return new InjectionValue(bridge.FindFullQuantity());
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. FindFullQuantity

`FindFullQuantity` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public int FindFullQuantity() => _findFullQuantity;
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `FindFullQuantity`.

外部コマンドの結果: Integer - 見つかった項目の max(1, Amount) の合計。見つかった文字ごとに 1 が追加されます。 0 は一致しません。 50 を 2 つスタックすると 100 が生成され、FindCount は 2 になります。これは検索時のスナップショットであり、常に更新される量ではありません。


## 使用例

### 金貨の検索を読む

```vb
# 金貨の検索を読む
#
# 直前の検索で保存された合計数量を読みます。
#
# Integer — 検索したアイテムの max(1, Amount) の合計に、見つかったキャラクター一体につき 1 を加えます。結果なしは 0。50 個のスタック二つなら
# 100、FindCount() は 2。検索時に保存された合計です。

SUB Main()
    # type=0x0EED は金貨、color=-1 は任意の色です。この形式の FindType の backpack はバックパック直下を選択します。value に結果を保存し、STR
    # で文字列表示します。

    UO.FindType(0x0EED, -1, 'backpack')
    VAR value = UO.FindFullQuantity()
    UO.Print(STR(value))
END SUB
```

**パラメーターと実行の説明:**

- type=0x0EED は金貨、color=-1 は任意の色です。この形式の FindType の backpack はバックパック直下を選択します。value に結果を保存し、STR で文字列表示します。

### オブジェクト数、スタック、合計を比較

```vb
# オブジェクト数、スタック、合計を比較
#
# 直前の検索で保存された合計数量を読みます。
#
# Integer — 検索したアイテムの max(1, Amount) の合計に、見つかったキャラクター一体につき 1 を加えます。結果なしは 0。50 個のスタック二つなら
# 100、FindCount() は 2。検索時に保存された合計です。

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
# 直前の検索で保存された合計数量を読みます。
#
# Integer — 検索したアイテムの max(1, Amount) の合計に、見つかったキャラクター一体につき 1 を加えます。結果なしは 0。50 個のスタック二つなら
# 100、FindCount() は 2。検索時に保存された合計です。

SUB Main()
    # 最初の type は金貨、0x0F7A は別の試薬です。二度目の FindType が検索結果を置き換えます。saved は古い値を保ち、最後の読み取りは新しい結果を使います。

    UO.FindType(0x0EED, -1, 'backpack')
    VAR saved = UO.FindFullQuantity()
    UO.FindType(0x0F7A, -1, 'backpack')
    UO.Print(STR(saved))
    UO.Print(STR(UO.FindFullQuantity()))
END SUB
```

**パラメーターと実行の説明:**

- 最初の type は金貨、0x0F7A は別の試薬です。二度目の FindType が検索結果を置き換えます。saved は古い値を保ち、最後の読み取りは新しい結果を使います。

---

[ru](API-UO-FindFullQuantity) · [en](API-UO-FindFullQuantity-en) · [uk](API-UO-FindFullQuantity-uk) · [de](API-UO-FindFullQuantity-de) · [fr](API-UO-FindFullQuantity-fr) · [it](API-UO-FindFullQuantity-it) · [es](API-UO-FindFullQuantity-es) · [zh-tw](API-UO-FindFullQuantity-zh-tw) · [ja](API-UO-FindFullQuantity-ja) · [ko](API-UO-FindFullQuantity-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
