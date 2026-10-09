# UO.SetMulPath

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

パス文字列 mulPath を runtime に保存します。

## 正確な構文

```text
UO.SetMulPath(pathValue:Any) -> Unit
```

## パラメーター

- `pathValue` — ToString 経由でテキストメッセージを送信します。送信済みとして保存されます。

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- mulPath = ToString または空の文字列を割り当てます。この機能では、ファイルは開かず、地図データは再ロードされず、パスの利用可能性もチェックされません。
- これは現在の runtime の compatibility ストレージです。プロジェクト private mulPath/showZ にはコンシューマーがありません。この変更により、assets がリセットされたり、高度表示が変更されることはありません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. SetMulPath

パス文字列 mulPath を runtime に保存します。

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `SetMulPath`.

これは現在の runtime の compatibility ストレージです。プロジェクト private mulPath/showZ にはコンシューマーがありません。この変更により、assets がリセットされたり、高度表示が変更されることはありません。


## 使用例

### 直接電話

```vb
# 直接電話
#
# パス文字列 mulPath を runtime に保存します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # パス文字列 mulPath を runtime に保存します。

    # パス文字列 mulPath を runtime に保存します。
    UO.SetMulPath("C:\Ultima Online")
End Sub
```

**パラメーターと実行の説明:**

- パス文字列 mulPath を runtime に保存します。

### 明示的なオプション

```vb
# 明示的なオプション
#
# パス文字列 mulPath を runtime に保存します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # mulPath = ToString または空の文字列を割り当てます。ファイルが開かない、カードデータが開かない
    # が再起動され、パスの可用性はこの機能によってチェックされません。

    # mulPath = ToString または空の文字列を割り当てます。この機能では、ファイルは開かず、地図データは再ロードされず、パスの利用可能性もチェックされません。
    UO.SetMulPath("")
End Sub
```

**パラメーターと実行の説明:**

- mulPath = ToString または空の文字列を割り当てます。この機能では、ファイルは開かず、地図データは再ロードされず、パスの利用可能性もチェックされません。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# パス文字列 mulPath を runtime に保存します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # これは現在の runtime の compatibility ストレージです。プロジェクト private にはコンシューマがありません
    # mulPath/showZ;この変更により、assets がリセットされたり、高度表示が変更されることはありません。

    # これは現在の runtime の compatibility ストレージです。プロジェクト private mulPath/showZ にはコンシューマーがありません。この変更により、assets がリセットされたり、高度表示が変更されることはありません。
    ApplyValue("C:\Ultima Online")
End Sub

Sub ApplyValue(value)
    # value は隠しオブジェクト検索なしで送信されます
    UO.SetMulPath(value)
End Sub
```

**パラメーターと実行の説明:**

- これは現在の runtime の compatibility ストレージです。プロジェクト private mulPath/showZ にはコンシューマーがありません。この変更により、assets がリセットされたり、高度表示が変更されることはありません。

---

[ru](API-UO-SetMulPath) · [en](API-UO-SetMulPath-en) · [uk](API-UO-SetMulPath-uk) · [de](API-UO-SetMulPath-de) · [fr](API-UO-SetMulPath-fr) · [it](API-UO-SetMulPath-it) · [es](API-UO-SetMulPath-es) · [zh-tw](API-UO-SetMulPath-zh-tw) · [ja](API-UO-SetMulPath-ja) · [ko](API-UO-SetMulPath-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
