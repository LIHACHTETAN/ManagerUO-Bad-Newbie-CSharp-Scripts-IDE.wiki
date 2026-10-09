# UO.IgnoreReset

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

無視された serial の通常のリストをクリアします。

## 正確な構文

```text
UO.IgnoreReset() -> Unit
```

## パラメーター

引数はありません。

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- Bridge.IgnoreReset は State.IgnoredSerials.Clear を呼び出します。一般的な bridge セッションの別の検索によって追加されたものも含め、このフィルターからすべての serial を削除します。
- 名前付き AddIgnoreList のクリア、オブジェクトの削除、または FindType 結果のリセットは行いません。
- 通常のクライアント host では、この状態データは manager.GetPersistentState から取得し、同じ世界・プロファイルのスクリプト、チャット、マクロで共有します。単一スクリプト専用ではありません。別プロセスや明示的に独立した InjectionRuntimeState は別状態です。プロファイルの読み込み・消去で置き換わり、保存した serial は現在の世界で確認が必要です。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. IgnoreReset

無視された serial の通常のリストをクリアします。

Bridge.IgnoreReset は State.IgnoredSerials.Clear を呼び出します。一般的な bridge セッションの別の検索によって追加されたものも含め、このフィルターからすべての serial を削除します。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `IgnoreReset`.

#### 2. IgnoreReset

Bridge.IgnoreReset は State.IgnoredSerials.Clear を呼び出します。一般的な bridge セッションの別の検索によって追加されたものも含め、このフィルターからすべての serial を削除します。

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `IgnoreReset`.

名前付き AddIgnoreList のクリア、オブジェクトの削除、または FindType 結果のリセットは行いません。


## 使用例

### 直接電話

```vb
# 直接電話
#
# 無視された serial の通常のリストをクリアします。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # 無視された serial の通常のリストをクリアします。

    # 無視された serial の通常のリストをクリアします。
    UO.IgnoreReset()
End Sub
```

**パラメーターと実行の説明:**

- 無視された serial の通常のリストをクリアします。

### 明示的なオプション

```vb
# 明示的なオプション
#
# 無視された serial の通常のリストをクリアします。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # Bridge.IgnoreReset は State.IgnoredSerials.Clear を呼び出します。このフィルターからすべての serial を削除します。
    # これには、一般的な bridge セッションの別の検索によって追加されたものも含まれます。

    # Bridge.IgnoreReset は State.IgnoredSerials.Clear を呼び出します。一般的な bridge セッションの別の検索によって追加されたものも含め、このフィルターからすべての serial を削除します。
    UO.Print(UO.GetIgnoreList())
    UO.IgnoreReset()
End Sub
```

**パラメーターと実行の説明:**

- Bridge.IgnoreReset は State.IgnoredSerials.Clear を呼び出します。一般的な bridge セッションの別の検索によって追加されたものも含め、このフィルターからすべての serial を削除します。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# 無視された serial の通常のリストをクリアします。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # 名前付き AddIgnoreList のクリア、オブジェクトの削除、または FindType 結果のリセットは行いません。

    # 名前付き AddIgnoreList のクリア、オブジェクトの削除、または FindType 結果のリセットは行いません。
    UO.Ignore("lasttarget")
    UO.IgnoreReset()
    UO.Print(UO.GetIgnoreList())
End Sub
```

**パラメーターと実行の説明:**

- 名前付き AddIgnoreList のクリア、オブジェクトの削除、または FindType 結果のリセットは行いません。

---

[ru](API-UO-IgnoreReset) · [en](API-UO-IgnoreReset-en) · [uk](API-UO-IgnoreReset-uk) · [de](API-UO-IgnoreReset-de) · [fr](API-UO-IgnoreReset-fr) · [it](API-UO-IgnoreReset-it) · [es](API-UO-IgnoreReset-es) · [zh-tw](API-UO-IgnoreReset-zh-tw) · [ja](API-UO-IgnoreReset-ja) · [ko](API-UO-IgnoreReset-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
