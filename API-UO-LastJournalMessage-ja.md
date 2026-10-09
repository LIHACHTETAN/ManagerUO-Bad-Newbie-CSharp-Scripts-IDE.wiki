# UO.LastJournalMessage

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

最新のローカル ログ エントリのテキストを読み取ります。

## 正確な構文

```text
UO.LastJournalMessage() -> Any
```

## パラメーター

引数はありません。

## 戻り値

String — 新しいエントリのテキスト。ログがない場合、またはエントリ自体に空のテキストが含まれている場合は、空の文字列。

## 動作

- 検索および Journal/GetJournal/LastJournalMessage は、現在のスクリプト内の 1 つのレコードのテキストとフィールドを保存します。新しいメッセージはこれらのフィールドを置き換えません。レコードが制限付きジャーナルから削除された場合、保持されたフィールドは残りますが、LineIndex/GetFoundedTextIndex は -1 を返します。次の検索または読み取りでは、別のエントリが選択されます。検索の失敗、インデックスの無効、およびこのスクリプトによるクリアにより、選択がリセットされます。
- Journal(0) と同じ方法で、Line* の選択とフィールドを更新します。
- プライマリディレクトリ: 

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

最新のローカル ログ エントリのテキストを読み取ります。

登録フォーム:
```text
UO.LastJournalMessage() -> Any
```

検索および Journal/GetJournal/LastJournalMessage は、現在のスクリプト内の 1 つのレコードのテキストとフィールドを保存します。新しいメッセージはこれらのフィールドを置き換えません。レコードが制限付きジャーナルから削除された場合、保持されたフィールドは残りますが、LineIndex/GetFoundedTextIndex は -1 を返します。次の検索または読み取りでは、別のエントリが選択されます。検索の失敗、インデックスの無効、およびこのスクリプトによるクリアにより、選択がリセットされます。

テストされたフラグメント C#:
```csharp
case "lastjournalmessage": return new InjectionValue(GetJournalText(0));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. GetJournalText

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

Journal(0) と同じ方法で、Line* の選択とフィールドを更新します。

テストされたフラグメント C#:
```csharp
public string GetJournalText(int index)
        {
            SelectJournalEntry(ReadJournalSnapshot(index));
            return selectedJournalEntry?.Text ?? string.Empty;
        }
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `GetJournalText`.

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

    VAR text = UO.LastJournalMessage()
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

    VAR text = UO.LastJournalMessage()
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
    VAR latest = UO.LastJournalMessage()
    UO.Print('Found: ' + matched)
    UO.Print('Latest: ' + latest)
END SUB
```

**パラメーターと実行の説明:**

- matched は、latest が読み取られるまで保存されるため、新たに選択しても変更されません。
- 最後のメッセージは、見つかったメッセージと異なる場合があります。 found > 0 は検索が成功したことを意味します。

---

[ru](API-UO-LastJournalMessage) · [en](API-UO-LastJournalMessage-en) · [uk](API-UO-LastJournalMessage-uk) · [de](API-UO-LastJournalMessage-de) · [fr](API-UO-LastJournalMessage-fr) · [it](API-UO-LastJournalMessage-it) · [es](API-UO-LastJournalMessage-es) · [zh-tw](API-UO-LastJournalMessage-zh-tw) · [ja](API-UO-LastJournalMessage-ja) · [ko](API-UO-LastJournalMessage-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
