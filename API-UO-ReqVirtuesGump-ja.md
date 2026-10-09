# UO.ReqVirtuesGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

キャラクターの美徳ウィンドウを要求します。

## 正確な構文

```text
UO.ReqVirtuesGump() -> Unit
```

## パラメーター

引数はありません。

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- Player を持つ RequestVirtuesGump は、gumpID=0x1CD、button=1、および serial キャラクターを持つ ReplyGump を召喚します。 Player がなければリクエストはありません。
- 例では、WAIT はスクリプトの一時停止のみを指定します。一時停止が終了しても、サーバーがリクエストを完了したことは証明されません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

キャラクターの美徳ウィンドウを要求します。

Player を持つ RequestVirtuesGump は、gumpID=0x1CD、button=1、および serial キャラクターを持つ ReplyGump を召喚します。 Player がなければリクエストはありません。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. RequestVirtuesGump

Player を持つ RequestVirtuesGump は、gumpID=0x1CD、button=1、および serial キャラクターを持つ ReplyGump を召喚します。 Player がなければリクエストはありません。

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `RequestVirtuesGump`.

例では、WAIT はスクリプトの一時停止のみを指定します。一時停止が終了しても、サーバーがリクエストを完了したことは証明されません。


## 使用例

### 直接電話

```vb
# 直接電話
#
# キャラクターの美徳ウィンドウを要求します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # キャラクターの美徳ウィンドウを要求します。

    # キャラクターの美徳ウィンドウを要求します。
    UO.ReqVirtuesGump()
End Sub
```

**パラメーターと実行の説明:**

- キャラクターの美徳ウィンドウを要求します。

### 明示的なオプション

```vb
# 明示的なオプション
#
# キャラクターの美徳ウィンドウを要求します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # RequestVirtuesGump と Player は、gumpID=0x1CD、button=1、および serial で ReplyGump を呼び出します。
    # キャラクター。 Player がなければリクエストはありません。

    # Player を持つ RequestVirtuesGump は、gumpID=0x1CD、button=1、および serial キャラクターを持つ ReplyGump を召喚します。 Player がなければリクエストはありません。
    If UO.Self() <> 0 Then
        UO.ReqVirtuesGump()
    End If
End Sub
```

**パラメーターと実行の説明:**

- Player を持つ RequestVirtuesGump は、gumpID=0x1CD、button=1、および serial キャラクターを持つ ReplyGump を召喚します。 Player がなければリクエストはありません。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# キャラクターの美徳ウィンドウを要求します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # 例では、WAIT はスクリプトの一時停止のみを指定します。一時停止の終了はリクエストが完了したことを証明するものではありません
    # サーバー。

    # 例では、WAIT はスクリプトの一時停止のみを指定します。一時停止が終了しても、サーバーがリクエストを完了したことは証明されません。
    UO.ReqVirtuesGump()
    UO.Wait(500)
    UO.Print(UO.GetGumpsCount())
End Sub
```

**パラメーターと実行の説明:**

- 例では、WAIT はスクリプトの一時停止のみを指定します。一時停止が終了しても、サーバーがリクエストを完了したことは証明されません。

---

[ru](API-UO-ReqVirtuesGump) · [en](API-UO-ReqVirtuesGump-en) · [uk](API-UO-ReqVirtuesGump-uk) · [de](API-UO-ReqVirtuesGump-de) · [fr](API-UO-ReqVirtuesGump-fr) · [it](API-UO-ReqVirtuesGump-it) · [es](API-UO-ReqVirtuesGump-es) · [zh-tw](API-UO-ReqVirtuesGump-zh-tw) · [ja](API-UO-ReqVirtuesGump-ja) · [ko](API-UO-ReqVirtuesGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
