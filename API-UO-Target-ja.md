# UO.Target

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

予想されるターゲットをキャンセル/設定するか、明示的な target パケットを送信します。

## 正確な構文

```text
UO.Target() -> Unit
UO.Target(object:Any) -> Unit
UO.Target(targetKey:Any, target:Any) -> Unit
UO.Target(targetKey:Any, target:Any, targetType:Any, type:Any, x:Any, y:Any, z:Any) -> Unit
```

## パラメーター

- `object` — 1 つの引数: serial/alias は、WaitTargetObject 経由で設定されます。引数なし - CancelTarget。
- `targetKey` — 2/7 の形式では、引数 Integer ID target リクエスト、通常は UO.TargetID() です。 keypress ではなく、パケットに直接送信されます。
- `target` — 2 形式: serial/エイリアスまたは "lasttile"。フォーム 7: serial オブジェクト。 "ground" は serial=0 を残します。
- `targetType` — フォーム 7 のみ: プロトコル タイプ target、通常は 0 オブジェクト、1 tile。 byte に削減されました。
- `type` — フォーム 7 のみ: graphic および tile/未知のオブジェクトの世界座標。 graphic/X/Y は ushort、Z から sbyte に縮小されます。既知の entity の場合、bridge は実際のフィールド entity に置き換えます。
- `x` — フォーム 7 のみ: graphic および tile/未知のオブジェクトの世界座標。 graphic/X/Y は ushort、Z から sbyte に縮小されます。既知の entity の場合、bridge は実際のフィールド entity に置き換えます。
- `y` — フォーム 7 のみ: graphic および tile/未知のオブジェクトの世界座標。 graphic/X/Y は ushort、Z から sbyte に縮小されます。既知の entity の場合、bridge は実際のフィールド entity に置き換えます。
- `z` — フォーム 7 のみ: graphic および tile/未知のオブジェクトの世界座標。 graphic/X/Y は ushort、Z から sbyte に縮小されます。既知の entity の場合、bridge は実際のフィールド entity に置き換えます。

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- 引数がないか、引数が 1 つもないフォームは、ExecuteLegacyManualAlias に移動してキューを管理します。 2/7 フォームは、次のターゲットのキューではなく、Target を直接呼び出し、Send_TargetObject を送信します。
- 2 "lasttile" の形式では、保存された tile ターゲットの graphic/X/Y/Z を受け取ります。存在しない場合はメッセージが表示されます。不明なオブジェクト エイリアスもメッセージを表示します。 targetType=0 を含むフォーム 7 は、serial を解決しようとします。他のタイプは serial=0 のままです。
- Bridge.Target は、アクティブな cursor/targetKey の一致をチェックしません。現在のIDを渡します。前のリクエストの古い key は使用しないでください。呼び出しはサーバーによる受け入れを待ちません。
- 明示的な 2/7 引数形式は直接パケットを送ります。負の serial は 0、targetKey は uint に変換され、ローカルのカーソル・キューを消去せず TicksTarget も更新しません。現在のカーソルには TargetToObject/TargetToTile が別の経路を使います。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteLegacyManualAlias

予想されるターゲットをキャンセル/設定するか、明示的な target パケットを送信します。

引数がないか、引数が 1 つもないフォームは、ExecuteLegacyManualAlias に移動してキューを管理します。 2/7 フォームは、次のターゲットのキューではなく、Target を直接呼び出し、Send_TargetObject を送信します。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteLegacyManualAlias`.

#### 2. Target

引数がないか、引数が 1 つもないフォームは、ExecuteLegacyManualAlias に移動してキューを管理します。 2/7 フォームは、次のターゲットのキューではなく、Target を直接呼び出し、Send_TargetObject を送信します。

2 "lasttile" の形式では、保存された tile ターゲットの graphic/X/Y/Z を受け取ります。存在しない場合はメッセージが表示されます。不明なオブジェクト エイリアスもメッセージを表示します。 targetType=0 を含むフォーム 7 は、serial を解決しようとします。他のタイプは serial=0 のままです。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `Target`.

#### 3. Target

2 "lasttile" の形式では、保存された tile ターゲットの graphic/X/Y/Z を受け取ります。存在しない場合はメッセージが表示されます。不明なオブジェクト エイリアスもメッセージを表示します。 targetType=0 を含むフォーム 7 は、serial を解決しようとします。他のタイプは serial=0 のままです。

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `Target`.

Bridge.Target は、アクティブな cursor/targetKey の一致をチェックしません。現在のIDを渡します。前のリクエストの古い key は使用しないでください。呼び出しはサーバーによる受け入れを待ちません。


## 使用例

### 直接電話

```vb
# 直接電話
#
# 予想されるターゲットをキャンセル/設定するか、明示的な target パケットを送信します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # 予想されるターゲットをキャンセル/設定するか、明示的な target パケットを送信します。

    # 予想されるターゲットをキャンセル/設定するか、明示的な target パケットを送信します。
    UO.Target("self")
    UO.Print(UO.Waiting())
    UO.Target()
End Sub
```

**パラメーターと実行の説明:**

- 予想されるターゲットをキャンセル/設定するか、明示的な target パケットを送信します。

### 明示的なオプション

```vb
# 明示的なオプション
#
# 予想されるターゲットをキャンセル/設定するか、明示的な target パケットを送信します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # 引数がないか、引数が 1 つもないフォームは、ExecuteLegacyManualAlias に移動してキューを管理します。 2/7 フォーム
    # 次のターゲットのキューではなく、Target を直接呼び出して Send_TargetObject を送信します。

    # 引数がないか、引数が 1 つもないフォームは、ExecuteLegacyManualAlias に移動してキューを管理します。 2/7 フォームは、次のターゲットのキューではなく、Target を直接呼び出し、Send_TargetObject を送信します。
    If UO.TargetPresent() Then
        UO.Target(UO.TargetID(), "self")
    End If
End Sub
```

**パラメーターと実行の説明:**

- 引数がないか、引数が 1 つもないフォームは、ExecuteLegacyManualAlias に移動してキューを管理します。 2/7 フォームは、次のターゲットのキューではなく、Target を直接呼び出し、Send_TargetObject を送信します。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# 予想されるターゲットをキャンセル/設定するか、明示的な target パケットを送信します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # Bridge.Target は、アクティブな cursor/targetKey の一致をチェックしません。現在のIDを渡します。そうではない
    # 前のリクエストの古い key を使用します。呼び出しはサーバーによる受け入れを待ちません。

    # Bridge.Target は、アクティブな cursor/targetKey の一致をチェックしません。現在のIDを渡します。前のリクエストの古い key は使用しないでください。呼び出しはサーバーによる受け入れを待ちません。
    If UO.TargetPresent() Then
        UO.Target(UO.TargetID(), "ground", 1, 0, UO.GetX(), UO.GetY(), UO.GetZ())
    End If
End Sub
```

**パラメーターと実行の説明:**

- Bridge.Target は、アクティブな cursor/targetKey の一致をチェックしません。現在のIDを渡します。前のリクエストの古い key は使用しないでください。呼び出しはサーバーによる受け入れを待ちません。

---

[ru](API-UO-Target) · [en](API-UO-Target-en) · [uk](API-UO-Target-uk) · [de](API-UO-Target-de) · [fr](API-UO-Target-fr) · [it](API-UO-Target-it) · [es](API-UO-Target-es) · [zh-tw](API-UO-Target-zh-tw) · [ja](API-UO-Target-ja) · [ko](API-UO-Target-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
