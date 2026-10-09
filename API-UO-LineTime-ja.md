# UO.LineTime

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

選択したログ エントリのカレンダー タイムスタンプを返します。

## 正確な構文

```text
UO.LineTime() -> Any
```

## パラメーター

引数はありません。

## 戻り値

Decimal — OLE Automation Date、30.12.1899 からの日数、小数部は時刻を指定します。 0 は選択の余地がありません。これはミリ秒 Now() ではなく、Unix timestamp 全体でもありません。このような 2 つのマークの差に、ミリ秒単位で 86400000 が乗算されます。

## 動作

- 検索および Journal/GetJournal/LastJournalMessage は、現在のスクリプト内の 1 つのレコードのテキストとフィールドを保存します。新しいメッセージはこれらのフィールドを置き換えません。レコードが制限付きジャーナルから削除された場合、保持されたフィールドは残りますが、LineIndex/GetFoundedTextIndex は -1 を返します。次の検索または読み取りでは、別のエントリが選択されます。検索の失敗、インデックスの無効、およびこのスクリプトによるクリアにより、選択がリセットされます。
- Getter は検索を実行せず、最新の行を選択しません。 Null/空の値は有効なデータである可能性があります。検索結果を考慮してください。
- プライマリディレクトリ: 

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

選択したログ エントリのカレンダー タイムスタンプを返します。

登録フォーム:
```text
UO.LineTime() -> Any
```

検索および Journal/GetJournal/LastJournalMessage は、現在のスクリプト内の 1 つのレコードのテキストとフィールドを保存します。新しいメッセージはこれらのフィールドを置き換えません。レコードが制限付きジャーナルから削除された場合、保持されたフィールドは残りますが、LineIndex/GetFoundedTextIndex は -1 を返します。次の検索または読み取りでは、別のエントリが選択されます。検索の失敗、インデックスの無効、およびこのスクリプトによるクリアにより、選択がリセットされます。

テストされたフラグメント C#:
```csharp
case "linetime": return new InjectionValue(selectedJournalEntry?.Timestamp ?? 0d);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

Decimal — OLE Automation Date、30.12.1899 からの日数、小数部は時刻を指定します。 0 は選択の余地がありません。これはミリ秒 Now() ではなく、Unix timestamp 全体でもありません。このような 2 つのマークの差に、ミリ秒単位で 86400000 が乗算されます。


## 使用例

### 検索後にフィールドを読み取る

```vb
# 検索後にフィールドを読み取る
#
# 選択したログ エントリのカレンダー タイムスタンプを返します。
#
# Decimal — OLE Automation Date、30.12.1899 からの日数、小数部は時刻を指定します。なし
# 0を選択します。これはミリ秒 Now() ではなく、Unix timestamp 全体でもありません。このような 2 つのマークの違い
# ミリ秒単位で 86400000 を乗算します。

SUB Main()
    # notice は検索されたテキストの例です。 Getter は、成功した後にのみパラメータなしで呼び出されます
    # 検索します。
    # Decimal — OLE Automation Date、30.12.1899 からの日数、小数部は時刻を指定します。なし
    # 0を選択します。これはミリ秒 Now() ではなく、Unix timestamp 全体でもありません。このような 2 つのマークの違い
    # ミリ秒単位で 86400000 を乗算します。

    IF UO.InJournal('notice') > 0 THEN
        VAR value = UO.LineTime()
        UO.Print('OLE date: ' + STR(value))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- notice は検索されたテキストの例です。 Getter は、検索が成功した後にのみパラメーターなしで呼び出されます。
- Decimal — OLE Automation Date、30.12.1899 からの日数、小数部は時刻を指定します。 0 は選択の余地がありません。これはミリ秒 Now() ではなく、Unix timestamp 全体でもありません。このような 2 つのマークの差に、ミリ秒単位で 86400000 が乗算されます。

### 特定の行のフィールドを読み取る

```vb
# 特定の行のフィールドを読み取る
#
# 選択したログ エントリのカレンダー タイムスタンプを返します。
#
# Decimal — OLE Automation Date、30.12.1899 からの日数、小数部は時刻を指定します。なし
# 0を選択します。これはミリ秒 Now() ではなく、Unix timestamp 全体でもありません。このような 2 つのマークの違い
# ミリ秒単位で 86400000 を乗算します。

SUB Main()
    # Journal(0) は新しいエントリを選択します。 index および value は、Print より前に読み取られます。
    # index チェックを使用すると、レコードの欠如と有効な null または空のフィールドを区別できます。

    VAR text = UO.Journal(0)
    VAR index = UO.LineIndex()
    VAR value = UO.LineTime()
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
# 選択したログ エントリのカレンダー タイムスタンプを返します。
#
# Decimal — OLE Automation Date、30.12.1899 からの日数、小数部は時刻を指定します。なし
# 0を選択します。これはミリ秒 Now() ではなく、Unix timestamp 全体でもありません。このような 2 つのマークの違い
# ミリ秒単位で 86400000 を乗算します。

SUB Main()
    # 最初の検索では success が選択され、2 番目の検索では選択が置換またはリセットされます。 saved にはすでにコピーが含まれています
    # 必須フィールドです。
    # 保存された VAR は、新しい検索、メッセージのクリアまたは受信によって変更されません。

    IF UO.InJournal('success') > 0 THEN
        VAR saved = UO.LineTime()
        VAR nextMatch = UO.InJournal('failed')
        UO.Print('Saved: ' + STR(saved))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 最初の検索では success が選択され、2 番目の検索では選択が置換またはリセットされます。 saved には、必須フィールドのコピーがすでに含まれています。
- 保存された VAR は、新しい検索、メッセージのクリアまたは受信によって変更されません。

---

[ru](API-UO-LineTime) · [en](API-UO-LineTime-en) · [uk](API-UO-LineTime-uk) · [de](API-UO-LineTime-de) · [fr](API-UO-LineTime-fr) · [it](API-UO-LineTime-it) · [es](API-UO-LineTime-es) · [zh-tw](API-UO-LineTime-zh-tw) · [ja](API-UO-LineTime-ja) · [ko](API-UO-LineTime-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
