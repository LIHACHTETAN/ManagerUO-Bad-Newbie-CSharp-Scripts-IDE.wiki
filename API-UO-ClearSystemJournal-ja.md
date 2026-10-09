# UO.ClearSystemJournal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

作成者名が System の行を削除します。

## 正確な構文

```text
UO.ClearSystemJournal() -> Unit
```

## パラメーター

引数はありません。

## 戻り値

Unit - 戻り値はありません。削除された行数は返されません。ヒット カウンタと現在のスクリプト選択がリセットされます。

## 動作

- 共有バッファはすべてのスクリプトで使用できます。削除された行は存在しません。他のスクリプトによって以前に保存されたスナップショットは残る場合がありますが、そのインデックスは -1 になります。
- System は作成者の名前で認識され、大文字と小文字は区別されません。これは一般的なログ フィルター ClassicUO です。
- プライマリディレクトリ: 

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteClientApiCompatibility

作成者名が System の行を削除します。この段階で、`DeleteSystemJournal` が呼び出されます。共有バッファはすべてのスクリプトで使用できます。削除された行はもう存在しません。他のスクリプトによって以前に保存されたスナップショットは残る場合がありますが、そのインデックスは -1 になります。 System は作成者の名前で認識され、大文字と小文字は区別されません。これは一般的なログ フィルター ClassicUO です。プライマリディレクトリ: 

```csharp
case "clearsystemjournal": bridge.DeleteSystemJournal(); SelectJournalEntry(null); return InjectionValue.Unit;
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. SelectJournalEntry

`SelectJournalEntry` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
private void SelectJournalEntry(JournalEntrySnapshot entry)
        {
            selectedJournalEntry = entry;
            foundedTextIndex = entry?.Index ?? -1;
            foundedTextId = -1;
        }
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `SelectJournalEntry`.

#### 3. DeleteSystemJournal

`DeleteSystemJournal` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public void DeleteSystemJournal() => Invoke(() =>
        {
            for (int i = JournalManager.Entries.Count - 1; i >= 0; --i)
            {
                if (string.Equals(JournalManager.Entries[i].Name, "System", StringComparison.OrdinalIgnoreCase))
                {
                    JournalManager.Entries.RemoveAt(i);
                }
            }
            _journalLine = Math.Min(_journalLine, JournalManager.Entries.Count);
            _journalMatchCount = 0;
            _lastJournalMatch = null;
        });
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `DeleteSystemJournal`.

外部コマンドの結果: Unit - 戻り値なし。削除された行数は返されません。ヒット カウンタと現在のスクリプト選択がリセットされます。


## 使用例

### 選択したログ領域をクリアします

```vb
# 選択したログ領域をクリアします
#
# 作成者名が System の行を削除します。
#
# Unit - 戻り値はありません。削除された行数は返されません。ヒット カウンタと現在のスクリプト選択がリセットされます。

SUB Main()
    # 議論はありません。 System 行のみが削除されます。
    # 最後の検索カウンタは 0 になります。 Print はクリア後に新しい行を追加する場合があります。

    # 議論はありません。 System 行のみが削除されます。
    UO.ClearSystemJournal()
    VAR count = UO.LineCount()
    UO.Print('Search matches after clear: ' + STR(count))
END SUB
```

**パラメーターと実行の説明:**

- 議論はありません。 System 行のみが削除されます。
- 最後の検索カウンタは 0 になります。 Print はクリア後に新しい行を追加する場合があります。

### 待つ前にクリアしてください

```vb
# 待つ前にクリアしてください
#
# 作成者名が System の行を削除します。
#
# Unit - 戻り値はありません。削除された行数は返されません。ヒット カウンタと現在のスクリプト選択がリセットされます。

SUB Main()
    # クリアはタイムスタンプが保存される前に行われます。 1000 - 待ち時間をミリ秒単位で制限します。
    # 通常、古いメッセージを除外するにはタイムスタンプで十分です。クリーンアップは他のスクリプトにも影響します。

    # クリアはタイムスタンプが保存される前に行われます。 1000 - 待ち時間をミリ秒単位で制限します。
    UO.ClearSystemJournal()
    VAR started = Now()
    VAR found = UO.WaitJournalLine(started, 'notice', 1000)
    UO.Print(STR(found))
END SUB
```

**パラメーターと実行の説明:**

- クリアはタイムスタンプが保存される前に行われます。 1000 - 待ち時間をミリ秒単位で制限します。
- 通常、古いメッセージを除外するにはタイムスタンプで十分です。クリーンアップは他のスクリプトにも影響します。

### 「選択したエントリをリセット」にチェックを入れます

```vb
# 「選択したエントリをリセット」にチェックを入れます
#
# 作成者名が System の行を削除します。
#
# Unit - 戻り値はありません。削除された行数は返されません。ヒット カウンタと現在のスクリプト選択がリセットされます。

SUB Main()
    # 現在のスクリプト index=-1 をクリアした後、バッファーの一部のみが削除された場合でも。
    # 変数 text には以前に読み取られたコピーが格納されており、GetFoundedText はすでにクリアされています。

    # 現在のスクリプト index=-1 をクリアした後、バッファーの一部のみが削除された場合でも。
    VAR text = UO.Journal(0)
    UO.ClearSystemJournal()
    VAR index = UO.LineIndex()
    UO.Print(STR(index))
END SUB
```

**パラメーターと実行の説明:**

- 現在のスクリプト index=-1 をクリアした後、バッファーの一部のみが削除された場合でも。
- 変数 text には以前に読み取られたコピーが格納されており、GetFoundedText はすでにクリアされています。

---

[ru](API-UO-ClearSystemJournal) · [en](API-UO-ClearSystemJournal-en) · [uk](API-UO-ClearSystemJournal-uk) · [de](API-UO-ClearSystemJournal-de) · [fr](API-UO-ClearSystemJournal-fr) · [it](API-UO-ClearSystemJournal-it) · [es](API-UO-ClearSystemJournal-es) · [zh-tw](API-UO-ClearSystemJournal-zh-tw) · [ja](API-UO-ClearSystemJournal-ja) · [ko](API-UO-ClearSystemJournal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
