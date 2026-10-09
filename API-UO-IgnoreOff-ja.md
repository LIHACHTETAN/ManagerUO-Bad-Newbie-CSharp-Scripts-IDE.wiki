# UO.IgnoreOff

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

通常の無視リストから 1 つの serial を削除します。

## 正確な構文

```text
UO.IgnoreOff(ObjID:Any) -> Unit
```

## パラメーター

- `id` — Serial/ID オブジェクト: Integer、数値/hex 文字列、または確立されたエイリアス ("lasttarget" など)。これはgraphic/typeではありません。アクションを実行する前に、ロードされたオブジェクトを確認してください。
- `ObjID` — Serial/ID オブジェクト: Integer、数値/hex 文字列、または確立されたエイリアス ("lasttarget" など)。これはgraphic/typeではありません。アクションを実行する前に、ロードされたオブジェクトを確認してください。
- `serialOrName` — Serial/ID オブジェクト: Integer、数値/hex 文字列、または確立されたエイリアス ("lasttarget" など)。これはgraphic/typeではありません。アクションを実行する前に、ロードされたオブジェクトを確認してください。

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- Bridge.Unignore は、State.IgnoredSerials から ID を削除します。他の serial および名前付き AddIgnoreList フィルターはクリアされません。アイテムは世界から削除されません。
- 検索フィルターのローカル変更。パケットは送信されません。
- 通常のクライアント host では、この状態データは manager.GetPersistentState から取得し、同じ世界・プロファイルのスクリプト、チャット、マクロで共有します。単一スクリプト専用ではありません。別プロセスや明示的に独立した InjectionRuntimeState は別状態です。プロファイルの読み込み・消去で置き換わり、保存した serial は現在の世界で確認が必要です。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

通常の無視リストから 1 つの serial を削除します。

Bridge.Unignore は、State.IgnoredSerials から ID を削除します。他の serial および名前付き AddIgnoreList フィルターはクリアされません。アイテムは世界から削除されません。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. Unignore

Bridge.Unignore は、State.IgnoredSerials から ID を削除します。他の serial および名前付き AddIgnoreList フィルターはクリアされません。アイテムは世界から削除されません。

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `Unignore`.

検索フィルターのローカル変更。パケットは送信されません。


## 使用例

### 直接電話

```vb
# 直接電話
#
# 通常の無視リストから 1 つの serial を削除します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # 通常の無視リストから 1 つの serial を削除します。

    # 通常の無視リストから 1 つの serial を削除します。
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.IgnoreOff(id)
    End If
End Sub
```

**パラメーターと実行の説明:**

- 通常の無視リストから 1 つの serial を削除します。

### 明示的なオプション

```vb
# 明示的なオプション
#
# 通常の無視リストから 1 つの serial を削除します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # Bridge.Unignore は、State.IgnoredSerials から ID を削除します。その他の serial および名前付きフィルター
    # AddIgnoreList はクリアされません。アイテムは世界から削除されません。

    # Bridge.Unignore は、State.IgnoredSerials から ID を削除します。他の serial および名前付き AddIgnoreList フィルターはクリアされません。アイテムは世界から削除されません。
    Dim id = UO.GetSerial("self")
    If UO.Exists(id) Then
        UO.IgnoreOff(id)
    End If
End Sub
```

**パラメーターと実行の説明:**

- Bridge.Unignore は、State.IgnoredSerials から ID を削除します。他の serial および名前付き AddIgnoreList フィルターはクリアされません。アイテムは世界から削除されません。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# 通常の無視リストから 1 つの serial を削除します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # 検索フィルターのローカル変更。パケットは送信されません。

    # 検索フィルターのローカル変更。パケットは送信されません。
    ApplyToLoaded(UO.GetSerial("lasttarget"))
End Sub

Sub ApplyToLoaded(id)
    # Exists はローカル オブジェクトの読み込みのみをチェックします
    If UO.Exists(id) Then
        UO.IgnoreOff(id)
    End If
End Sub
```

**パラメーターと実行の説明:**

- 検索フィルターのローカル変更。パケットは送信されません。

---

[ru](API-UO-IgnoreOff) · [en](API-UO-IgnoreOff-en) · [uk](API-UO-IgnoreOff-uk) · [de](API-UO-IgnoreOff-de) · [fr](API-UO-IgnoreOff-fr) · [it](API-UO-IgnoreOff-it) · [es](API-UO-IgnoreOff-es) · [zh-tw](API-UO-IgnoreOff-zh-tw) · [ja](API-UO-IgnoreOff-ja) · [ko](API-UO-IgnoreOff-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
