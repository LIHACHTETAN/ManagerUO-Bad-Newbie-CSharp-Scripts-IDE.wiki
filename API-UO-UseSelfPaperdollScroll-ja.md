# UO.UseSelfPaperdollScroll

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

現在のキャラクターを使用し、通常は paperdoll を表示します。

## 正確な構文

```text
UO.UseSelfPaperdollScroll() -> Unit
```

## パラメーター

引数はありません。

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- ExecuteClientApiCompatibility は bridge.UseObject(bridge.Self) を呼び出します。 paperdoll 要素を個別に読み取ったり押したりする必要はありません。これは、self に対する通常のリクエスト UseObject です。
- 例では、WAIT はスクリプトの一時停止のみを指定します。一時停止が終了しても、サーバーがリクエストを完了したことは証明されません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

現在のキャラクターを使用し、通常は paperdoll を表示します。

ExecuteClientApiCompatibility は bridge.UseObject(bridge.Self) を呼び出します。 paperdoll 要素を個別に読み取ったり押したりする必要はありません。これは、self に対する通常のリクエスト UseObject です。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. UseObject

ExecuteClientApiCompatibility は bridge.UseObject(bridge.Self) を呼び出します。 paperdoll 要素を個別に読み取ったり押したりする必要はありません。これは、self に対する通常のリクエスト UseObject です。

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `UseObject`.

例では、WAIT はスクリプトの一時停止のみを指定します。一時停止が終了しても、サーバーがリクエストを完了したことは証明されません。


## 使用例

### 直接電話

```vb
# 直接電話
#
# 現在のキャラクターを使用し、通常は paperdoll を表示します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # 現在のキャラクターを使用し、通常は paperdoll を表示します。

    # 現在のキャラクターを使用し、通常は paperdoll を表示します。
    UO.UseSelfPaperdollScroll()
End Sub
```

**パラメーターと実行の説明:**

- 現在のキャラクターを使用し、通常は paperdoll を表示します。

### 明示的なオプション

```vb
# 明示的なオプション
#
# 現在のキャラクターを使用し、通常は paperdoll を表示します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # ExecuteClientApiCompatibility は bridge.UseObject(bridge.Self) を呼び出します。個別に読む必要はありません
    # または要素 paperdoll を押します。これは、self に対する通常のリクエスト UseObject です。

    # ExecuteClientApiCompatibility は bridge.UseObject(bridge.Self) を呼び出します。 paperdoll 要素を個別に読み取ったり押したりする必要はありません。これは、self に対する通常のリクエスト UseObject です。
    If UO.Self() <> 0 Then
        UO.UseSelfPaperdollScroll()
    End If
End Sub
```

**パラメーターと実行の説明:**

- ExecuteClientApiCompatibility は bridge.UseObject(bridge.Self) を呼び出します。 paperdoll 要素を個別に読み取ったり押したりする必要はありません。これは、self に対する通常のリクエスト UseObject です。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# 現在のキャラクターを使用し、通常は paperdoll を表示します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # 例では、WAIT はスクリプトの一時停止のみを指定します。一時停止の終了はリクエストが完了したことを証明するものではありません
    # サーバー。

    # 例では、WAIT はスクリプトの一時停止のみを指定します。一時停止が終了しても、サーバーがリクエストを完了したことは証明されません。
    UO.UseSelfPaperdollScroll()
    UO.Wait(500)
    UO.Print(UO.Name())
End Sub
```

**パラメーターと実行の説明:**

- 例では、WAIT はスクリプトの一時停止のみを指定します。一時停止が終了しても、サーバーがリクエストを完了したことは証明されません。

---

[ru](API-UO-UseSelfPaperdollScroll) · [en](API-UO-UseSelfPaperdollScroll-en) · [uk](API-UO-UseSelfPaperdollScroll-uk) · [de](API-UO-UseSelfPaperdollScroll-de) · [fr](API-UO-UseSelfPaperdollScroll-fr) · [it](API-UO-UseSelfPaperdollScroll-it) · [es](API-UO-UseSelfPaperdollScroll-es) · [zh-tw](API-UO-UseSelfPaperdollScroll-zh-tw) · [ja](API-UO-UseSelfPaperdollScroll-ja) · [ko](API-UO-UseSelfPaperdollScroll-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
