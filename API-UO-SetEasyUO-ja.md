# UO.SetEasyUO

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

文字列値を Windows registry EasyUO に書き込みます。

## 正確な構文

```text
UO.SetEasyUO(number:Any, value:Any) -> Unit
```

## パラメーター

- `number` — Integer 値の番号。*-プレフィックスなしで decimal 形式でフォーマットされます。
- `value` — ToString 経由でテキストメッセージを送信します。送信済みとして保存されます。

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- Windows では、書き込み権限 SetValue(decimalNumber,value,RegistryValueKind.String) を使用して HKCU\Software\EasyUO を開く/作成します。他の OS では、メッセージが表示されますが、記録されません。
- これは、現在のユーザーの registry への外部永続エントリであり、scoped global runtime やゲーム serial ではありません。 registryへのアクセスエラーは本機能では隠蔽されません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. SetEasyUO

文字列値を Windows registry EasyUO に書き込みます。

Windows では、書き込み権限 SetValue(decimalNumber,value,RegistryValueKind.String) を使用して HKCU\Software\EasyUO を開く/作成します。他の OS では、メッセージが表示されますが、記録されません。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `SetEasyUO`.

#### 2. SetEasyUO

Windows では、書き込み権限 SetValue(decimalNumber,value,RegistryValueKind.String) を使用して HKCU\Software\EasyUO を開く/作成します。他の OS では、メッセージが表示されますが、記録されません。

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `SetEasyUO`.

これは、現在のユーザーの registry への外部永続エントリであり、scoped global runtime やゲーム serial ではありません。 registryへのアクセスエラーは本機能では隠蔽されません。


## 使用例

### 直接電話

```vb
# 直接電話
#
# 文字列値を Windows registry EasyUO に書き込みます。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # 文字列値を Windows registry EasyUO に書き込みます。

    # 文字列値を Windows registry EasyUO に書き込みます。
    UO.SetEasyUO(9001, "manual-example")
End Sub
```

**パラメーターと実行の説明:**

- 文字列値を Windows registry EasyUO に書き込みます。

### 明示的なオプション

```vb
# 明示的なオプション
#
# 文字列値を Windows registry EasyUO に書き込みます。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # Windows では、書き込み権限付きで HKCU\Software\EasyUO を開く/作成します。
    # SetValue(decimalNumber、value、RegistryValueKind.String)。他の OS ではメッセージが表示されますが、メッセージは表示されません。
    # と書きます。

    # Windows では、書き込み権限 SetValue(decimalNumber,value,RegistryValueKind.String) を使用して HKCU\Software\EasyUO を開く/作成します。他の OS では、メッセージが表示されますが、記録されません。
    UO.SetEasyUO(9001, "")
End Sub
```

**パラメーターと実行の説明:**

- Windows では、書き込み権限 SetValue(decimalNumber,value,RegistryValueKind.String) を使用して HKCU\Software\EasyUO を開く/作成します。他の OS では、メッセージが表示されますが、記録されません。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# 文字列値を Windows registry EasyUO に書き込みます。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # これは、現在のユーザーの registry の外部永続エントリであり、scoped global runtime ではありません。
    # ゲームserial。 registryへのアクセスエラーは本機能では隠蔽されません。

    # これは、現在のユーザーの registry への外部永続エントリであり、scoped global runtime やゲーム serial ではありません。 registryへのアクセスエラーは本機能では隠蔽されません。
    UO.SetEasyUO(9001, "manual-example")
    UO.Print(UO.GetEasyUO(9001))
End Sub
```

**パラメーターと実行の説明:**

- これは、現在のユーザーの registry への外部永続エントリであり、scoped global runtime やゲーム serial ではありません。 registryへのアクセスエラーは本機能では隠蔽されません。

---

[ru](API-UO-SetEasyUO) · [en](API-UO-SetEasyUO-en) · [uk](API-UO-SetEasyUO-uk) · [de](API-UO-SetEasyUO-de) · [fr](API-UO-SetEasyUO-fr) · [it](API-UO-SetEasyUO-it) · [es](API-UO-SetEasyUO-es) · [zh-tw](API-UO-SetEasyUO-zh-tw) · [ja](API-UO-SetEasyUO-ja) · [ko](API-UO-SetEasyUO-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
