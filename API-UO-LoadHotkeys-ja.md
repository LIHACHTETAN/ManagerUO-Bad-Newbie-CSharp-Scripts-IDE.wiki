# UO.LoadHotkeys

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

保存されたマクロとホットキーをロードします。

## 正確な構文

```text
UO.LoadHotkeys() -> Unit
```

## パラメーター

引数はありません。

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- LoadHotkeys は、Invoke 経由で _world.Macros.Load を呼び出します。現在のマクロ テーブルはローカル プロファイル データに置き換えられます。
- 指定されたローカル データのみを変更または表示します。このコマンドにはサーバーの確認はありません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteLegacyManualAlias

保存されたマクロとホットキーをロードします。

LoadHotkeys は、Invoke 経由で _world.Macros.Load を呼び出します。現在のマクロ テーブルはローカル プロファイル データに置き換えられます。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteLegacyManualAlias`.

#### 2. LoadHotkeys

LoadHotkeys は、Invoke 経由で _world.Macros.Load を呼び出します。現在のマクロ テーブルはローカル プロファイル データに置き換えられます。

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `LoadHotkeys`.

指定されたローカル データのみを変更または表示します。このコマンドにはサーバーの確認はありません。


## 使用例

### 直接電話

```vb
# 直接電話
#
# 保存されたマクロとホットキーをロードします。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # 保存されたマクロとホットキーをロードします。

    # 保存されたマクロとホットキーをロードします。
    UO.LoadHotkeys()
End Sub
```

**パラメーターと実行の説明:**

- 保存されたマクロとホットキーをロードします。

### 明示的なオプション

```vb
# 明示的なオプション
#
# 保存されたマクロとホットキーをロードします。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # LoadHotkeys は、Invoke 経由で _world.Macros.Load を呼び出します。現在のマクロテーブルが置き換えられます
    # ローカルプロファイルデータ。

    # LoadHotkeys は、Invoke 経由で _world.Macros.Load を呼び出します。現在のマクロ テーブルはローカル プロファイル データに置き換えられます。
    UO.Print(UO.ProfileName())
    UO.LoadHotkeys()
End Sub
```

**パラメーターと実行の説明:**

- LoadHotkeys は、Invoke 経由で _world.Macros.Load を呼び出します。現在のマクロ テーブルはローカル プロファイル データに置き換えられます。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# 保存されたマクロとホットキーをロードします。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # 指定されたローカル データのみを変更または表示します。サーバー確認はこちらから
    # チームはありません。

    # 指定されたローカル データのみを変更または表示します。このコマンドにはサーバーの確認はありません。
    UO.LoadHotkeys()
    UO.Print("Macros loaded")
End Sub
```

**パラメーターと実行の説明:**

- 指定されたローカル データのみを変更または表示します。このコマンドにはサーバーの確認はありません。

---

[ru](API-UO-LoadHotkeys) · [en](API-UO-LoadHotkeys-en) · [uk](API-UO-LoadHotkeys-uk) · [de](API-UO-LoadHotkeys-de) · [fr](API-UO-LoadHotkeys-fr) · [it](API-UO-LoadHotkeys-it) · [es](API-UO-LoadHotkeys-es) · [zh-tw](API-UO-LoadHotkeys-zh-tw) · [ja](API-UO-LoadHotkeys-ja) · [ko](API-UO-LoadHotkeys-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
