# UO.RequestStats

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

serial によって status 文字を要求します。

## 正確な構文

```text
UO.RequestStats(ObjID:Any) -> Unit
```

## パラメーター

- `id` — Serial/ID オブジェクト: Integer、数値/hex 文字列、または確立されたエイリアス ("lasttarget" など)。これはgraphic/typeではありません。アクションを実行する前に、ロードされたオブジェクトを確認してください。
- `ObjID` — Serial/ID オブジェクト: Integer、数値/hex 文字列、または確立されたエイリアス ("lasttarget" など)。これはgraphic/typeではありません。アクションを実行する前に、ロードされたオブジェクトを確認してください。
- `serialOrName` — Serial/ID オブジェクト: Integer、数値/hex 文字列、または確立されたエイリアス ("lasttarget" など)。これはgraphic/typeではありません。アクションを実行する前に、ロードされたオブジェクトを確認してください。

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- RequestStats は RequestMobileStatus(_world、serial、true) を呼び出します。この呼び出しは特性の配列を返さず、応答を待ちません。 GetHP/GetStr その後、ローカル モデルが読み取られます。
- Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。確認を待つ組み込み機能はありません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

serial によって status 文字を要求します。

RequestStats は RequestMobileStatus(_world、serial、true) を呼び出します。この呼び出しは特性の配列を返さず、応答を待ちません。 GetHP/GetStr その後、ローカル モデルが読み取られます。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. RequestStats

RequestStats は RequestMobileStatus(_world、serial、true) を呼び出します。この呼び出しは特性の配列を返さず、応答を待ちません。 GetHP/GetStr その後、ローカル モデルが読み取られます。

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `RequestStats`.

Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。確認を待つ組み込み機能はありません。


## 使用例

### 直接電話

```vb
# 直接電話
#
# serial によって status 文字を要求します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # serial によって status 文字を要求します。

    # serial によって status 文字を要求します。
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.RequestStats(id)
    End If
End Sub
```

**パラメーターと実行の説明:**

- serial によって status 文字を要求します。

### 明示的なオプション

```vb
# 明示的なオプション
#
# serial によって status 文字を要求します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # RequestStats は RequestMobileStatus(_world、serial、true) を呼び出します。呼び出しでは配列が返されません
    # 特性があり、答えを期待していません。 GetHP/GetStr その後、ローカル モデルが読み取られます。

    # RequestStats は RequestMobileStatus(_world、serial、true) を呼び出します。この呼び出しは特性の配列を返さず、応答を待ちません。 GetHP/GetStr その後、ローカル モデルが読み取られます。
    Dim id = UO.GetSerial("self")
    If UO.Exists(id) Then
        UO.RequestStats(id)
    End If
End Sub
```

**パラメーターと実行の説明:**

- RequestStats は RequestMobileStatus(_world、serial、true) を呼び出します。この呼び出しは特性の配列を返さず、応答を待ちません。 GetHP/GetStr その後、ローカル モデルが読み取られます。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# serial によって status 文字を要求します。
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
        UO.RequestStats(id)
    End If
End Sub
```

**パラメーターと実行の説明:**

- Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。確認を待つ組み込み機能はありません。

---

[ru](API-UO-RequestStats) · [en](API-UO-RequestStats-en) · [uk](API-UO-RequestStats-uk) · [de](API-UO-RequestStats-de) · [fr](API-UO-RequestStats-fr) · [it](API-UO-RequestStats-it) · [es](API-UO-RequestStats-es) · [zh-tw](API-UO-RequestStats-zh-tw) · [ja](API-UO-RequestStats-ja) · [ko](API-UO-RequestStats-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
