# UO.RenameMobile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

キャラクター/ペットの名前の変更をリクエストします。

## 正確な構文

```text
UO.RenameMobile(MobID:Any, NewName:Any) -> Unit
```

## パラメーター

- `mobile` — Serial/ID オブジェクト: Integer、数値/hex 文字列、または確立されたエイリアス ("lasttarget" など)。これはgraphic/typeではありません。アクションを実行する前に、ロードされたオブジェクトを確認してください。
- `MobID` — Serial/ID オブジェクト: Integer、数値/hex 文字列、または確立されたエイリアス ("lasttarget" など)。これはgraphic/typeではありません。アクションを実行する前に、ロードされたオブジェクトを確認してください。
- `newName` — ToString 経由でテキストメッセージを送信します。送信済みとして保存されます。
- `NewName` — ToString 経由でテキストメッセージを送信します。送信済みとして保存されます。

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- 順序は serial、次に新しい名前です。 Bridge.RenameMobile は GameActions.Rename(serial、name) を呼び出します。 API は CanChangeName をチェックせず、ローカルの Name 自体を変更しません。
- サーバーは名前を変更する権限をチェックします。ペットの場合は、まず MobileCanBeRenamed を確認してください。リクエストは名前が受け入れられることを保証するものではありません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

キャラクター/ペットの名前の変更をリクエストします。

順序は serial、次に新しい名前です。 Bridge.RenameMobile は GameActions.Rename(serial、name) を呼び出します。 API は CanChangeName をチェックせず、ローカルの Name 自体を変更しません。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. RenameMobile

順序は serial、次に新しい名前です。 Bridge.RenameMobile は GameActions.Rename(serial、name) を呼び出します。 API は CanChangeName をチェックせず、ローカルの Name 自体を変更しません。

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `RenameMobile`.

サーバーは名前を変更する権限をチェックします。ペットの場合は、まず MobileCanBeRenamed を確認してください。リクエストは名前が受け入れられることを保証するものではありません。


## 使用例

### 直接電話

```vb
# 直接電話
#
# キャラクター/ペットの名前の変更をリクエストします。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # キャラクター/ペットの名前の変更をリクエストします。

    # キャラクター/ペットの名前の変更をリクエストします。
    Dim id = UO.GetSerial("lasttarget")
    If UO.MobileCanBeRenamed(id) Then
        UO.RenameMobile(id, "Companion")
    End If
End Sub
```

**パラメーターと実行の説明:**

- キャラクター/ペットの名前の変更をリクエストします。

### 明示的なオプション

```vb
# 明示的なオプション
#
# キャラクター/ペットの名前の変更をリクエストします。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # 順序は serial、次に新しい名前です。 Bridge.RenameMobile は GameActions.Rename(serial,
    # name）。 API は CanChangeName をチェックせず、ローカル Name 自体を変更しません。

    # 順序は serial、次に新しい名前です。 Bridge.RenameMobile は GameActions.Rename(serial、name) を呼び出します。 API は CanChangeName をチェックせず、ローカルの Name 自体を変更しません。
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) And UO.MobileCanBeRenamed(id) Then
        UO.RenameMobile(id, "Guardian")
    End If
End Sub
```

**パラメーターと実行の説明:**

- 順序は serial、次に新しい名前です。 Bridge.RenameMobile は GameActions.Rename(serial、name) を呼び出します。 API は CanChangeName をチェックせず、ローカルの Name 自体を変更しません。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# キャラクター/ペットの名前の変更をリクエストします。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # サーバーは名前を変更する権限をチェックします。ペットの場合は、まず MobileCanBeRenamed を確認してください。
    # リクエストは名前が受け入れられることを保証するものではありません。

    # サーバーは名前を変更する権限をチェックします。ペットの場合は、まず MobileCanBeRenamed を確認してください。リクエストは名前が受け入れられることを保証するものではありません。
    RenamePet(UO.GetSerial("lasttarget"), "Companion")
End Sub

Sub RenamePet(id, name)
    # ローカル属性チェックによりリクエストの送信が可能になります
    If UO.MobileCanBeRenamed(id) And Len(name) > 0 Then
        UO.RenameMobile(id, name)
    End If
End Sub
```

**パラメーターと実行の説明:**

- サーバーは名前を変更する権限をチェックします。ペットの場合は、まず MobileCanBeRenamed を確認してください。リクエストは名前が受け入れられることを保証するものではありません。

---

[ru](API-UO-RenameMobile) · [en](API-UO-RenameMobile-en) · [uk](API-UO-RenameMobile-uk) · [de](API-UO-RenameMobile-de) · [fr](API-UO-RenameMobile-fr) · [it](API-UO-RenameMobile-it) · [es](API-UO-RenameMobile-es) · [zh-tw](API-UO-RenameMobile-zh-tw) · [ja](API-UO-RenameMobile-ja) · [ko](API-UO-RenameMobile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
