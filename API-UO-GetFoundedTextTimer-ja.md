# UO.GetFoundedTextTimer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

選択したログ エントリのミリ秒のタイムスタンプを返します。

## 正確な構文

```text
UO.GetFoundedTextTimer() -> Integer
```

## パラメーター

引数はありません。

## 戻り値

Integer — runtime の開始からの瞬間をミリ秒単位で記録します。Now() と互換性があります。開始前のエントリでは 0 が与えられます。 0 も選択の余地はありません。カレンダーのマークが正しくないと、-1 になります。これは過去の時間ではなく、10 分の 1 秒 UO.Timer() ではありません。

## 動作

- 検索および Journal/GetJournal/LastJournalMessage は、現在のスクリプト内の 1 つのレコードのテキストとフィールドを保存します。新しいメッセージはこれらのフィールドを置き換えません。レコードが制限付きジャーナルから削除された場合、保持されたフィールドは残りますが、LineIndex/GetFoundedTextIndex は -1 を返します。次の検索または読み取りでは、別のエントリが選択されます。検索の失敗、インデックスの無効、およびこのスクリプトによるクリアにより、選択がリセットされます。
- Getter は検索を実行せず、最新の行を選択しません。 Null/空の値は有効なデータである可能性があります。検索結果を考慮してください。
- プライマリディレクトリ: https://forum.yoko.com.ua/viewtopic.php?p=27633。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. GetFoundedTextTimer

選択したログ エントリのミリ秒のタイムスタンプを返します。検索および Journal/GetJournal/LastJournalMessage は、現在のスクリプト内の 1 つのレコードのテキストとフィールドを保存します。新しいメッセージはこれらのフィールドを置き換えません。レコードが制限付きジャーナルから削除された場合、保持されたフィールドは残りますが、LineIndex/GetFoundedTextIndex は -1 を返します。次の検索または読み取りでは、別のエントリが選択されます。検索の失敗、インデックスの無効、およびこのスクリプトによるクリアにより、選択がリセットされます。 Getter は検索を実行せず、最新の行を選択しません。 Null/空の値は有効なデータである可能性があります。検索結果を考慮してください。プライマリディレクトリ: https://forum.yoko.com.ua/viewtopic.php?p=27633。

```csharp
public int GetFoundedTextTimer() => selectedJournalEntry != null ? JournalEntryTime(selectedJournalEntry.Timestamp) : 0;
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `GetFoundedTextTimer`.

外部コマンドの結果: Integer - runtime の開始からの瞬間をミリ秒単位で記録します。Now() と互換性があります。開始前のエントリでは 0 が与えられます。 0 も選択の余地はありません。カレンダーのマークが正しくないと、-1 になります。これは過去の時間ではなく、10 分の 1 秒 UO.Timer() ではありません。


## 使用例

### 検索後にフィールドを読み取る

```vb
# 検索後にフィールドを読み取る
#
# 選択したログ エントリのミリ秒のタイムスタンプを返します。
#
# Integer — runtime の開始からの瞬間をミリ秒単位で記録します。Now() と互換性があります。開始前のエントリでは 0 が与えられます。 0
# も選択の余地はありません。カレンダーのマークが正しくないと、-1 になります。これは過去の時間ではなく、10 分の 1 秒 UO.Timer() ではありません。

SUB Main()
    # notice は検索されたテキストの例です。 Getter は、検索が成功した後にのみパラメーターなしで呼び出されます。
    # Integer — runtime の開始からの瞬間をミリ秒単位で記録します。Now() と互換性があります。開始前のエントリでは 0 が与えられます。 0
    # も選択の余地はありません。カレンダーのマークが正しくないと、-1 になります。これは過去の時間ではなく、10 分の 1 秒 UO.Timer() ではありません。

    # notice は検索されたテキストの例です。 Getter は、検索が成功した後にのみパラメーターなしで呼び出されます。
    IF UO.InJournal('notice') > 0 THEN
        VAR value = UO.GetFoundedTextTimer()
        UO.Print('Timestamp ms: ' + STR(value))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- notice は検索されたテキストの例です。 Getter は、検索が成功した後にのみパラメーターなしで呼び出されます。
- Integer — runtime の開始からの瞬間をミリ秒単位で記録します。Now() と互換性があります。開始前のエントリでは 0 が与えられます。 0 も選択の余地はありません。カレンダーのマークが正しくないと、-1 になります。これは過去の時間ではなく、10 分の 1 秒 UO.Timer() ではありません。

### 特定の行のフィールドを読み取る

```vb
# 特定の行のフィールドを読み取る
#
# 選択したログ エントリのミリ秒のタイムスタンプを返します。
#
# Integer — runtime の開始からの瞬間をミリ秒単位で記録します。Now() と互換性があります。開始前のエントリでは 0 が与えられます。 0
# も選択の余地はありません。カレンダーのマークが正しくないと、-1 になります。これは過去の時間ではなく、10 分の 1 秒 UO.Timer() ではありません。

SUB Main()
    # Journal(0) は新しいエントリを選択します。 index および value は、Print より前に読み取られます。
    # index チェックを使用すると、レコードの欠如と有効な null または空のフィールドを区別できます。

    # Journal(0) は新しいエントリを選択します。 index および value は、Print より前に読み取られます。
    VAR text = UO.Journal(0)
    VAR index = UO.LineIndex()
    VAR value = UO.GetFoundedTextTimer()
    IF index >= 0 THEN
        UO.Print(STR(value))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- Journal(0) は新しいエントリを選択します。 index および value は、Print より前に読み取られます。
- index チェックを使用すると、レコードの欠如と有効な null または空のフィールドを区別できます。

### 次の検索の前にフィールドを保存する

```vb
# 次の検索の前にフィールドを保存する
#
# 選択したログ エントリのミリ秒のタイムスタンプを返します。
#
# Integer — runtime の開始からの瞬間をミリ秒単位で記録します。Now() と互換性があります。開始前のエントリでは 0 が与えられます。 0
# も選択の余地はありません。カレンダーのマークが正しくないと、-1 になります。これは過去の時間ではなく、10 分の 1 秒 UO.Timer() ではありません。

SUB Main()
    # 最初の検索では success が選択され、2 番目の検索では選択が置換またはリセットされます。 saved には、必須フィールドのコピーがすでに含まれています。
    # 保存された VAR は、新しい検索、メッセージのクリアまたは受信によって変更されません。

    # 最初の検索では success が選択され、2 番目の検索では選択が置換またはリセットされます。 saved には、必須フィールドのコピーがすでに含まれています。
    IF UO.InJournal('success') > 0 THEN
        VAR saved = UO.GetFoundedTextTimer()
        VAR nextMatch = UO.InJournal('failed')
        UO.Print('Saved: ' + STR(saved))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 最初の検索では success が選択され、2 番目の検索では選択が置換またはリセットされます。 saved には、必須フィールドのコピーがすでに含まれています。
- 保存された VAR は、新しい検索、メッセージのクリアまたは受信によって変更されません。

---

[ru](API-UO-GetFoundedTextTimer) · [en](API-UO-GetFoundedTextTimer-en) · [uk](API-UO-GetFoundedTextTimer-uk) · [de](API-UO-GetFoundedTextTimer-de) · [fr](API-UO-GetFoundedTextTimer-fr) · [it](API-UO-GetFoundedTextTimer-it) · [es](API-UO-GetFoundedTextTimer-es) · [zh-tw](API-UO-GetFoundedTextTimer-zh-tw) · [ja](API-UO-GetFoundedTextTimer-ja) · [ko](API-UO-GetFoundedTextTimer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
