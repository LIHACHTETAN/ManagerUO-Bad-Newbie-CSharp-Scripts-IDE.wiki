# UO.WaitingForJournalText

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

追加の比較モードとオプションのスキル/アイテムの起動を含むテキストが期待されます。

## 正確な構文

```text
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String) -> Unit
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String, equals:Integer) -> Unit
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String, equals:Integer, ignoreCase:Integer) -> Unit
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String, equals:Integer, ignoreCase:Integer, skillNameOrObjectId:Any) -> Unit
```

## パラメーター

- `startTime` — 必須ラベル Now()、runtime の開始から Integer ミリ秒。 startTime 以上のラベルが付いた行がチェックされます。 0 には、ラベルがゼロのエントリが含まれます。
- `maxDelay` — 必須の最大待機時間 (ミリ秒単位)。 0 と負の値は、無限の待機ではなく 1 つの即時パスを意味します。
- `text` — 検索された部分文字列または | を介した複数の代替文字列 (例: success|failed)。各選択肢の端にあるスペースは削除され、空の選択肢はスキップされます。これは正規表現ではなくプレーンテキストです。空ではないテンプレートを使用してください。
- `equals` — オプションの Integer: 0 (デフォルト) - 部分文字列。ゼロ以外の値 - すべてのテキストは 1 つの選択肢と一致する必要があります。
- `ignoreCase` — オプションの Integer: 0 (デフォルト) - 大文字と小文字が区別されます。ゼロ以外 - 無視します。
- `skillNameOrObjectId` — 名前、serial/hex 文字列または解決可能なオブジェクト エイリアスによるオプションのスキル。スキルの名前が最初に認識され、それ以外の場合はオブジェクトが使用されます。 0/空の文字列はアクションを無効にします。スキル/アイテムは検索前に一度発動します。

## 戻り値

Unit - 戻り値はありません。呼び出しを変数に割り当てません。完了後、GetFoundedTextIndex >= 0 は、選択したエントリがまだ利用可能であることを意味します。 -1 - 見つからない/レコードが削除されました。 GetFoundedTextID は、選択が成功した場合にのみ、一致する代替案を表示します。

## 動作

- 検索および Journal/GetJournal/LastJournalMessage は、現在のスクリプト内の 1 つのレコードのテキストとフィールドを保存します。新しいメッセージはこれらのフィールドを置き換えません。レコードが制限付きジャーナルから削除された場合、保持されたフィールドは残りますが、LineIndex/GetFoundedTextIndex は -1 を返します。次の検索または読み取りでは、別のエントリが選択されます。検索の失敗、インデックスの無効、およびこのスクリプトによるクリアにより、選択がリセットされます。
- 最大 25 ミリ秒の一時停止を伴うポーリング。スクリプトを停止すると中断されます。空の代替リストではテキストが見つかりません。 Boolean の結果については、独自のパラメーターとゼロ タイムアウトの意味を持つ WaitJournalLine を使用します。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. WaitingForJournalText

追加の比較モードとオプションのスキル/アイテムの起動を含むテキストが期待されます。

登録フォーム:
```text
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String) -> Unit
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String, equals:Integer) -> Unit
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String, equals:Integer, ignoreCase:Integer) -> Unit
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String, equals:Integer, ignoreCase:Integer, skillNameOrObjectId:Any) -> Unit
```

検索および Journal/GetJournal/LastJournalMessage は、現在のスクリプト内の 1 つのレコードのテキストとフィールドを保存します。新しいメッセージはこれらのフィールドを置き換えません。レコードが制限付きジャーナルから削除された場合、保持されたフィールドは残りますが、LineIndex/GetFoundedTextIndex は -1 を返します。次の検索または読み取りでは、別のエントリが選択されます。検索の失敗、インデックスの無効、およびこのスクリプトによるクリアにより、選択がリセットされます。

テストされたフラグメント C#:
```csharp
public void WaitingForJournalText(int startTime, int maxDelay, string text)
            => WaitingForJournalText(startTime, maxDelay, text, 0, 0, InjectionValue.Zero);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `WaitingForJournalText`.

#### 2. WaitingForJournalText

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

最大 25 ミリ秒までの一時停止を伴うポーリング。スクリプトを停止すると中断されます。空の代替リストではテキストが見つかりません。 Boolean の結果については、独自のパラメーターとゼロ タイムアウトの意味を持つ WaitJournalLine を使用します。

テストされたフラグメント C#:
```csharp
public void WaitingForJournalText(int startTime, int maxDelay, string text, int equals)
            => WaitingForJournalText(startTime, maxDelay, text, equals, 0, InjectionValue.Zero);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `WaitingForJournalText`.

#### 3. WaitingForJournalText

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

最大 25 ミリ秒までの一時停止を伴うポーリング。スクリプトを停止すると中断されます。空の代替リストではテキストが見つかりません。 Boolean の結果については、独自のパラメーターとゼロ タイムアウトの意味を持つ WaitJournalLine を使用します。

テストされたフラグメント C#:
```csharp
public void WaitingForJournalText(int startTime, int maxDelay, string text, int equals, int ignoreCase)
            => WaitingForJournalText(startTime, maxDelay, text, equals, ignoreCase, InjectionValue.Zero);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `WaitingForJournalText`.

#### 4. WaitingForJournalText

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

最大 25 ミリ秒までの一時停止を伴うポーリング。スクリプトを停止すると中断されます。空の代替リストではテキストが見つかりません。 Boolean の結果については、独自のパラメーターとゼロ タイムアウトの意味を持つ WaitJournalLine を使用します。

テストされたフラグメント C#:
```csharp
public void WaitingForJournalText(int startTime, int maxDelay, string text, int equals, int ignoreCase, InjectionValue skillNameOrObjectId)
        {
            int timeout = Math.Max(0, maxDelay);
            bool exactMatch = equals != 0;
            bool caseInsensitive = ignoreCase != 0;
            string pattern = text ?? string.Empty;
            DateTime deadline = timeSource.Now.AddMilliseconds(timeout);
            SelectJournalEntry(null);

            TriggerWaitAction(skillNameOrObjectId);

            do
            {
                int journalCount = Math.Max(0, bridge.JournalEntryCount());
                for (int index = 0; index < journalCount; index++)
                {
                    JournalEntrySnapshot entry = ReadJournalSnapshot(index);
                    int lineTime = entry == null ? -1 : JournalEntryTime(entry.Timestamp);
                    if (lineTime < 0 || lineTime < startTime)
                        continue;

                    string journalText = entry.Text;
                    int matchId = FindJournalPatternId(journalText, pattern, exactMatch, caseInsensitive);
                    if (matchId >= 0)
                    {
                        SelectJournalEntry(entry);
                        foundedTextId = matchId;
                        return;
                    }
                }
                if (timeSource.Now >= deadline)
                    break;
                bridge.Wait(Math.Min(25, Math.Max(1, timeout)));
            }
            while (true);
        }
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `WaitingForJournalText`.

#### 5. JournalEntryCount

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

最大 25 ミリ秒までの一時停止を伴うポーリング。スクリプトを停止すると中断されます。空の代替リストではテキストが見つかりません。 Boolean の結果については、独自のパラメーターとゼロ タイムアウトの意味を持つ WaitJournalLine を使用します。

テストされたフラグメント C#:
```csharp
public int JournalEntryCount() => Invoke(() => JournalManager.Entries.Count);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `JournalEntryCount`.

#### 6. Wait

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

最大 25 ミリ秒までの一時停止を伴うポーリング。スクリプトを停止すると中断されます。空の代替リストではテキストが見つかりません。 Boolean の結果については、独自のパラメーターとゼロ タイムアウトの意味を持つ WaitJournalLine を使用します。

テストされたフラグメント C#:
```csharp
public void Wait(int ms)
        {
            if (ms <= 0)
            {
                _cancellationToken.ThrowIfCancellationRequested();
                return;
            }

            if (_cancellationToken.WaitHandle.WaitOne(ms))
            {
                _cancellationToken.ThrowIfCancellationRequested();
            }
        }
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `Wait`.

Unit - 戻り値はありません。呼び出しを変数に割り当てません。完了後、GetFoundedTextIndex >= 0 は、選択したエントリがまだ利用可能であることを意味します。 -1 - 見つからない/レコードが削除されました。 GetFoundedTextID は、選択が成功した場合にのみ、一致する代替案を表示します。


## 使用例

### 1 つの部分文字列が必要です

```vb
# 1 つの部分文字列が必要です
#
# 追加の比較モードとオプションのスキル/アイテムの起動を含むテキストが期待されます。
#
# Unit - 戻り値はありません。呼び出しを変数に割り当てません。完成後
# GetFoundedTextIndex >= 0 は、選択したエントリがまだ使用可能であることを意味します。 -1 - 見つからない/記録されていません
# 削除されました。 GetFoundedTextID は、選択が成功した場合にのみ、一致する代替案を表示します。

SUB Main()
    # startTime — 待機する前にマークを付けます。 maxDelay=2000 ミリ秒;大文字と小文字を区別する部分文字列の比較。
    # コマンドは TRUE/FALSE を返しません。選択されたエントリはチェックされています。

    VAR started = Now()
    UO.WaitingForJournalText(started, 2000, 'notice')
    IF UO.GetFoundedTextIndex() >= 0 THEN
        UO.Print(UO.GetFoundedText())
    END IF
END SUB
```

**パラメーターと実行の説明:**

- startTime — 待機する前にマークを付けます。 maxDelay=2000 ミリ秒;大文字と小文字を区別する部分文字列の比較。
- コマンドは TRUE/FALSE を返しません。選択されたエントリはチェックされています。

### 大文字と小文字を区別しない完全一致

```vb
# 大文字と小文字を区別しない完全一致
#
# 追加の比較モードとオプションのスキル/アイテムの起動を含むテキストが期待されます。
#
# Unit - 戻り値はありません。呼び出しを変数に割り当てません。完成後
# GetFoundedTextIndex >= 0 は、選択したエントリがまだ使用可能であることを意味します。 -1 - 見つからない/記録されていません
# 削除されました。 GetFoundedTextID は、選択が成功した場合にのみ、一致する代替案を表示します。

SUB Main()
    # startTime=0; maxDelay=0 - 1 パス。 equals=1 - すべてテキスト、ignoreCase=1 - 大文字と小文字は区別されません。
    # 代替番号 0 または 1 が表示されます。追加の単語を含む長い行は機能しません。

    UO.WaitingForJournalText(0, 0, 'success|failed', 1, 1)
    IF UO.GetFoundedTextIndex() >= 0 THEN
        UO.Print(STR(UO.GetFoundedTextID()))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- startTime=0; maxDelay=0 - 1 パス。 equals=1 - すべてテキスト、ignoreCase=1 - 大文字と小文字は区別されません。
- 代替番号 0 または 1 が表示されます。追加の単語を含む長い行は機能しません。

### スキルを実行して結果を期待する

```vb
# スキルを実行して結果を期待する
#
# 追加の比較モードとオプションのスキル/アイテムの起動を含むテキストが期待されます。
#
# Unit - 戻り値はありません。呼び出しを変数に割り当てません。完成後
# GetFoundedTextIndex >= 0 は、選択したエントリがまだ使用可能であることを意味します。 -1 - 見つからない/記録されていません
# 削除されました。 GetFoundedTextID は、選択が成功した場合にのみ、一致する代替案を表示します。

SUB Main()
    # 6 番目の引数 Hiding はスキルを 1 回実行します。 equals=0 - 部分文字列、ignoreCase=1 - なし
    # 登録します。
    # hidden/failed という単語は例であり、サーバーのテキストに置き換えてください。スキルの代わりに指定できます
    # アイテムを使用するには、serial または lastobject。

    VAR started = Now()
    UO.WaitingForJournalText(started, 3000, 'hidden|failed', 0, 1, 'Hiding')
    IF UO.GetFoundedTextIndex() >= 0 THEN
        UO.Print(UO.GetFoundedText())
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 6 番目の引数 Hiding はスキルを 1 回実行します。 equals=0 - 部分文字列、ignoreCase=1 - 大文字と小文字は区別されません。
- hidden/failed という単語は例であり、サーバーのテキストに置き換えてください。スキルの代わりに、serial または lastobject を指定してアイテムを使用することができます。

---

[ru](API-UO-WaitingForJournalText) · [en](API-UO-WaitingForJournalText-en) · [uk](API-UO-WaitingForJournalText-uk) · [de](API-UO-WaitingForJournalText-de) · [fr](API-UO-WaitingForJournalText-fr) · [it](API-UO-WaitingForJournalText-it) · [es](API-UO-WaitingForJournalText-es) · [zh-tw](API-UO-WaitingForJournalText-zh-tw) · [ja](API-UO-WaitingForJournalText-ja) · [ko](API-UO-WaitingForJournalText-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
