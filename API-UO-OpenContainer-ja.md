# UO.OpenContainer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

コンテナを開くリクエスト。

## 正確な構文

```text
UO.OpenContainer(id:Any) -> Unit
UO.OpenContainer(id:Any, timeout:Any) -> Unit
```

## パラメーター

- `id` — Serial/ID オブジェクト: Integer、数値/hex 文字列、または確立されたエイリアス ("lasttarget" など)。これはgraphic/typeではありません。アクションを実行する前に、ロードされたオブジェクトを確認してください。
- `timeout` — オプションの Integer、ミリ秒。デフォルトは0。負の値は期待値を追加しません。

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- Bridge.OpenContainer は、timeout>0 の場合にのみ、UseObject(id) を呼び出し、次に Wait(timeout) を呼び出します。一時停止は固定されています。コンテナの存在/内容はチェックされません。
- timeout がない場合、一時停止はありません。一時停止の終了は、コンテンツが開かれた、または完全にロードされたという証拠とみなされるべきではありません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. OpenContainer

コンテナを開くリクエスト。

Bridge.OpenContainer は、timeout>0 の場合にのみ、UseObject(id) を呼び出し、次に Wait(timeout) を呼び出します。一時停止は固定されています。コンテナの存在/内容はチェックされません。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `OpenContainer`.

#### 2. OpenContainer

Bridge.OpenContainer は、timeout>0 の場合にのみ、UseObject(id) を呼び出し、次に Wait(timeout) を呼び出します。一時停止は固定されています。コンテナの存在/内容はチェックされません。

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `OpenContainer`.

timeout がない場合、一時停止はありません。一時停止の終了は、コンテンツが開かれた、または完全にロードされたという証拠とみなされるべきではありません。


## 使用例

### 直接電話

```vb
# 直接電話
#
# コンテナを開くリクエスト。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # コンテナを開くリクエスト。

    # コンテナを開くリクエスト。
    UO.OpenContainer("lasttarget")
End Sub
```

**パラメーターと実行の説明:**

- コンテナを開くリクエスト。

### 明示的なオプション

```vb
# 明示的なオプション
#
# コンテナを開くリクエスト。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # Bridge.OpenContainer は、timeout>0 の場合にのみ、UseObject(id) を呼び出し、次に Wait(timeout) を呼び出します。一時停止
    # 固定;コンテナの存在/内容はチェックされません。

    # Bridge.OpenContainer は、timeout>0 の場合にのみ、UseObject(id) を呼び出し、次に Wait(timeout) を呼び出します。一時停止は固定されています。コンテナの存在/内容はチェックされません。
    If UO.Exists("lasttarget") Then
        UO.OpenContainer("lasttarget", 1000)
    End If
End Sub
```

**パラメーターと実行の説明:**

- Bridge.OpenContainer は、timeout>0 の場合にのみ、UseObject(id) を呼び出し、次に Wait(timeout) を呼び出します。一時停止は固定されています。コンテナの存在/内容はチェックされません。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# コンテナを開くリクエスト。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # timeout がない場合、一時停止はありません。休止の終了は、開始または完了の証拠とみなされるべきではありません。
    # ダウンロードコンテンツ。

    # timeout がない場合、一時停止はありません。一時停止の終了は、コンテンツが開かれた、または完全にロードされたという証拠とみなされるべきではありません。
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.OpenContainer(id, 1000)
        UO.Print(UO.GetName(id))
    End If
End Sub
```

**パラメーターと実行の説明:**

- timeout がない場合、一時停止はありません。一時停止の終了は、コンテンツが開かれた、または完全にロードされたという証拠とみなされるべきではありません。

---

[ru](API-UO-OpenContainer) · [en](API-UO-OpenContainer-en) · [uk](API-UO-OpenContainer-uk) · [de](API-UO-OpenContainer-de) · [fr](API-UO-OpenContainer-fr) · [it](API-UO-OpenContainer-it) · [es](API-UO-OpenContainer-es) · [zh-tw](API-UO-OpenContainer-zh-tw) · [ja](API-UO-OpenContainer-ja) · [ko](API-UO-OpenContainer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
