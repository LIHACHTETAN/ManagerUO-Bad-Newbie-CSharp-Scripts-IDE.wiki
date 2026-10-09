# UO.SaveConfig

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

現在のプロファイル ClassicUO を保存します。

## 正確な構文

```text
UO.SaveConfig() -> Unit
```

## パラメーター

引数はありません。

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- SaveConfig は、Invoke 経由で ProfileManager.SaveCurrentProfile を呼び出します。このコマンドはローカル プロファイル設定を書き込みます。パスは ProfileManager から取得されます。
- 指定されたローカル データのみを変更または表示します。このコマンドにはサーバーの確認はありません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. SaveConfig

現在のプロファイル ClassicUO を保存します。

SaveConfig は、Invoke 経由で ProfileManager.SaveCurrentProfile を呼び出します。このコマンドはローカル プロファイル設定を書き込みます。パスは ProfileManager から取得されます。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `SaveConfig`.

#### 2. SaveConfig

SaveConfig は、Invoke 経由で ProfileManager.SaveCurrentProfile を呼び出します。このコマンドはローカル プロファイル設定を書き込みます。パスは ProfileManager から取得されます。

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `SaveConfig`.

指定されたローカル データのみを変更または表示します。このコマンドにはサーバーの確認はありません。


## 使用例

### 直接電話

```vb
# 直接電話
#
# 現在のプロファイル ClassicUO を保存します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # 現在のプロファイル ClassicUO を保存します。

    # 現在のプロファイル ClassicUO を保存します。
    UO.SaveConfig()
End Sub
```

**パラメーターと実行の説明:**

- 現在のプロファイル ClassicUO を保存します。

### 明示的なオプション

```vb
# 明示的なオプション
#
# 現在のプロファイル ClassicUO を保存します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # SaveConfig は、Invoke 経由で ProfileManager.SaveCurrentProfile を呼び出します。コマンドは書きます
    # ローカルプロファイル設定。パスは ProfileManager から取得されます。

    # SaveConfig は、Invoke 経由で ProfileManager.SaveCurrentProfile を呼び出します。このコマンドはローカル プロファイル設定を書き込みます。パスは ProfileManager から取得されます。
    UO.Print(UO.ProfileName())
    UO.SaveConfig()
End Sub
```

**パラメーターと実行の説明:**

- SaveConfig は、Invoke 経由で ProfileManager.SaveCurrentProfile を呼び出します。このコマンドはローカル プロファイル設定を書き込みます。パスは ProfileManager から取得されます。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# 現在のプロファイル ClassicUO を保存します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # 指定されたローカル データのみを変更または表示します。サーバー確認はこちらから
    # チームはありません。

    # 指定されたローカル データのみを変更または表示します。このコマンドにはサーバーの確認はありません。
    UO.SaveConfig()
    UO.Print(UO.ShardPath())
End Sub
```

**パラメーターと実行の説明:**

- 指定されたローカル データのみを変更または表示します。このコマンドにはサーバーの確認はありません。

---

[ru](API-UO-SaveConfig) · [en](API-UO-SaveConfig-en) · [uk](API-UO-SaveConfig-uk) · [de](API-UO-SaveConfig-de) · [fr](API-UO-SaveConfig-fr) · [it](API-UO-SaveConfig-it) · [es](API-UO-SaveConfig-es) · [zh-tw](API-UO-SaveConfig-zh-tw) · [ja](API-UO-SaveConfig-ja) · [ko](API-UO-SaveConfig-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
