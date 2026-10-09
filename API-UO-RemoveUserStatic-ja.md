# UO.RemoveUserStatic

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

ID によってユーザー static レコードを削除します。

## 正確な構文

```text
UO.RemoveUserStatic(ID:Any) -> Any
```

## パラメーター

- `ID` — Integer ID、AddUserStatic が返されました。 graphic/typeではありません。

## 戻り値

Integer Boolean: 1 - エントリは削除されました。0 - ID はありませんでした。

## 動作

- 最初の state.UserStatics.Remove;削除が成功した場合のみ、bridge.RemoveUserStatic(id) が呼び出されます。削除は標準の静的マップ ファイルには適用されません。
- ローカルのカスタム ジオメトリが現在の状態から削除されます。サーバー項目およびその他の ID は変更されません。
- 通常のクライアント host では、この状態データは manager.GetPersistentState から取得し、同じ世界・プロファイルのスクリプト、チャット、マクロで共有します。単一スクリプト専用ではありません。別プロセスや明示的に独立した InjectionRuntimeState は別状態です。プロファイルの読み込み・消去で置き換わり、保存した serial は現在の世界で確認が必要です。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

ID によってユーザー static レコードを削除します。

最初の state.UserStatics.Remove;削除が成功した場合のみ、bridge.RemoveUserStatic(id) が呼び出されます。削除は標準の静的マップ ファイルには適用されません。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. RemoveUserStatic

最初の state.UserStatics.Remove;削除が成功した場合のみ、bridge.RemoveUserStatic(id) が呼び出されます。削除は標準の静的マップ ファイルには適用されません。

Integer Boolean: 1 - エントリは削除されました。0 - ID はありませんでした。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `RemoveUserStatic`.

ローカルのカスタム ジオメトリが現在の状態から削除されます。サーバー項目およびその他の ID は変更されません。


## 使用例

### 直接電話

```vb
# 直接電話
#
# ID によってユーザー static レコードを削除します。
#
# Integer Boolean: 1 - エントリは削除されました。0 - ID はありませんでした。

Sub Main()
    # ID によってユーザー static レコードを削除します。

    # ID によってユーザー static レコードを削除します。
    UO.Print(UO.RemoveUserStatic(1))
End Sub
```

**パラメーターと実行の説明:**

- ID によってユーザー static レコードを削除します。

### 明示的なオプション

```vb
# 明示的なオプション
#
# ID によってユーザー static レコードを削除します。
#
# Integer Boolean: 1 - エントリは削除されました。0 - ID はありませんでした。

Sub Main()
    # 最初の state.UserStatics.Remove;削除が成功した場合にのみ呼び出されます
    # bridge.RemoveUserStatic(id)。削除は標準の静的マップ ファイルには適用されません。

    # 最初の state.UserStatics.Remove;削除が成功した場合のみ、bridge.RemoveUserStatic(id) が呼び出されます。削除は標準の静的マップ ファイルには適用されません。
    If UO.UserStaticExists(1) Then
        UO.Print(UO.RemoveUserStatic(1))
    End If
End Sub
```

**パラメーターと実行の説明:**

- 最初の state.UserStatics.Remove;削除が成功した場合のみ、bridge.RemoveUserStatic(id) が呼び出されます。削除は標準の静的マップ ファイルには適用されません。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# ID によってユーザー static レコードを削除します。
#
# Integer Boolean: 1 - エントリは削除されました。0 - ID はありませんでした。

Sub Main()
    # ローカルのカスタム ジオメトリが現在の状態から削除されます。サーバーアイテムと
    # 他のIDは変化しません。

    # ローカルのカスタム ジオメトリが現在の状態から削除されます。サーバー項目およびその他の ID は変更されません。
    Dim records = UO.GetUserStatics()
    If UO.GetArrayLength(records) > 0 Then
        Dim id = records[0][0]
        UO.Print(UO.RemoveUserStatic(id))
        UO.Print(UO.UserStaticExists(id))
    End If
End Sub
```

**パラメーターと実行の説明:**

- ローカルのカスタム ジオメトリが現在の状態から削除されます。サーバー項目およびその他の ID は変更されません。

---

[ru](API-UO-RemoveUserStatic) · [en](API-UO-RemoveUserStatic-en) · [uk](API-UO-RemoveUserStatic-uk) · [de](API-UO-RemoveUserStatic-de) · [fr](API-UO-RemoveUserStatic-fr) · [it](API-UO-RemoveUserStatic-it) · [es](API-UO-RemoveUserStatic-es) · [zh-tw](API-UO-RemoveUserStatic-zh-tw) · [ja](API-UO-RemoveUserStatic-ja) · [ko](API-UO-RemoveUserStatic-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
