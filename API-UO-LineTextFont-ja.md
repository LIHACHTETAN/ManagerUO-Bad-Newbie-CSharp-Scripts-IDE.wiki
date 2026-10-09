# UO.LineTextFont

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

選択したログ エントリのフォントを返します。

## 正確な構文

```text
UO.LineTextFont() -> Any
```

## パラメーター

引数はありません。

## 戻り値

Integer — UO font 選択したレコードの ID (クライアントでは 0...255)。 0を選択せず​​に。これは IDE のフォント サイズではなく、ID ゲーム フォントです。

## 動作

- 検索および Journal/GetJournal/LastJournalMessage は、現在のスクリプト内の 1 つのレコードのテキストとフィールドを保存します。新しいメッセージはこれらのフィールドを置き換えません。レコードが制限付きジャーナルから削除された場合、保持されたフィールドは残りますが、LineIndex/GetFoundedTextIndex は -1 を返します。次の検索または読み取りでは、別のエントリが選択されます。検索の失敗、インデックスの無効、およびこのスクリプトによるクリアにより、選択がリセットされます。
- Getter は検索を実行せず、最新の行を選択しません。 Null/空の値は有効なデータである可能性があります。検索結果を考慮してください。
- プライマリディレクトリ: 

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

選択したログ エントリのフォントを返します。

登録フォーム:
```text
UO.LineTextFont() -> Any
```

検索および Journal/GetJournal/LastJournalMessage は、現在のスクリプト内の 1 つのレコードのテキストとフィールドを保存します。新しいメッセージはこれらのフィールドを置き換えません。レコードが制限付きジャーナルから削除された場合、保持されたフィールドは残りますが、LineIndex/GetFoundedTextIndex は -1 を返します。次の検索または読み取りでは、別のエントリが選択されます。検索の失敗、インデックスの無効、およびこのスクリプトによるクリアにより、選択がリセットされます。

テストされたフラグメント C#:
```csharp
case "linetextfont": return new InjectionValue(selectedJournalEntry?.Font ?? 0);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

Integer — UO font 選択したレコードの ID (クライアントでは 0...255)。 0を選択せず​​に。これは IDE のフォント サイズではなく、ID ゲーム フォントです。


## 使用例

### 検索後にフィールドを読み取る

```vb
# 検索後にフィールドを読み取る
#
# 選択したログ エントリのフォントを返します。
#
# Integer — UO font 選択したレコードの ID (クライアントでは 0...255)。 0を選択せず​​に。これはIDゲーミングフォントです。
# フォントサイズIDEではありません。

SUB Main()
    # notice は検索されたテキストの例です。 Getter は、成功した後にのみパラメータなしで呼び出されます
    # 検索します。
    # Integer — UO font 選択したレコードの ID (クライアントでは 0...255)。 0を選択せず​​に。これはIDゲーミングフォントです。
    # フォントサイズIDEではありません。

    IF UO.InJournal('notice') > 0 THEN
        VAR value = UO.LineTextFont()
        UO.Print('Font ID: ' + STR(value))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- notice は検索されたテキストの例です。 Getter は、検索が成功した後にのみパラメーターなしで呼び出されます。
- Integer — UO font 選択したレコードの ID (クライアントでは 0...255)。 0を選択せず​​に。これは IDE のフォント サイズではなく、ID ゲーム フォントです。

### 特定の行のフィールドを読み取る

```vb
# 特定の行のフィールドを読み取る
#
# 選択したログ エントリのフォントを返します。
#
# Integer — UO font 選択したレコードの ID (クライアントでは 0...255)。 0を選択せず​​に。これはIDゲーミングフォントです。
# フォントサイズIDEではありません。

SUB Main()
    # Journal(0) は新しいエントリを選択します。 index および value は、Print より前に読み取られます。
    # index チェックを使用すると、レコードの欠如と有効な null または空のフィールドを区別できます。

    VAR text = UO.Journal(0)
    VAR index = UO.LineIndex()
    VAR value = UO.LineTextFont()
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
# 選択したログ エントリのフォントを返します。
#
# Integer — UO font 選択したレコードの ID (クライアントでは 0...255)。 0を選択せず​​に。これはIDゲーミングフォントです。
# フォントサイズIDEではありません。

SUB Main()
    # 最初の検索では success が選択され、2 番目の検索では選択が置換またはリセットされます。 saved にはすでにコピーが含まれています
    # 必須フィールドです。
    # 保存された VAR は、新しい検索、メッセージのクリアまたは受信によって変更されません。

    IF UO.InJournal('success') > 0 THEN
        VAR saved = UO.LineTextFont()
        VAR nextMatch = UO.InJournal('failed')
        UO.Print('Saved: ' + STR(saved))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 最初の検索では success が選択され、2 番目の検索では選択が置換またはリセットされます。 saved には、必須フィールドのコピーがすでに含まれています。
- 保存された VAR は、新しい検索、メッセージのクリアまたは受信によって変更されません。

---

[ru](API-UO-LineTextFont) · [en](API-UO-LineTextFont-en) · [uk](API-UO-LineTextFont-uk) · [de](API-UO-LineTextFont-de) · [fr](API-UO-LineTextFont-fr) · [it](API-UO-LineTextFont-it) · [es](API-UO-LineTextFont-es) · [zh-tw](API-UO-LineTextFont-zh-tw) · [ja](API-UO-LineTextFont-ja) · [ko](API-UO-LineTextFont-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
