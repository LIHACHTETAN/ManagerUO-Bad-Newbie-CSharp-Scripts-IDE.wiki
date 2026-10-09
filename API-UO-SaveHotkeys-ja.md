# UO.SaveHotkeys

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

マクロとホットキーを保存します。

## 正確な構文

```text
UO.SaveHotkeys() -> Unit
```

## パラメーター

引数はありません。

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- SaveHotkeys は、Invoke 経由で _world.Macros.Save を呼び出します。現在のプロファイルのローカル マクロ テーブルが保存されます。
- 指定されたローカル データのみを変更または表示します。このコマンドにはサーバーの確認はありません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteLegacyManualAlias

マクロとホットキーを保存します。

SaveHotkeys は、Invoke 経由で _world.Macros.Save を呼び出します。現在のプロファイルのローカル マクロ テーブルが保存されます。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteLegacyManualAlias`.

#### 2. SaveHotkeys

SaveHotkeys は、Invoke 経由で _world.Macros.Save を呼び出します。現在のプロファイルのローカル マクロ テーブルが保存されます。

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `SaveHotkeys`.

指定されたローカル データのみを変更または表示します。このコマンドにはサーバーの確認はありません。


## 使用例

### 直接電話

```vb
# 直接電話
#
# マクロとホットキーを保存します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # マクロとホットキーを保存します。

    # マクロとホットキーを保存します。
    UO.SaveHotkeys()
End Sub
```

**パラメーターと実行の説明:**

- マクロとホットキーを保存します。

### 明示的なオプション

```vb
# 明示的なオプション
#
# マクロとホットキーを保存します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # SaveHotkeys は、Invoke 経由で _world.Macros.Save を呼び出します。ローカルマクロテーブルが保存されます
    # 現在のプロフィール。

    # SaveHotkeys は、Invoke 経由で _world.Macros.Save を呼び出します。現在のプロファイルのローカル マクロ テーブルが保存されます。
    UO.Print(UO.ProfileName())
    UO.SaveHotkeys()
End Sub
```

**パラメーターと実行の説明:**

- SaveHotkeys は、Invoke 経由で _world.Macros.Save を呼び出します。現在のプロファイルのローカル マクロ テーブルが保存されます。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# マクロとホットキーを保存します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # 指定されたローカル データのみを変更または表示します。サーバー確認はこちらから
    # チームはありません。

    # 指定されたローカル データのみを変更または表示します。このコマンドにはサーバーの確認はありません。
    UO.SaveHotkeys()
    UO.LoadHotkeys()
End Sub
```

**パラメーターと実行の説明:**

- 指定されたローカル データのみを変更または表示します。このコマンドにはサーバーの確認はありません。

---

[ru](API-UO-SaveHotkeys) · [en](API-UO-SaveHotkeys-en) · [uk](API-UO-SaveHotkeys-uk) · [de](API-UO-SaveHotkeys-de) · [fr](API-UO-SaveHotkeys-fr) · [it](API-UO-SaveHotkeys-it) · [es](API-UO-SaveHotkeys-es) · [zh-tw](API-UO-SaveHotkeys-zh-tw) · [ja](API-UO-SaveHotkeys-ja) · [ko](API-UO-SaveHotkeys-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
