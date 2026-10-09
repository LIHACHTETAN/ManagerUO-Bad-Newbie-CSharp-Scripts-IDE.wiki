# UO.Ignore

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

serial を通常の検索無視リストに追加または削除します。

## 正確な構文

```text
UO.Ignore(ObjID:Any) -> Unit
UO.Ignore(id:Any, stateValue:Any) -> Unit
UO.Ignore(id:Integer) -> Unit
UO.Ignore(id:String) -> Unit
```

## パラメーター

- `id` — Serial/ID オブジェクト: Integer、数値/hex 文字列、または確立されたエイリアス ("lasttarget" など)。これはgraphic/typeではありません。アクションを実行する前に、ロードされたオブジェクトを確認してください。
- `ObjID` — Serial/ID オブジェクト: Integer、数値/hex 文字列、または確立されたエイリアス ("lasttarget" など)。これはgraphic/typeではありません。アクションを実行する前に、ロードされたオブジェクトを確認してください。
- `stateValue` — オプションモード。数字 0 がオフになり、ゼロ以外の値がオンになります。 "off"、"false" (大文字と小文字は区別されません) および正確に "0" の行はオフになります。他の行には以下が含まれます。モード引数なし - 追加します。

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- Ignore(id) は bridge.Ignore(serial) を呼び出します。これにより、serial が State.IgnoredSerials に追加されます。 Ignore(id,stateValue)は、IgnoreまたはUnignoreを選択します。空でない文字列は true とみなされません。リストされたエスケープ ワードは個別に処理されます。
- これは検索フィルターであり、オブジェクトを非表示にしたり削除したりするものではありません。タイプ AddIgnoreList の名前付きフィルターは個別に保存されます。
- 通常のクライアント host では、この状態データは manager.GetPersistentState から取得し、同じ世界・プロファイルのスクリプト、チャット、マクロで共有します。単一スクリプト専用ではありません。別プロセスや明示的に独立した InjectionRuntimeState は別状態です。プロファイルの読み込み・消去で置き換わり、保存した serial は現在の世界で確認が必要です。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. Ignore

serial を通常の検索無視リストに追加または削除します。

Ignore(id) は bridge.Ignore(serial) を呼び出します。これにより、serial が State.IgnoredSerials に追加されます。 Ignore(id,stateValue)は、IgnoreまたはUnignoreを選択します。空でない文字列は true とみなされません。リストされたエスケープ ワードは個別に処理されます。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `Ignore`.

#### 2. Ignore

Ignore(id) は bridge.Ignore(serial) を呼び出します。これにより、serial が State.IgnoredSerials に追加されます。 Ignore(id,stateValue)は、IgnoreまたはUnignoreを選択します。空でない文字列は true とみなされません。リストされたエスケープ ワードは個別に処理されます。

これは検索フィルターであり、オブジェクトを非表示にしたり削除したりするものではありません。タイプ AddIgnoreList の名前付きフィルターは個別に保存されます。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `Ignore`.

#### 3. Unignore

これは検索フィルターであり、オブジェクトを非表示にしたり削除したりするものではありません。タイプ AddIgnoreList の名前付きフィルターは個別に保存されます。

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `Unignore`.

これは検索フィルターであり、オブジェクトを非表示にしたり削除したりするものではありません。タイプ AddIgnoreList の名前付きフィルターは個別に保存されます。


## 使用例

### 直接電話

```vb
# 直接電話
#
# serial を通常の検索無視リストに追加または削除します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # serial を通常の検索無視リストに追加または削除します。

    # serial を通常の検索無視リストに追加または削除します。
    UO.Ignore("lasttarget")
End Sub
```

**パラメーターと実行の説明:**

- serial を通常の検索無視リストに追加または削除します。

### 明示的なオプション

```vb
# 明示的なオプション
#
# serial を通常の検索無視リストに追加または削除します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # Ignore(id) は bridge.Ignore(serial) を呼び出します。これにより、serial が State.IgnoredSerials に追加されます。
    # Ignore(id,stateValue)は、IgnoreまたはUnignoreを選択します。空でない文字列はカウントできません
    # true: リストされたスイッチワードは個別に処理されます。

    # Ignore(id) は bridge.Ignore(serial) を呼び出します。これにより、serial が State.IgnoredSerials に追加されます。 Ignore(id,stateValue)は、IgnoreまたはUnignoreを選択します。空でない文字列は true とみなされません。リストされたエスケープ ワードは個別に処理されます。
    UO.Ignore("lasttarget", "off")
End Sub
```

**パラメーターと実行の説明:**

- Ignore(id) は bridge.Ignore(serial) を呼び出します。これにより、serial が State.IgnoredSerials に追加されます。 Ignore(id,stateValue)は、IgnoreまたはUnignoreを選択します。空でない文字列は true とみなされません。リストされたエスケープ ワードは個別に処理されます。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# serial を通常の検索無視リストに追加または削除します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # これは検索フィルターであり、オブジェクトを非表示にしたり削除したりするものではありません。タイプ AddIgnoreList の名前付きフィルター
    # 別々に保管されます。

    # これは検索フィルターであり、オブジェクトを非表示にしたり削除したりするものではありません。タイプ AddIgnoreList の名前付きフィルターは個別に保存されます。
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.Ignore(id, 1)
        UO.Print(UO.GetIgnoreList())
        UO.Ignore(id, 0)
    End If
End Sub
```

**パラメーターと実行の説明:**

- これは検索フィルターであり、オブジェクトを非表示にしたり削除したりするものではありません。タイプ AddIgnoreList の名前付きフィルターは個別に保存されます。

---

[ru](API-UO-Ignore) · [en](API-UO-Ignore-en) · [uk](API-UO-Ignore-uk) · [de](API-UO-Ignore-de) · [fr](API-UO-Ignore-fr) · [it](API-UO-Ignore-it) · [es](API-UO-Ignore-es) · [zh-tw](API-UO-Ignore-zh-tw) · [ja](API-UO-Ignore-ja) · [ko](API-UO-Ignore-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
