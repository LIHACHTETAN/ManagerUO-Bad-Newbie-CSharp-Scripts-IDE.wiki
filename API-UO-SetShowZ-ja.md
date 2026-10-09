# UO.SetShowZ

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

ローカルフラグ showZ runtime を変更します。

## 正確な構文

```text
UO.SetShowZ(stateValue:Any) -> Unit
```

## パラメーター

- `stateValue` — 0 がオフになります。ゼロ以外の整数にはすべてが含まれます。

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- showZ に、NumberConversions.ToInt の後の 0 または 1 の値を割り当てます。この関数自体は座標を変更せず、パケットを送信しません。
- これは現在の runtime の compatibility ストレージです。プロジェクト private mulPath/showZ にはコンシューマーがありません。この変更により、assets がリセットされたり、高度表示が変更されることはありません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. SetShowZ

ローカルフラグ showZ runtime を変更します。

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `SetShowZ`.

これは現在の runtime の compatibility ストレージです。プロジェクト private mulPath/showZ にはコンシューマーがありません。この変更により、assets がリセットされたり、高度表示が変更されることはありません。


## 使用例

### 直接電話

```vb
# 直接電話
#
# ローカルフラグ showZ runtime を変更します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # ローカルフラグ showZ runtime を変更します。

    # ローカルフラグ showZ runtime を変更します。
    UO.SetShowZ(1)
End Sub
```

**パラメーターと実行の説明:**

- ローカルフラグ showZ runtime を変更します。

### 明示的なオプション

```vb
# 明示的なオプション
#
# ローカルフラグ showZ runtime を変更します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # showZ に、NumberConversions.ToInt の後の 0 または 1 の値を割り当てます。この機能自体はそうではありません
    # 座標を変更し、パケットを送信しません。

    # showZ に、NumberConversions.ToInt の後の 0 または 1 の値を割り当てます。この関数自体は座標を変更せず、パケットを送信しません。
    UO.SetShowZ(0)
End Sub
```

**パラメーターと実行の説明:**

- showZ に、NumberConversions.ToInt の後の 0 または 1 の値を割り当てます。この関数自体は座標を変更せず、パケットを送信しません。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# ローカルフラグ showZ runtime を変更します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # これは現在の runtime の compatibility ストレージです。プロジェクト private にはコンシューマがありません
    # mulPath/showZ;この変更により、assets がリセットされたり、高度表示が変更されることはありません。

    # これは現在の runtime の compatibility ストレージです。プロジェクト private mulPath/showZ にはコンシューマーがありません。この変更により、assets がリセットされたり、高度表示が変更されることはありません。
    ApplyValue(1)
End Sub

Sub ApplyValue(value)
    # value は隠しオブジェクト検索なしで送信されます
    UO.SetShowZ(value)
End Sub
```

**パラメーターと実行の説明:**

- これは現在の runtime の compatibility ストレージです。プロジェクト private mulPath/showZ にはコンシューマーがありません。この変更により、assets がリセットされたり、高度表示が変更されることはありません。

---

[ru](API-UO-SetShowZ) · [en](API-UO-SetShowZ-en) · [uk](API-UO-SetShowZ-uk) · [de](API-UO-SetShowZ-de) · [fr](API-UO-SetShowZ-fr) · [it](API-UO-SetShowZ-it) · [es](API-UO-SetShowZ-es) · [zh-tw](API-UO-SetShowZ-zh-tw) · [ja](API-UO-SetShowZ-ja) · [ko](API-UO-SetShowZ-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
