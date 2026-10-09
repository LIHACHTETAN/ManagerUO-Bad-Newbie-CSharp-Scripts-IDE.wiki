# UO.ReqProfile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

よく知られている profile 文字テキストを印刷します。

## 正確な構文

```text
UO.ReqProfile() -> Unit
UO.ReqProfile(mobile:Any) -> Unit
```

## パラメーター

- `mobile` — オプションの serial/エイリアス。引数なし - "lasttarget"。これはローカルの ClassicUO 設定プロファイルではありません。

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- ExecuteLegacyManualAlias は GetProfile を呼び出し、次に SystemMessage を呼び出します。 Bridge.GetProfile は RequestProfile を送信し、25 ms の一時停止を挟みながら最大 3 秒間 CharacterPanels.Profile.CurrentText をチェックします。既存のテキストはすぐに返すことができます。 timeout を使用すると、メッセージが表示され、空の行が表示されます。このコマンドはテキストを出力しますが、テキストを返しません。
- 値 String には、UO.GetProfile を使用します。テキストの存在は、名前変更が成功したことやキャラクターのステータスを証明するものではありません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteLegacyManualAlias

よく知られている profile 文字テキストを印刷します。

ExecuteLegacyManualAlias は GetProfile を呼び出し、次に SystemMessage を呼び出します。 Bridge.GetProfile は RequestProfile を送信し、25 ms の一時停止を挟みながら最大 3 秒間 CharacterPanels.Profile.CurrentText をチェックします。既存のテキストはすぐに返すことができます。 timeout を使用すると、メッセージが表示され、空の行が表示されます。このコマンドはテキストを出力しますが、テキストを返しません。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteLegacyManualAlias`.

#### 2. GetProfile

ExecuteLegacyManualAlias は GetProfile を呼び出し、次に SystemMessage を呼び出します。 Bridge.GetProfile は RequestProfile を送信し、25 ms の一時停止を挟みながら最大 3 秒間 CharacterPanels.Profile.CurrentText をチェックします。既存のテキストはすぐに返すことができます。 timeout を使用すると、メッセージが表示され、空の行が表示されます。このコマンドはテキストを出力しますが、テキストを返しません。

値 String には、UO.GetProfile を使用します。テキストの存在は、名前変更が成功したことやキャラクターのステータスを証明するものではありません。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `GetProfile`.

#### 3. GetProfile

値 String には、UO.GetProfile を使用します。テキストの存在は、名前変更が成功したことやキャラクターのステータスを証明するものではありません。

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetProfile`.

値 String には、UO.GetProfile を使用します。テキストの存在は、名前変更が成功したことやキャラクターのステータスを証明するものではありません。


## 使用例

### 直接電話

```vb
# 直接電話
#
# よく知られている profile 文字テキストを印刷します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # よく知られている profile 文字テキストを印刷します。

    # よく知られている profile 文字テキストを印刷します。
    UO.ReqProfile()
End Sub
```

**パラメーターと実行の説明:**

- よく知られている profile 文字テキストを印刷します。

### 明示的なオプション

```vb
# 明示的なオプション
#
# よく知られている profile 文字テキストを印刷します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # ExecuteLegacyManualAlias は GetProfile を呼び出し、次に SystemMessage を呼び出します。 Bridge.GetProfile
    # RequestProfile を送信し、最大 3 秒間 CharacterPanels.Profile.CurrentText をチェックします
    # 25 ms を一時停止します。既存のテキストはすぐに返すことができます。 timeout がメッセージを表示し、
    # 空の行。このコマンドはテキストを出力しますが、テキストを返しません。

    # ExecuteLegacyManualAlias は GetProfile を呼び出し、次に SystemMessage を呼び出します。 Bridge.GetProfile は RequestProfile を送信し、25 ms の一時停止を挟みながら最大 3 秒間 CharacterPanels.Profile.CurrentText をチェックします。既存のテキストはすぐに返すことができます。 timeout を使用すると、メッセージが表示され、空の行が表示されます。このコマンドはテキストを出力しますが、テキストを返しません。
    UO.ReqProfile("self")
End Sub
```

**パラメーターと実行の説明:**

- ExecuteLegacyManualAlias は GetProfile を呼び出し、次に SystemMessage を呼び出します。 Bridge.GetProfile は RequestProfile を送信し、25 ms の一時停止を挟みながら最大 3 秒間 CharacterPanels.Profile.CurrentText をチェックします。既存のテキストはすぐに返すことができます。 timeout を使用すると、メッセージが表示され、空の行が表示されます。このコマンドはテキストを出力しますが、テキストを返しません。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# よく知られている profile 文字テキストを印刷します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # 値 String には、UO.GetProfile を使用します。テキストの存在は証拠ではありません
    # 名前変更またはキャラクターステータスの変更が成功しました。

    # 値 String には、UO.GetProfile を使用します。テキストの存在は、名前変更が成功したことやキャラクターのステータスを証明するものではありません。
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.ReqProfile(id)
    End If
End Sub
```

**パラメーターと実行の説明:**

- 値 String には、UO.GetProfile を使用します。テキストの存在は、名前変更が成功したことやキャラクターのステータスを証明するものではありません。

---

[ru](API-UO-ReqProfile) · [en](API-UO-ReqProfile-en) · [uk](API-UO-ReqProfile-uk) · [de](API-UO-ReqProfile-de) · [fr](API-UO-ReqProfile-fr) · [it](API-UO-ReqProfile-it) · [es](API-UO-ReqProfile-es) · [zh-tw](API-UO-ReqProfile-zh-tw) · [ja](API-UO-ReqProfile-ja) · [ko](API-UO-ReqProfile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
