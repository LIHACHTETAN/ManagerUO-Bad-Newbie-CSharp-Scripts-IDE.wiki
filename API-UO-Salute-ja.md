# UO.Salute

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

挨拶アニメーションを要求します。

## 正確な構文

```text
UO.Salute() -> Unit
```

## パラメーター

引数はありません。

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- Salute は、Invoke 経由で GameActions.EmoteAction("salute") を呼び出します。これはキャラクターのアクションであり、UO.Say のテキストではありません。
- 例では、WAIT はスクリプトの一時停止のみを指定します。一時停止が終了しても、サーバーがリクエストを完了したことは証明されません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

挨拶アニメーションを要求します。

Salute は、Invoke 経由で GameActions.EmoteAction("salute") を呼び出します。これはキャラクターのアクションであり、UO.Say のテキストではありません。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. Salute

Salute は、Invoke 経由で GameActions.EmoteAction("salute") を呼び出します。これはキャラクターのアクションであり、UO.Say のテキストではありません。

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `Salute`.

例では、WAIT はスクリプトの一時停止のみを指定します。一時停止が終了しても、サーバーがリクエストを完了したことは証明されません。


## 使用例

### 直接電話

```vb
# 直接電話
#
# 挨拶アニメーションを要求します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # 挨拶アニメーションを要求します。

    # 挨拶アニメーションを要求します。
    UO.Salute()
End Sub
```

**パラメーターと実行の説明:**

- 挨拶アニメーションを要求します。

### 明示的なオプション

```vb
# 明示的なオプション
#
# 挨拶アニメーションを要求します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # Salute は、Invoke 経由で GameActions.EmoteAction("salute") を呼び出します。これはキャラクターのアクションではなく、
    # テキストUO.Say。

    # Salute は、Invoke 経由で GameActions.EmoteAction("salute") を呼び出します。これはキャラクターのアクションであり、UO.Say のテキストではありません。
    If UO.IsOnline() Then
        UO.Salute()
    End If
End Sub
```

**パラメーターと実行の説明:**

- Salute は、Invoke 経由で GameActions.EmoteAction("salute") を呼び出します。これはキャラクターのアクションであり、UO.Say のテキストではありません。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# 挨拶アニメーションを要求します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # 例では、WAIT はスクリプトの一時停止のみを指定します。一時停止の終了はリクエストが完了したことを証明するものではありません
    # サーバー。

    # 例では、WAIT はスクリプトの一時停止のみを指定します。一時停止が終了しても、サーバーがリクエストを完了したことは証明されません。
    UO.Salute()
    UO.Wait(1000)
    UO.Print("Salute requested")
End Sub
```

**パラメーターと実行の説明:**

- 例では、WAIT はスクリプトの一時停止のみを指定します。一時停止が終了しても、サーバーがリクエストを完了したことは証明されません。

---

[ru](API-UO-Salute) · [en](API-UO-Salute-en) · [uk](API-UO-Salute-uk) · [de](API-UO-Salute-de) · [fr](API-UO-Salute-fr) · [it](API-UO-Salute-it) · [es](API-UO-Salute-es) · [zh-tw](API-UO-Salute-zh-tw) · [ja](API-UO-Salute-ja) · [ko](API-UO-Salute-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
