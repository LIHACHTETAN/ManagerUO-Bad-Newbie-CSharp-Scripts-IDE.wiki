# UO.LastMessage

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

最新のローカル ログ エントリのテキストを読み取ります。

## 正確な構文

```text
UO.LastMessage() -> String
```

## パラメーター

引数はありません。

## 戻り値

String — 新しいエントリのテキスト。ログがない場合、またはエントリ自体に空のテキストが含まれている場合は、空の文字列。

## 動作

- この getter は新しいエントリを読み取りますが、以前の選択 GetFoundedText/Line* を保持します。最後のエントリを選択するには、LastJournalMessage または Journal(0) を使用します。
- プライマリディレクトリ: https://forum.yoko.com.ua/viewtopic.php?p=27633。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. LastMessage

最新のローカル ログ エントリのテキストを読み取ります。

登録フォーム:
```text
UO.LastMessage() -> String
```

この getter は新しいエントリを読み取りますが、以前の選択 GetFoundedText/Line* を保持します。最後のエントリを選択するには、LastJournalMessage または Journal(0) を使用します。

テストされたフラグメント C#:
```csharp
public string LastMessage() => bridge.LastMessage();
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `LastMessage`.

#### 2. LastMessage

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

プライマリディレクトリ: https://forum.yoko.com.ua/viewtopic.php?p=27633。

テストされたフラグメント C#:
```csharp
public string LastMessage() => GetJournalText(0);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `LastMessage`.

String — 新しいエントリのテキスト。ログがない場合、またはエントリ自体に空のテキストが含まれている場合は、空の文字列。


## 使用例

### テキストを読んで保存する

```vb
# テキストを読んで保存する
#
# 最新のローカル ログ エントリのテキストを読み取ります。
#
# String — 新しいエントリのテキスト。ログがない場合、またはエントリ自体に空の文字列が含まれている場合は空の文字列
# テキスト。

SUB Main()
    # 引数はありません。 text は現在の最後の行をコピーします。
    # 読み終わった後の印刷自体が最後のメッセージになる場合があります。

    VAR text = UO.LastMessage()
    UO.Print(text)
END SUB
```

**パラメーターと実行の説明:**

- 引数はありません。 text は現在の最後の行をコピーします。
- 読み終わった後の印刷自体が最後のメッセージになる場合があります。

### 部分文字列をチェックする

```vb
# 部分文字列をチェックする
#
# 最新のローカル ログ エントリのテキストを読み取ります。
#
# String — 新しいエントリのテキスト。ログがない場合、またはエントリ自体に空の文字列が含まれている場合は空の文字列
# テキスト。

SUB Main()
    # InStr は、1 または 0 からの位置を返します。最後の行のみがチェックされます。
    # 雑誌全体を検索するには、InJournal を使用します。

    VAR text = UO.LastMessage()
    IF InStr(text, 'bank') > 0 THEN
        UO.Print('Text contains bank')
    END IF
END SUB
```

**パラメーターと実行の説明:**

- InStr は、1 または 0 からの位置を返します。最後の行のみがチェックされます。
- 雑誌全体を検索するには、InJournal を使用します。

### 検索結果と比較する

```vb
# 検索結果と比較する
#
# 最新のローカル ログ エントリのテキストを読み取ります。
#
# String — 新しいエントリのテキスト。ログがない場合、またはエントリ自体に空の文字列が含まれている場合は空の文字列
# テキスト。

SUB Main()
    # matched は、latest が読み取られるまで保存されるため、新たに選択しても変更されません。
    # 最後のメッセージは、見つかったメッセージと異なる場合があります。 found > 0 は検索が成功したことを意味します。

    VAR found = UO.InJournal('needle')
    VAR matched = UO.GetFoundedText()
    VAR latest = UO.LastMessage()
    UO.Print('Found: ' + matched)
    UO.Print('Latest: ' + latest)
END SUB
```

**パラメーターと実行の説明:**

- matched は、latest が読み取られるまで保存されるため、新たに選択しても変更されません。
- 最後のメッセージは、見つかったメッセージと異なる場合があります。 found > 0 は検索が成功したことを意味します。

---

[ru](API-UO-LastMessage) · [en](API-UO-LastMessage-en) · [uk](API-UO-LastMessage-uk) · [de](API-UO-LastMessage-de) · [fr](API-UO-LastMessage-fr) · [it](API-UO-LastMessage-it) · [es](API-UO-LastMessage-es) · [zh-tw](API-UO-LastMessage-zh-tw) · [ja](API-UO-LastMessage-ja) · [ko](API-UO-LastMessage-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
