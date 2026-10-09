# UO.UpdateObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

すでにロードされているオブジェクトの更新を要求します。

## 正確な構文

```text
UO.UpdateObject(id:Any) -> Unit
```

## パラメーター

- `id` — Serial/ID オブジェクト: Integer、数値/hex 文字列、または確立されたエイリアス ("lasttarget" など)。これはgraphic/typeではありません。アクションを実行する前に、ロードされたオブジェクトを確認してください。
- `ObjID` — Serial/ID オブジェクト: Integer、数値/hex 文字列、または確立されたエイリアス ("lasttarget" など)。これはgraphic/typeではありません。アクションを実行する前に、ロードされたオブジェクトを確認してください。
- `serialOrName` — Serial/ID オブジェクト: Integer、数値/hex 文字列、または確立されたエイリアス ("lasttarget" など)。これはgraphic/typeではありません。アクションを実行する前に、ロードされたオブジェクトを確認してください。

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- Mobile の場合は RequestMobileStatus(..., true) が呼び出され、Item ～ SingleClick の場合は呼び出されます。 serial が両方のローカル テーブルにない場合、アクションはありません。これは、不明なオブジェクトをダウンロードしたり、更新を確認したりするものではありません。
- Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。確認を待つ組み込み機能はありません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. UpdateObject

すでにロードされているオブジェクトの更新を要求します。

Mobile の場合は RequestMobileStatus(..., true) が呼び出され、Item ～ SingleClick の場合は呼び出されます。 serial が両方のローカル テーブルにない場合、アクションはありません。これは、不明なオブジェクトをダウンロードしたり、更新を確認したりするものではありません。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `UpdateObject`.

#### 2. UpdateObject

Mobile の場合は RequestMobileStatus(..., true) が呼び出され、Item ～ SingleClick の場合は呼び出されます。 serial が両方のローカル テーブルにない場合、アクションはありません。これは、不明なオブジェクトをダウンロードしたり、更新を確認したりするものではありません。

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `UpdateObject`.

Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。確認を待つ組み込み機能はありません。


## 使用例

### 直接電話

```vb
# 直接電話
#
# すでにロードされているオブジェクトの更新を要求します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # すでにロードされているオブジェクトの更新を要求します。

    # すでにロードされているオブジェクトの更新を要求します。
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.UpdateObject(id)
    End If
End Sub
```

**パラメーターと実行の説明:**

- すでにロードされているオブジェクトの更新を要求します。

### 明示的なオプション

```vb
# 明示的なオプション
#
# すでにロードされているオブジェクトの更新を要求します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # Mobile の場合は RequestMobileStatus(..., true) が呼び出され、Item ～ SingleClick の場合は呼び出されます。 serialの場合
    # 両方のローカル テーブルに存在しない場合、アクションはありません。これは未知のオブジェクトをロードしているわけではありません。
    # 更新の確認はありません。

    # Mobile の場合は RequestMobileStatus(..., true) が呼び出され、Item ～ SingleClick の場合は呼び出されます。 serial が両方のローカル テーブルにない場合、アクションはありません。これは、不明なオブジェクトをダウンロードしたり、更新を確認したりするものではありません。
    Dim id = UO.GetSerial("self")
    If UO.Exists(id) Then
        UO.UpdateObject(id)
    End If
End Sub
```

**パラメーターと実行の説明:**

- Mobile の場合は RequestMobileStatus(..., true) が呼び出され、Item ～ SingleClick の場合は呼び出されます。 serial が両方のローカル テーブルにない場合、アクションはありません。これは、不明なオブジェクトをダウンロードしたり、更新を確認したりするものではありません。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# すでにロードされているオブジェクトの更新を要求します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。組み込みの待機
    # 確認はありません。

    # Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。確認を待つ組み込み機能はありません。
    ApplyToLoaded(UO.GetSerial("lasttarget"))
End Sub

Sub ApplyToLoaded(id)
    # Exists はローカル オブジェクトの読み込みのみをチェックします
    If UO.Exists(id) Then
        UO.UpdateObject(id)
    End If
End Sub
```

**パラメーターと実行の説明:**

- Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。確認を待つ組み込み機能はありません。

---

[ru](API-UO-UpdateObject) · [en](API-UO-UpdateObject-en) · [uk](API-UO-UpdateObject-uk) · [de](API-UO-UpdateObject-de) · [fr](API-UO-UpdateObject-fr) · [it](API-UO-UpdateObject-it) · [es](API-UO-UpdateObject-es) · [zh-tw](API-UO-UpdateObject-zh-tw) · [ja](API-UO-UpdateObject-ja) · [ko](API-UO-UpdateObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
