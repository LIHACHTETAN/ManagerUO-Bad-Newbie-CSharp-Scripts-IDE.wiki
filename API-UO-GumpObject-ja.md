# UO.GumpObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

後続の呼び出しのために既存のサーバー gump を選択します。

## 正確な構文

```text
UO.GumpObject(gumpId:Any) -> Unit
```

## パラメーター

- `id` — Integer: 最初に LocalSerial または ServerSerial に一致し、次に現在のリスト gumps のゼロ インデックスに一致します。これらは ID ボタンではありません。
- `gumpId` — Integer: 最初に LocalSerial または ServerSerial に一致し、次に現在のリスト gumps のゼロ インデックスに一致します。これらは ID ボタンではありません。

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- Bridge.SelectGump 節約します _selectedServerGump。もし serial 一致しないため、インデックスを取得します 0..count-1。見つかりません - 選択されました gump になる null とメッセージが表示されます。
- Gump が開かず、サーバーに応答が送信されません。インデックスはウィンドウの開閉時に変更されます。 stable の選択には、現在の serial/id を使用します。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteLegacyManualAlias

後続の呼び出しのために既存のサーバー gump を選択します。

Bridge.SelectGump 節約します _selectedServerGump。もし serial 一致しないため、インデックスを取得します 0..count-1。見つかりません - 選択されました gump になる null とメッセージが表示されます。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteLegacyManualAlias`.

#### 2. SelectGump

Bridge.SelectGump 節約します _selectedServerGump。もし serial 一致しないため、インデックスを取得します 0..count-1。見つかりません - 選択されました gump になる null とメッセージが表示されます。

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `SelectGump`.

Gump が開かず、サーバーに応答が送信されません。インデックスはウィンドウの開閉時に変更されます。 stable の選択には、現在の serial/id を使用します。


## 使用例

### 直接電話

```vb
# 直接電話
#
# 後続の呼び出しのために既存のサーバー gump を選択します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # 後続の呼び出しのために既存のサーバー gump を選択します。

    # 後続の呼び出しのために既存のサーバー gump を選択します。
    If UO.GumpExists(0) Then
        UO.GumpObject(0)
    End If
End Sub
```

**パラメーターと実行の説明:**

- 後続の呼び出しのために既存のサーバー gump を選択します。

### 明示的なオプション

```vb
# 明示的なオプション
#
# 後続の呼び出しのために既存のサーバー gump を選択します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # Bridge.SelectGump は _selectedServerGump を保存します。 serial が一致しない場合は、インデックスを取得します
    # 0..count-1。見つかりません - 選択されました gump になる null とメッセージが表示されます。

    # Bridge.SelectGump 節約します _selectedServerGump。もし serial 一致しないため、インデックスを取得します 0..count-1。見つかりません - 選択されました gump になる null とメッセージが表示されます。
    If UO.GetGumpsCount() > 0 Then
        Dim serial = UO.GetGumpSerial(0)
        UO.GumpObject(serial)
    End If
End Sub
```

**パラメーターと実行の説明:**

- Bridge.SelectGump 節約します _selectedServerGump。もし serial 一致しないため、インデックスを取得します 0..count-1。見つかりません - 選択されました gump になる null とメッセージが表示されます。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# 後続の呼び出しのために既存のサーバー gump を選択します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # Gump が開かず、サーバーに応答が送信されません。開閉時にインデックスが変化する
    # 窓。 stable の選択には、現在の serial/id を使用します。

    # Gump が開かず、サーバーに応答が送信されません。インデックスはウィンドウの開閉時に変更されます。 stable の選択には、現在の serial/id を使用します。
    If UO.GetGumpsCount() > 0 Then
        UO.GumpObject(0)
        UO.Print(UO.LastGump("gumpid"))
    End If
End Sub
```

**パラメーターと実行の説明:**

- Gump が開かず、サーバーに応答が送信されません。インデックスはウィンドウの開閉時に変更されます。 stable の選択には、現在の serial/id を使用します。

---

[ru](API-UO-GumpObject) · [en](API-UO-GumpObject-en) · [uk](API-UO-GumpObject-uk) · [de](API-UO-GumpObject-de) · [fr](API-UO-GumpObject-fr) · [it](API-UO-GumpObject-it) · [es](API-UO-GumpObject-es) · [zh-tw](API-UO-GumpObject-zh-tw) · [ja](API-UO-GumpObject-ja) · [ko](API-UO-GumpObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
