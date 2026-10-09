# UO.ResetProfile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

アクティブなプロファイルをデフォルト値にリセットします。

## 正確な構文

```text
UO.ResetProfile() -> Unit
```

## パラメーター

引数はありません。

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- ResetProfile は ProfileManager.ResetCurrentProfileToDefault を呼び出します。アクティブなプロファイルがない場合は、エラーが表示されます。ローカル設定を変更するため、保存されたユーザー値が失われる可能性があります。
- 指定されたローカル データのみを変更または表示します。このコマンドにはサーバーの確認はありません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteLegacyManualAlias

アクティブなプロファイルをデフォルト値にリセットします。

ResetProfile は ProfileManager.ResetCurrentProfileToDefault を呼び出します。アクティブなプロファイルがない場合は、エラーが表示されます。ローカル設定を変更するため、保存されたユーザー値が失われる可能性があります。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteLegacyManualAlias`.

#### 2. ResetProfile

ResetProfile は ProfileManager.ResetCurrentProfileToDefault を呼び出します。アクティブなプロファイルがない場合は、エラーが表示されます。ローカル設定を変更するため、保存されたユーザー値が失われる可能性があります。

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `ResetProfile`.

指定されたローカル データのみを変更または表示します。このコマンドにはサーバーの確認はありません。


## 使用例

### 直接電話

```vb
# 直接電話
#
# アクティブなプロファイルをデフォルト値にリセットします。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # アクティブなプロファイルをデフォルト値にリセットします。

    # アクティブなプロファイルをデフォルト値にリセットします。
    UO.ResetProfile()
End Sub
```

**パラメーターと実行の説明:**

- アクティブなプロファイルをデフォルト値にリセットします。

### 明示的なオプション

```vb
# 明示的なオプション
#
# アクティブなプロファイルをデフォルト値にリセットします。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # ResetProfile は ProfileManager.ResetCurrentProfileToDefault を呼び出します。アクティブなプロファイルがない場合は、
    # エラーが表示されます。ローカル設定を変更するため、ユーザー値が保存されます
    # 失われる可能性があります。

    # ResetProfile は ProfileManager.ResetCurrentProfileToDefault を呼び出します。アクティブなプロファイルがない場合は、エラーが表示されます。ローカル設定を変更するため、保存されたユーザー値が失われる可能性があります。
    UO.Print(UO.ProfileName())
    UO.ResetProfile()
End Sub
```

**パラメーターと実行の説明:**

- ResetProfile は ProfileManager.ResetCurrentProfileToDefault を呼び出します。アクティブなプロファイルがない場合は、エラーが表示されます。ローカル設定を変更するため、保存されたユーザー値が失われる可能性があります。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# アクティブなプロファイルをデフォルト値にリセットします。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # 指定されたローカル データのみを変更または表示します。サーバー確認はこちらから
    # チームはありません。

    # 指定されたローカル データのみを変更または表示します。このコマンドにはサーバーの確認はありません。
    UO.ResetProfile()
    UO.SaveConfig()
End Sub
```

**パラメーターと実行の説明:**

- 指定されたローカル データのみを変更または表示します。このコマンドにはサーバーの確認はありません。

---

[ru](API-UO-ResetProfile) · [en](API-UO-ResetProfile-en) · [uk](API-UO-ResetProfile-uk) · [de](API-UO-ResetProfile-de) · [fr](API-UO-ResetProfile-fr) · [it](API-UO-ResetProfile-it) · [es](API-UO-ResetProfile-es) · [zh-tw](API-UO-ResetProfile-zh-tw) · [ja](API-UO-ResetProfile-ja) · [ko](API-UO-ResetProfile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
