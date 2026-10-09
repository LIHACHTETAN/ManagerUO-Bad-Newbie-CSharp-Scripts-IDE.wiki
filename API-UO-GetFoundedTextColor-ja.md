# UO.GetFoundedTextColor

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

選択したログエントリの色を返します。

## 正確な構文

```text
UO.GetFoundedTextColor() -> String
```

## パラメーター

引数はありません。

## 戻り値

String - UO hue (0x0044 (4 hex-数字) 形式)。選択肢はありません - 0x0000; hue=0 もメッセージとして受け入れられます。これはRGBではありません。

## 動作

- 検索および Journal/GetJournal/LastJournalMessage は、現在のスクリプト内の 1 つのレコードのテキストとフィールドを保存します。新しいメッセージはこれらのフィールドを置き換えません。レコードが制限付きジャーナルから削除された場合、保持されたフィールドは残りますが、LineIndex/GetFoundedTextIndex は -1 を返します。次の検索または読み取りでは、別のエントリが選択されます。検索の失敗、インデックスの無効、およびこのスクリプトによるクリアにより、選択がリセットされます。
- Getter は検索を実行せず、最新の行を選択しません。 Null/空の値は有効なデータである可能性があります。検索結果を考慮してください。
- プライマリディレクトリ: https://forum.yoko.com.ua/viewtopic.php?p=27633。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. GetFoundedTextColor

選択したログエントリの色を返します。検索および Journal/GetJournal/LastJournalMessage は、現在のスクリプト内の 1 つのレコードのテキストとフィールドを保存します。新しいメッセージはこれらのフィールドを置き換えません。レコードが制限付きジャーナルから削除された場合、保持されたフィールドは残りますが、LineIndex/GetFoundedTextIndex は -1 を返します。次の検索または読み取りでは、別のエントリが選択されます。検索の失敗、インデックスの無効、およびこのスクリプトによるクリアにより、選択がリセットされます。 Getter は検索を実行せず、最新の行を選択しません。 Null/空の値は有効なデータである可能性があります。検索結果を考慮してください。プライマリディレクトリ: https://forum.yoko.com.ua/viewtopic.php?p=27633。

```csharp
public string GetFoundedTextColor() => selectedJournalEntry != null ? $"0x{selectedJournalEntry.Color:X4}" : "0x0000";
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `GetFoundedTextColor`.

外部コマンドの結果: String - UO hue (0x0044 (4 hex-数字) 形式)。選択肢はありません - 0x0000; hue=0 もメッセージとして受け入れられます。これはRGBではありません。


## 使用例

### 検索後にフィールドを読み取る

```vb
# 検索後にフィールドを読み取る
#
# 選択したログエントリの色を返します。
#
# String - UO hue (0x0044 (4 hex-数字) 形式)。選択肢はありません - 0x0000; hue=0
# もメッセージとして受け入れられます。これはRGBではありません。

SUB Main()
    # notice は検索されたテキストの例です。 Getter は、検索が成功した後にのみパラメーターなしで呼び出されます。
    # String - UO hue (0x0044 (4 hex-数字) 形式)。選択肢はありません - 0x0000; hue=0
    # もメッセージとして受け入れられます。これはRGBではありません。

    # notice は検索されたテキストの例です。 Getter は、検索が成功した後にのみパラメーターなしで呼び出されます。
    IF UO.InJournal('notice') > 0 THEN
        VAR value = UO.GetFoundedTextColor()
        UO.Print('Hue: ' + STR(value))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- notice は検索されたテキストの例です。 Getter は、検索が成功した後にのみパラメーターなしで呼び出されます。
- String - UO hue (0x0044 (4 hex-数字) 形式)。選択肢はありません - 0x0000; hue=0 もメッセージとして受け入れられます。これはRGBではありません。

### 特定の行のフィールドを読み取る

```vb
# 特定の行のフィールドを読み取る
#
# 選択したログエントリの色を返します。
#
# String - UO hue (0x0044 (4 hex-数字) 形式)。選択肢はありません - 0x0000; hue=0
# もメッセージとして受け入れられます。これはRGBではありません。

SUB Main()
    # Journal(0) は新しいエントリを選択します。 index および value は、Print より前に読み取られます。
    # index チェックを使用すると、レコードの欠如と有効な null または空のフィールドを区別できます。

    # Journal(0) は新しいエントリを選択します。 index および value は、Print より前に読み取られます。
    VAR text = UO.Journal(0)
    VAR index = UO.LineIndex()
    VAR value = UO.GetFoundedTextColor()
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
# 選択したログエントリの色を返します。
#
# String - UO hue (0x0044 (4 hex-数字) 形式)。選択肢はありません - 0x0000; hue=0
# もメッセージとして受け入れられます。これはRGBではありません。

SUB Main()
    # 最初の検索では success が選択され、2 番目の検索では選択が置換またはリセットされます。 saved には、必須フィールドのコピーがすでに含まれています。
    # 保存された VAR は、新しい検索、メッセージのクリアまたは受信によって変更されません。

    # 最初の検索では success が選択され、2 番目の検索では選択が置換またはリセットされます。 saved には、必須フィールドのコピーがすでに含まれています。
    IF UO.InJournal('success') > 0 THEN
        VAR saved = UO.GetFoundedTextColor()
        VAR nextMatch = UO.InJournal('failed')
        UO.Print('Saved: ' + STR(saved))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 最初の検索では success が選択され、2 番目の検索では選択が置換またはリセットされます。 saved には、必須フィールドのコピーがすでに含まれています。
- 保存された VAR は、新しい検索、メッセージのクリアまたは受信によって変更されません。

---

[ru](API-UO-GetFoundedTextColor) · [en](API-UO-GetFoundedTextColor-en) · [uk](API-UO-GetFoundedTextColor-uk) · [de](API-UO-GetFoundedTextColor-de) · [fr](API-UO-GetFoundedTextColor-fr) · [it](API-UO-GetFoundedTextColor-it) · [es](API-UO-GetFoundedTextColor-es) · [zh-tw](API-UO-GetFoundedTextColor-zh-tw) · [ja](API-UO-GetFoundedTextColor-ja) · [ko](API-UO-GetFoundedTextColor-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
