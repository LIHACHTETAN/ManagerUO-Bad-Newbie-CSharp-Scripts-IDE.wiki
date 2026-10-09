# UO.LineID

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

選択した日記エントリの著者の数値 serial を返します。

## 正確な構文

```text
UO.LineID() -> Any
```

## パラメーター

引数はありません。

## 戻り値

Integer - 32 ビット serial 作者。選択肢はありません - 0。 signed Integer により、最上位ビットは負の数になる場合があります。 GetFoundedTextSerial は、完全な hex 表現を保持します。これはgraphic/typeではありません。

## 動作

- 検索および Journal/GetJournal/LastJournalMessage は、現在のスクリプト内の 1 つのレコードのテキストとフィールドを保存します。新しいメッセージはこれらのフィールドを置き換えません。レコードが制限付きジャーナルから削除された場合、保持されたフィールドは残りますが、LineIndex/GetFoundedTextIndex は -1 を返します。次の検索または読み取りでは、別のエントリが選択されます。検索の失敗、インデックスの無効、およびこのスクリプトによるクリアにより、選択がリセットされます。
- Getter は検索を実行せず、最新の行を選択しません。 Null/空の値は有効なデータである可能性があります。検索結果を考慮してください。
- プライマリディレクトリ: 

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

選択した日記エントリの著者の数値 serial を返します。

登録フォーム:
```text
UO.LineID() -> Any
```

検索および Journal/GetJournal/LastJournalMessage は、現在のスクリプト内の 1 つのレコードのテキストとフィールドを保存します。新しいメッセージはこれらのフィールドを置き換えません。レコードが制限付きジャーナルから削除された場合、保持されたフィールドは残りますが、LineIndex/GetFoundedTextIndex は -1 を返します。次の検索または読み取りでは、別のエントリが選択されます。検索の失敗、インデックスの無効、およびこのスクリプトによるクリアにより、選択がリセットされます。

テストされたフラグメント C#:
```csharp
case "lineid": return new InjectionValue(selectedJournalEntry?.Serial ?? 0);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

Integer - 32 ビット serial 作者。選択肢はありません - 0。 signed Integer により、最上位ビットは負の数になる場合があります。 GetFoundedTextSerial は、完全な hex 表現を保持します。これはgraphic/typeではありません。


## 使用例

### 検索後にフィールドを読み取る

```vb
# 検索後にフィールドを読み取る
#
# 選択した日記エントリの著者の数値 serial を返します。
#
# Integer - 作成者の 32 ビット serial。選択肢はありません - 0。最上位ビットは負の数を与えることができます
# signed Integer による。 GetFoundedTextSerial は、完全な hex 表現を保持します。これはそうではありません
# graphic/type.

SUB Main()
    # notice は検索されたテキストの例です。 Getter は、成功した後にのみパラメータなしで呼び出されます
    # 検索します。
    # Integer - 作成者の 32 ビット serial。選択肢はありません - 0。最上位ビットは負の数を与えることができます
    # signed Integer による。 GetFoundedTextSerial は、完全な hex 表現を保持します。これはそうではありません
    # graphic/type.

    IF UO.InJournal('notice') > 0 THEN
        VAR value = UO.LineID()
        UO.Print('Speaker serial: ' + STR(value))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- notice は検索されたテキストの例です。 Getter は、検索が成功した後にのみパラメーターなしで呼び出されます。
- Integer - 32 ビット serial 作者。選択肢はありません - 0。 signed Integer により、最上位ビットは負の数になる場合があります。 GetFoundedTextSerial は、完全な hex 表現を保持します。これはgraphic/typeではありません。

### 特定の行のフィールドを読み取る

```vb
# 特定の行のフィールドを読み取る
#
# 選択した日記エントリの著者の数値 serial を返します。
#
# Integer - 作成者の 32 ビット serial。選択肢はありません - 0。最上位ビットは負の数を与えることができます
# signed Integer による。 GetFoundedTextSerial は、完全な hex 表現を保持します。これはそうではありません
# graphic/type.

SUB Main()
    # Journal(0) は新しいエントリを選択します。 index および value は、Print より前に読み取られます。
    # index チェックを使用すると、レコードの欠如と有効な null または空のフィールドを区別できます。

    VAR text = UO.Journal(0)
    VAR index = UO.LineIndex()
    VAR value = UO.LineID()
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
# 選択した日記エントリの著者の数値 serial を返します。
#
# Integer - 作成者の 32 ビット serial。選択肢はありません - 0。最上位ビットは負の数を与えることができます
# signed Integer による。 GetFoundedTextSerial は、完全な hex 表現を保持します。これはそうではありません
# graphic/type.

SUB Main()
    # 最初の検索では success が選択され、2 番目の検索では選択が置換またはリセットされます。 saved にはすでにコピーが含まれています
    # 必須フィールドです。
    # 保存された VAR は、新しい検索、メッセージのクリアまたは受信によって変更されません。

    IF UO.InJournal('success') > 0 THEN
        VAR saved = UO.LineID()
        VAR nextMatch = UO.InJournal('failed')
        UO.Print('Saved: ' + STR(saved))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 最初の検索では success が選択され、2 番目の検索では選択が置換またはリセットされます。 saved には、必須フィールドのコピーがすでに含まれています。
- 保存された VAR は、新しい検索、メッセージのクリアまたは受信によって変更されません。

---

[ru](API-UO-LineID) · [en](API-UO-LineID-en) · [uk](API-UO-LineID-uk) · [de](API-UO-LineID-de) · [fr](API-UO-LineID-fr) · [it](API-UO-LineID-it) · [es](API-UO-LineID-es) · [zh-tw](API-UO-LineID-zh-tw) · [ja](API-UO-LineID-ja) · [ko](API-UO-LineID-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
