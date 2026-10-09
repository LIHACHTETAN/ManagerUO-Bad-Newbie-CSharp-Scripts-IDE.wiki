# UO.WaitJournalLine

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

ローカル ログ内の適切なメッセージを待ちます。

## 正確な構文

```text
UO.WaitJournalLine(StartTime:Any, Str:Any, MaxWaitTimeMS:Any) -> Any
```

## パラメーター

- `StartTime` — 必須の開始ラベル: Integer Now() ミリ秒単位、0 が実行の開始です。 LineTime (現代の日付 20000...100000 日) からの Decimal OLE date も受け入れられます。整数 20000...100000 は常にミリ秒であり、日付ではありません。エントリーの年齢は伝えないでください。
- `Str` — 検索された部分文字列または | を介した複数の代替文字列 (例: success|failed)。各選択肢の端にあるスペースは削除され、空の選択肢はスキップされます。これは正規表現ではなくプレーンテキストです。空ではないテンプレートを使用してください。大文字と小文字を区別しない検索。
- `MaxWaitTimeMS` — 必須の Integer タイムアウト (ミリ秒単位)。正の値は待機を制限します。0 は制限なしで待機することを意味します。負の値は 0 に限定されます。スクリプトを停止すると待機が中断されます。

## 戻り値

Boolean - テキストが見つかった場合は TRUE、一致せずに正のタイムアウトが発生した場合は FALSE。これは指標や数量ではありません。ブール値は、1/0 としてスクリプトに現れることもあります。

論理的な結果です。1 = TRUE、0 = FALSE。VAR result = command(...) で保存した後は IF result = TRUE THEN または IF result = 1 THEN、否定時は IF result = FALSE THEN または IF result = 0 THEN と書けます。TRUE/FALSE に引用符は付けません。一度呼び出して保存してください。再呼び出しは動作を繰り返したり、変更後の状態を読んだりする場合があります。

## 動作

- 検索および Journal/GetJournal/LastJournalMessage は、現在のスクリプト内の 1 つのレコードのテキストとフィールドを保存します。新しいメッセージはこれらのフィールドを置き換えません。レコードが制限付きジャーナルから削除された場合、保持されたフィールドは残りますが、LineIndex/GetFoundedTextIndex は -1 を返します。次の検索または読み取りでは、別のエントリが選択されます。検索の失敗、インデックスの無効、およびこのスクリプトによるクリアにより、選択がリセットされます。
- 初期境界は呼び出されたときに固定され、ポーリングはほぼ 25 ミリ秒ごとに発生します。期待自体はスキルやアイテムをトリガーしません。待機後の LineCount は最後の検索を参照します。
- システム文字列のみをフィルタリングするには、WaitJournalLineSystem を使用します。
- プライマリディレクトリ: 

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

ローカル ログ内の適切なメッセージを待ちます。

登録フォーム:
```text
UO.WaitJournalLine(StartTime:Any, Str:Any, MaxWaitTimeMS:Any) -> Any
```

検索および Journal/GetJournal/LastJournalMessage は、現在のスクリプト内の 1 つのレコードのテキストとフィールドを保存します。新しいメッセージはこれらのフィールドを置き換えません。レコードが制限付きジャーナルから削除された場合、保持されたフィールドは残りますが、LineIndex/GetFoundedTextIndex は -1 を返します。次の検索または読み取りでは、別のエントリが選択されます。検索の失敗、インデックスの無効、およびこのスクリプトによるクリアにより、選択がリセットされます。

テストされたフラグメント C#:
```csharp
case "waitjournalline": return WaitJournalLine(arguments, false);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. WaitJournalLine

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

初期境界は呼び出されたときに固定され、ポーリングはほぼ 25 ミリ秒ごとに発生します。期待自体はスキルやアイテムをトリガーしません。待機後の LineCount は最後の検索を参照します。

テストされたフラグメント C#:
```csharp
private InjectionValue WaitJournalLine(InjectionValue[] arguments, bool systemOnly)
        {
            string pattern = arguments.Length > 1 ? arguments[1].ToString() : string.Empty;
            int timeout = arguments.Length > 2 ? Math.Max(0, NumberConversions.ToInt(arguments[2])) : 0;
            int startAge = GetJournalStartAge(arguments.Length > 0 ? arguments[0] : InjectionValue.Zero);
            DateTime startedAt = timeSource.Now;
            DateTime deadline = timeSource.Now.AddMilliseconds(timeout);

            do
            {
                int currentStartAge = (int)Math.Min(int.MaxValue,
                    startAge + Math.Max(0d, (timeSource.Now - startedAt).TotalMilliseconds));
                int result = systemOnly
                    ? bridge.InJournalSystemBetweenTimes(pattern, currentStartAge, 0, -1)
                    : bridge.InJournalBetweenTimes(pattern, currentStartAge, 0, -1);
                SelectJournalSearchResult(result, pattern, ignoreCase: true);
                if (result > 0)
                {
                    return InjectionValue.True;
                }
                if (timeout > 0 && timeSource.Now >= deadline)
                {
                    return InjectionValue.False;
                }
                bridge.Wait(25);
            }
            while (true);
        }
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `WaitJournalLine`.

#### 3. InJournalSystemBetweenTimes

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

システム文字列のみをフィルターするには、WaitJournalLineSystem を使用します。

テストされたフラグメント C#:
```csharp
public int InJournalSystemBetweenTimes(string pattern, int startTime, int endTime, int limit)
        {
            DateTime now = DateTime.Now;
            DateTime start = now.AddMilliseconds(-Math.Max(startTime, endTime));
            DateTime end = now.AddMilliseconds(-Math.Min(startTime, endTime));
            return FindJournal(pattern, start, end, limit, true, true);
        }
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `InJournalSystemBetweenTimes`.

#### 4. InJournalBetweenTimes

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

プライマリディレクトリ: 

テストされたフラグメント C#:
```csharp
public int InJournalBetweenTimes(string pattern, int startTime, int endTime, int limit)
        {
            DateTime now = DateTime.Now;
            DateTime start = now.AddMilliseconds(-Math.Max(startTime, endTime));
            DateTime end = now.AddMilliseconds(-Math.Min(startTime, endTime));
            return FindJournal(pattern, start, end, limit, false, true);
        }
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `InJournalBetweenTimes`.

#### 5. Wait

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

プライマリディレクトリ: 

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

Boolean - テキストが見つかった場合は TRUE、一致せずに正のタイムアウトが発生した場合は FALSE。これは指標や数量ではありません。ブール値は、1/0 としてスクリプトに現れることもあります。


## 使用例

### タグを保存して待機中

```vb
# タグを保存して待機中
#
# ローカル ログ内の適切なメッセージを待ちます。
#
# Boolean - テキストが見つかった場合は TRUE、一致せずに正のタイムアウトが発生した場合は FALSE。これはそうではありません
# 数量ではなくインデックスです。ブール値は、1/0 としてスクリプトに現れることもあります。

SUB Main()
    # started — 待機する前の境界線。 3000 - ミリ秒単位の最大待機時間。テンプレートには 2 つが含まれています
    # 結果。
    # FALSE - この期間中にテキストが見つかりませんでした。サーバーは別の表現を使用した可能性があります。

    VAR started = Now()
    VAR found = UO.WaitJournalLine(started, 'success|failed', 3000)
    IF found THEN
        UO.Print(UO.GetFoundedText())
    ELSE
        UO.Print('Timeout')
    END IF
END SUB
```

**パラメーターと実行の説明:**

- started — 待機する前の境界線。 3000 - ミリ秒単位の最大待機時間。パターンには 2 つの結果が含まれています。
- FALSE - この期間中にテキストが見つかりませんでした。サーバーは別の表現を使用した可能性があります。

### 実行開始からの短いチェック

```vb
# 実行開始からの短いチェック
#
# ローカル ログ内の適切なメッセージを待ちます。
#
# Boolean - テキストが見つかった場合は TRUE、一致せずに正のタイムアウトが発生した場合は FALSE。これはそうではありません
# 数量ではなくインデックスです。ブール値は、1/0 としてスクリプトに現れることもあります。

SUB Main()
    # 0 は、タイムアウトではなく、runtime の開始です。 100 - タイムアウト。
    # 見つかった行は、呼び出しの前にすでにログに存在している可能性があります。

    IF UO.WaitJournalLine(0, 'notice', 100) THEN
        VAR author = UO.LineName()
        UO.Print(author)
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 0 は、タイムアウトではなく、runtime の開始です。 100 - タイムアウト。
- 見つかった行は、呼び出しの前にすでにログに存在している可能性があります。

### 選択した行のカレンダー境界

```vb
# 選択した行のカレンダー境界
#
# ローカル ログ内の適切なメッセージを待ちます。
#
# Boolean - テキストが見つかった場合は TRUE、一致せずに正のタイムアウトが発生した場合は FALSE。これはそうではありません
# 数量ではなくインデックスです。ブール値は、1/0 としてスクリプトに現れることもあります。

SUB Main()
    # stamp は、Decimal LineTime を CInt/STR なしで保存します。これは、Now() ではなく、カレンダーの日付です。 1500 —
    # ミリ秒間の待機。
    # 境界線がオンになります。 response が含まれている場合、選択した文字列自体が適切である可能性があります。

    VAR text = UO.Journal(0)
    IF UO.LineIndex() >= 0 THEN
        VAR stamp = UO.LineTime()
        VAR found = UO.WaitJournalLine(stamp, 'response', 1500)
        UO.Print(STR(found))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- stamp は、Decimal LineTime を CInt/STR なしで保存します。これは、Now() ではなく、カレンダーの日付です。 1500 - 待機するミリ秒。
- 境界線がオンになります。 response が含まれている場合、選択した文字列自体が適切である可能性があります。

---

[ru](API-UO-WaitJournalLine) · [en](API-UO-WaitJournalLine-en) · [uk](API-UO-WaitJournalLine-uk) · [de](API-UO-WaitJournalLine-de) · [fr](API-UO-WaitJournalLine-fr) · [it](API-UO-WaitJournalLine-it) · [es](API-UO-WaitJournalLine-es) · [zh-tw](API-UO-WaitJournalLine-zh-tw) · [ja](API-UO-WaitJournalLine-ja) · [ko](API-UO-WaitJournalLine-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
