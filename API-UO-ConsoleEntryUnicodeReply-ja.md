# UO.ConsoleEntryUnicodeReply

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

MessageManager.SendServerPromptResponse 経由でアクティブ サーバー prompt にテキストで返信します。

## 正確な構文

```text
UO.ConsoleEntryUnicodeReply(Text:Any) -> Unit
```

## パラメーター

- `Text` — 文字列に変換される値。空の文字列は空の応答として送信されます。

## 戻り値

Unit - 戻り値はありません。

## 動作

- 両チームは ReplyServerPrompt に送られます。パッケージ タイプ ASCII/Unicode は、保存された状態 server prompt に基づいて選択されます。コマンド名によって別のエンコーディングが強制されることはありません。アクティブな prompt が存在しない場合、マネージャーは応答を送信しません。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteClientApiCompatibility

MessageManager.SendServerPromptResponse 経由でアクティブ サーバー prompt にテキストで返信します。この段階で、`ReplyServerPrompt` が呼び出されます。両チームともReplyServerPromptへ向かう。パッケージ タイプ ASCII/Unicode は、保存された状態 server prompt に基づいて選択されます。コマンド名によって別のエンコーディングが強制されることはありません。アクティブな prompt が存在しない場合、マネージャーは応答を送信しません。

```csharp
case "consoleentryunicodereply": bridge.ReplyServerPrompt(Text(0)); return InjectionValue.Unit;
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. ReplyServerPrompt

`ReplyServerPrompt` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public void ReplyServerPrompt(string text) => Invoke(() => _world.MessageManager.SendServerPromptResponse(text ?? string.Empty));
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `ReplyServerPrompt`.

#### 3. SendServerPromptResponse

`SendServerPromptResponse` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public void SendServerPromptResponse(string text)
        {
            if (PromptData.Prompt == ConsolePrompt.ASCII)
            {
                NetClient.Socket.Send_ASCIIPromptResponse(_world, text, text.Length < 1);
            }
            else if (PromptData.Prompt == ConsolePrompt.Unicode)
            {
                NetClient.Socket.Send_UnicodePromptResponse(_world, text, Settings.GlobalSettings.Language, text.Length < 1);
            }

            PromptData = default;
        }
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/MessageManager.cs`; 機能 `SendServerPromptResponse`.

外部コマンドの結果: Unit - 戻り値なし。


## 使用例

### prompt に返信

```vb
# prompt に返信
#
# MessageManager.SendServerPromptResponse 経由でアクティブ サーバー prompt にテキストで返信します。
#
# Unit - 戻り値はありません。

SUB Main()
    # 送信とは、現在のサーバー入力リクエストを指します。

    # 送信とは、現在のサーバー入力リクエストを指します。
    UO.ConsoleEntryUnicodeReply('reply')
END SUB
```

**パラメーターと実行の説明:**

- 送信とは、現在のサーバー入力リクエストを指します。

### 空の答え

```vb
# 空の答え
#
# MessageManager.SendServerPromptResponse 経由でアクティブ サーバー prompt にテキストで返信します。
#
# Unit - 戻り値はありません。

SUB Main()
    # 空のテキストは空の応答としてマネージャーに送信されます。

    # 空のテキストは空の応答としてマネージャーに送信されます。
    UO.ConsoleEntryUnicodeReply('')
END SUB
```

**パラメーターと実行の説明:**

- 空のテキストは空の応答としてマネージャーに送信されます。

### 変数からの応答

```vb
# 変数からの応答
#
# MessageManager.SendServerPromptResponse 経由でアクティブ サーバー prompt にテキストで返信します。
#
# Unit - 戻り値はありません。

SUB Main()
    # 変数名は、選択したフォーマット server prompt には影響しません。

    # 変数名は、選択したフォーマット server prompt には影響しません。
    VAR reply = 'New item name'
    UO.ConsoleEntryUnicodeReply(reply)
END SUB
```

**パラメーターと実行の説明:**

- 変数名は、選択したフォーマット server prompt には影響しません。

---

[ru](API-UO-ConsoleEntryUnicodeReply) · [en](API-UO-ConsoleEntryUnicodeReply-en) · [uk](API-UO-ConsoleEntryUnicodeReply-uk) · [de](API-UO-ConsoleEntryUnicodeReply-de) · [fr](API-UO-ConsoleEntryUnicodeReply-fr) · [it](API-UO-ConsoleEntryUnicodeReply-it) · [es](API-UO-ConsoleEntryUnicodeReply-es) · [zh-tw](API-UO-ConsoleEntryUnicodeReply-zh-tw) · [ja](API-UO-ConsoleEntryUnicodeReply-ja) · [ko](API-UO-ConsoleEntryUnicodeReply-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
