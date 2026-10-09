# UO.ClearJournal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

共有ローカルログから行を削除します。

## 正確な構文

```text
UO.ClearJournal() -> Unit
```

## パラメーター

引数はありません。

## 戻り値

Unit - 戻り値はありません。削除された行数は返されません。ヒット カウンタと現在のスクリプト選択がリセットされます。

## 動作

- 共有バッファはすべてのスクリプトで使用できます。削除された行は存在しません。他のスクリプトによって以前に保存されたスナップショットは残る場合がありますが、そのインデックスは -1 になります。
- テキスト フィルターを使用しない場合、System を含むバッファー Classic UO 全体がクリアされます。ローカル ログ ファイルとサーバー メッセージは削除されません。
- プライマリディレクトリ: 

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteClientApiCompatibility

共有ローカルログから行を削除します。共有バッファはすべてのスクリプトで使用できます。削除された行はもう存在しません。他のスクリプトによって以前に保存されたスナップショットは残る場合がありますが、そのインデックスは -1 になります。テキスト フィルターを使用しない場合、System を含むバッファー Classic UO 全体がクリアされます。ローカル ログ ファイルとサーバー メッセージは削除されません。プライマリディレクトリ: 

```csharp
case "clearjournal": DeleteJournal(); return InjectionValue.Unit;
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. DeleteJournal

`DeleteJournal` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。この段階で、`DeleteJournal` が呼び出されます。

```csharp
public void DeleteJournal()
        {
            bridge.DeleteJournal();
            SelectJournalEntry(null);
        }
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `DeleteJournal`.

#### 3. DeleteJournal

`DeleteJournal` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public void DeleteJournal(InjectionValue text) => DeleteJournal((string)text);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `DeleteJournal`.

#### 4. DeleteJournal

`DeleteJournal` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。この段階で、`DeleteJournal` が呼び出されます。

```csharp
public void DeleteJournal(string text)
        {
            bridge.DeleteJournal(text);
            SelectJournalEntry(null);
        }
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `DeleteJournal`.

#### 5. DeleteJournal

`DeleteJournal` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public void DeleteJournal() => Invoke(() =>
        {
            JournalManager.Entries.Clear();
            _journalLine = 0;
            _journalMatchCount = 0;
            _lastJournalMatch = null;
        });
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `DeleteJournal`.

#### 6. DeleteJournal

`DeleteJournal` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public void DeleteJournal(string text) => Invoke(() =>
        {
            string[] patterns = SplitPatterns(text);
            for (int i = JournalManager.Entries.Count - 1; i >= 0; --i)
            {
                if (Matches(JournalManager.Entries[i].Text, patterns))
                {
                    JournalManager.Entries.RemoveAt(i);
                }
            }
            _journalLine = Math.Min(_journalLine, JournalManager.Entries.Count);
            _journalMatchCount = 0;
            _lastJournalMatch = null;
        });
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `DeleteJournal`.

外部コマンドの結果: Unit - 戻り値なし。削除された行数は返されません。ヒット カウンタと現在のスクリプト選択がリセットされます。


## 使用例

### 選択したログ領域をクリアします

```vb
# 選択したログ領域をクリアします
#
# 共有ローカルログから行を削除します。
#
# Unit - 戻り値はありません。削除された行数は返されません。ヒット カウンタと現在のスクリプト選択がリセットされます。

SUB Main()
    # 議論はありません。共有バッファのすべての行が削除されます。
    # 最後の検索カウンタは 0 になります。 Print はクリア後に新しい行を追加する場合があります。

    # 議論はありません。共有バッファのすべての行が削除されます。
    UO.ClearJournal()
    VAR count = UO.LineCount()
    UO.Print('Search matches after clear: ' + STR(count))
END SUB
```

**パラメーターと実行の説明:**

- 議論はありません。共有バッファのすべての行が削除されます。
- 最後の検索カウンタは 0 になります。 Print はクリア後に新しい行を追加する場合があります。

### 待つ前にクリアしてください

```vb
# 待つ前にクリアしてください
#
# 共有ローカルログから行を削除します。
#
# Unit - 戻り値はありません。削除された行数は返されません。ヒット カウンタと現在のスクリプト選択がリセットされます。

SUB Main()
    # クリアはタイムスタンプが保存される前に行われます。 1000 - 待ち時間をミリ秒単位で制限します。
    # 通常、古いメッセージを除外するにはタイムスタンプで十分です。クリーンアップは他のスクリプトにも影響します。

    # クリアはタイムスタンプが保存される前に行われます。 1000 - 待ち時間をミリ秒単位で制限します。
    UO.ClearJournal()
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
# 共有ローカルログから行を削除します。
#
# Unit - 戻り値はありません。削除された行数は返されません。ヒット カウンタと現在のスクリプト選択がリセットされます。

SUB Main()
    # 現在のスクリプト index=-1 をクリアした後、バッファーの一部のみが削除された場合でも。
    # 変数 text には以前に読み取られたコピーが格納されており、GetFoundedText はすでにクリアされています。

    # 現在のスクリプト index=-1 をクリアした後、バッファーの一部のみが削除された場合でも。
    VAR text = UO.Journal(0)
    UO.ClearJournal()
    VAR index = UO.LineIndex()
    UO.Print(STR(index))
END SUB
```

**パラメーターと実行の説明:**

- 現在のスクリプト index=-1 をクリアした後、バッファーの一部のみが削除された場合でも。
- 変数 text には以前に読み取られたコピーが格納されており、GetFoundedText はすでにクリアされています。

---

[ru](API-UO-ClearJournal) · [en](API-UO-ClearJournal-en) · [uk](API-UO-ClearJournal-uk) · [de](API-UO-ClearJournal-de) · [fr](API-UO-ClearJournal-fr) · [it](API-UO-ClearJournal-it) · [es](API-UO-ClearJournal-es) · [zh-tw](API-UO-ClearJournal-zh-tw) · [ja](API-UO-ClearJournal-ja) · [ko](API-UO-ClearJournal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
