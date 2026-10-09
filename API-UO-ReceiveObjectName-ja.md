# UO.ReceiveObjectName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

クエリでオブジェクト名 single-click を要求します。

## 正確な構文

```text
UO.ReceiveObjectName(id:Any) -> Unit
UO.ReceiveObjectName(id:Any, timeout:Any) -> Unit
```

## パラメーター

- `id` — Serial/ID オブジェクト: Integer、数値/hex 文字列、または確立されたエイリアス ("lasttarget" など)。これはgraphic/typeではありません。アクションを実行する前に、ロードされたオブジェクトを確認してください。
- `timeout` — オプションの Integer、ミリ秒。デフォルトは0。負の値は期待値を追加しません。

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- Bridge.ReceiveObjectName は Click(id) を呼び出し、GetName(id) が空になるまで max(0,timeout) まで待機します。一時停止は 25 ms までです。すでによく知られている名前であれば、待機はすぐに終了します。
- timeout がない場合、Click のみが実行されます。戻り名はありません。GetName を個別に読んでください。待機の終わりは timeout を示す場合があります。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ReceiveObjectName

クエリでオブジェクト名 single-click を要求します。

Bridge.ReceiveObjectName は Click(id) を呼び出し、GetName(id) が空になるまで max(0,timeout) まで待機します。一時停止は 25 ms までです。すでによく知られている名前であれば、待機はすぐに終了します。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ReceiveObjectName`.

#### 2. ReceiveObjectName

Bridge.ReceiveObjectName は Click(id) を呼び出し、GetName(id) が空になるまで max(0,timeout) まで待機します。一時停止は 25 ms までです。すでによく知られている名前であれば、待機はすぐに終了します。

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `ReceiveObjectName`.

timeout がない場合、Click のみが実行されます。戻り名はありません。GetName を個別に読んでください。待機の終わりは timeout を示す場合があります。


## 使用例

### 直接電話

```vb
# 直接電話
#
# クエリでオブジェクト名 single-click を要求します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # クエリでオブジェクト名 single-click を要求します。

    # クエリでオブジェクト名 single-click を要求します。
    UO.ReceiveObjectName("lasttarget")
End Sub
```

**パラメーターと実行の説明:**

- クエリでオブジェクト名 single-click を要求します。

### 明示的なオプション

```vb
# 明示的なオプション
#
# クエリでオブジェクト名 single-click を要求します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # Bridge.ReceiveObjectName は Click(id) を呼び出し、max(0,timeout) まで GetName(id) まで待機します。
    # 空の;一時停止は 25 ms までです。すでによく知られている名前であれば、待機はすぐに終了します。

    # Bridge.ReceiveObjectName は Click(id) を呼び出し、GetName(id) が空になるまで max(0,timeout) まで待機します。一時停止は 25 ms までです。すでによく知られている名前であれば、待機はすぐに終了します。
    If UO.Exists("lasttarget") Then
        UO.ReceiveObjectName("lasttarget", 1000)
    End If
End Sub
```

**パラメーターと実行の説明:**

- Bridge.ReceiveObjectName は Click(id) を呼び出し、GetName(id) が空になるまで max(0,timeout) まで待機します。一時停止は 25 ms までです。すでによく知られている名前であれば、待機はすぐに終了します。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# クエリでオブジェクト名 single-click を要求します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # timeout がない場合、Click のみが実行されます。戻り名はありません。GetName を個別に読んでください。
    # 待機の終わりは timeout を示す場合があります。

    # timeout がない場合、Click のみが実行されます。戻り名はありません。GetName を個別に読んでください。待機の終わりは timeout を示す場合があります。
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.ReceiveObjectName(id, 1000)
        UO.Print(UO.GetName(id))
    End If
End Sub
```

**パラメーターと実行の説明:**

- timeout がない場合、Click のみが実行されます。戻り名はありません。GetName を個別に読んでください。待機の終わりは timeout を示す場合があります。

---

[ru](API-UO-ReceiveObjectName) · [en](API-UO-ReceiveObjectName-en) · [uk](API-UO-ReceiveObjectName-uk) · [de](API-UO-ReceiveObjectName-de) · [fr](API-UO-ReceiveObjectName-fr) · [it](API-UO-ReceiveObjectName-it) · [es](API-UO-ReceiveObjectName-es) · [zh-tw](API-UO-ReceiveObjectName-zh-tw) · [ja](API-UO-ReceiveObjectName-ja) · [ko](API-UO-ReceiveObjectName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
