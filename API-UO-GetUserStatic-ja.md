# UO.GetUserStatic

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

保存されたユーザー static レコードを読み取ります。

## 正確な構文

```text
UO.GetUserStatic(id:Any) -> String
```

## パラメーター

- `id` — Integer ID、AddUserStaticを受信しました。世界のgraphic/typeやserialではありません。

## 戻り値

String - 保存されたシリアル化されたレコード。不明な ID は空の文字列を返します。

## 動作

- state.UserStatics.TryGetValue は文字列を解析せずに返します。幾何学表記 - "graphic|x|y|z|hue|map";古いテキストエントリは異なるテキストである可能性があります。
- 現在のローカル状態を読み取ります。パッケージ、target、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。
- 通常のクライアント host では、この状態データは manager.GetPersistentState から取得し、同じ世界・プロファイルのスクリプト、チャット、マクロで共有します。単一スクリプト専用ではありません。別プロセスや明示的に独立した InjectionRuntimeState は別状態です。プロファイルの読み込み・消去で置き換わり、保存した serial は現在の世界で確認が必要です。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. GetUserStatic

保存されたユーザー static レコードを読み取ります。

String - 保存されたシリアル化されたレコード。不明な ID は空の文字列を返します。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `GetUserStatic`.

現在のローカル状態を読み取ります。パッケージ、target、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。


## 使用例

### 直接電話

```vb
# 直接電話
#
# 保存されたユーザー static レコードを読み取ります。
#
# String - 保存されたシリアル化されたレコード。不明な ID は空の文字列を返します。

Sub Main()
    # 保存されたユーザー static レコードを読み取ります。

    # 保存されたユーザー static レコードを読み取ります。
    UO.Print(UO.GetUserStatic(1))
End Sub
```

**パラメーターと実行の説明:**

- 保存されたユーザー static レコードを読み取ります。

### 明示的なオプション

```vb
# 明示的なオプション
#
# 保存されたユーザー static レコードを読み取ります。
#
# String - 保存されたシリアル化されたレコード。不明な ID は空の文字列を返します。

Sub Main()
    # state.UserStatics.TryGetValue は文字列を解析せずに返します。幾何学表記 -
    # "graphic|x|y|z|hue|map";古いテキストエントリは異なるテキストである可能性があります。

    # state.UserStatics.TryGetValue は文字列を解析せずに返します。幾何学表記 - "graphic|x|y|z|hue|map";古いテキストエントリは異なるテキストである可能性があります。
    If UO.UserStaticExists(1) Then
        UO.Print(UO.GetUserStatic(1))
    End If
End Sub
```

**パラメーターと実行の説明:**

- state.UserStatics.TryGetValue は文字列を解析せずに返します。幾何学表記 - "graphic|x|y|z|hue|map";古いテキストエントリは異なるテキストである可能性があります。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# 保存されたユーザー static レコードを読み取ります。
#
# String - 保存されたシリアル化されたレコード。不明な ID は空の文字列を返します。

Sub Main()
    # 現在のローカル状態を読み取ります。パッケージ、target、自動アップデートはありません。別々の
    # 測定値ではさまざまな状態がわかります。

    # 現在のローカル状態を読み取ります。パッケージ、target、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。
    Dim records = UO.GetUserStatics()
    If UO.GetArrayLength(records) > 0 Then
        UO.Print(UO.GetUserStatic(records[0][0]))
    End If
End Sub
```

**パラメーターと実行の説明:**

- 現在のローカル状態を読み取ります。パッケージ、target、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。

---

[ru](API-UO-GetUserStatic) · [en](API-UO-GetUserStatic-en) · [uk](API-UO-GetUserStatic-uk) · [de](API-UO-GetUserStatic-de) · [fr](API-UO-GetUserStatic-fr) · [it](API-UO-GetUserStatic-it) · [es](API-UO-GetUserStatic-es) · [zh-tw](API-UO-GetUserStatic-zh-tw) · [ja](API-UO-GetUserStatic-ja) · [ko](API-UO-GetUserStatic-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
