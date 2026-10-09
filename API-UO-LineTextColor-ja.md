# UO.LineTextColor

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

選択したログ エントリの数値の色を返します。

## 正確な構文

```text
UO.LineTextColor() -> Any
```

## パラメーター

引数はありません。

## 戻り値

Integer — 選択したレコードの UO hue (0…65535)。 0を選択せず​​に。色としてゼロを使用できます。これは作者のRGBでもIDでもありません。

## 動作

- 検索および Journal/GetJournal/LastJournalMessage は、現在のスクリプト内の 1 つのレコードのテキストとフィールドを保存します。新しいメッセージはこれらのフィールドを置き換えません。レコードが制限付きジャーナルから削除された場合、保持されたフィールドは残りますが、LineIndex/GetFoundedTextIndex は -1 を返します。次の検索または読み取りでは、別のエントリが選択されます。検索の失敗、インデックスの無効、およびこのスクリプトによるクリアにより、選択がリセットされます。
- Getter は検索を実行せず、最新の行を選択しません。 Null/空の値は有効なデータである可能性があります。検索結果を考慮してください。
- プライマリディレクトリ: 

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

選択したログ エントリの数値の色を返します。

登録フォーム:
```text
UO.LineTextColor() -> Any
```

検索および Journal/GetJournal/LastJournalMessage は、現在のスクリプト内の 1 つのレコードのテキストとフィールドを保存します。新しいメッセージはこれらのフィールドを置き換えません。レコードが制限付きジャーナルから削除された場合、保持されたフィールドは残りますが、LineIndex/GetFoundedTextIndex は -1 を返します。次の検索または読み取りでは、別のエントリが選択されます。検索の失敗、インデックスの無効、およびこのスクリプトによるクリアにより、選択がリセットされます。

テストされたフラグメント C#:
```csharp
case "linetextcolor":
                    return new InjectionValue(selectedJournalEntry?.Color ?? 0);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

Integer — 選択したレコードの UO hue (0…65535)。 0を選択せず​​に。色としてゼロを使用できます。これは作者のRGBでもIDでもありません。


## 使用例

### 検索後にフィールドを読み取る

```vb
# 検索後にフィールドを読み取る
#
# 選択したログ エントリの数値の色を返します。
#
# Integer — 選択したレコードの UO hue (0…65535)。 0を選択せず​​に。色としてゼロを使用できます。これはRGBではありません
# 著者のIDではありません。

SUB Main()
    # notice は検索されたテキストの例です。 Getter は、成功した後にのみパラメータなしで呼び出されます
    # 検索します。
    # Integer — 選択したレコードの UO hue (0…65535)。 0を選択せず​​に。色としてゼロを使用できます。これはRGBではありません
    # 著者のIDではありません。

    IF UO.InJournal('notice') > 0 THEN
        VAR value = UO.LineTextColor()
        UO.Print('Hue: ' + STR(value))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- notice は検索されたテキストの例です。 Getter は、検索が成功した後にのみパラメーターなしで呼び出されます。
- Integer — 選択したレコードの UO hue (0…65535)。 0を選択せず​​に。色としてゼロを使用できます。これは作者のRGBでもIDでもありません。

### 特定の行のフィールドを読み取る

```vb
# 特定の行のフィールドを読み取る
#
# 選択したログ エントリの数値の色を返します。
#
# Integer — 選択したレコードの UO hue (0…65535)。 0を選択せず​​に。色としてゼロを使用できます。これはRGBではありません
# 著者のIDではありません。

SUB Main()
    # Journal(0) は新しいエントリを選択します。 index および value は、Print より前に読み取られます。
    # index チェックを使用すると、レコードの欠如と有効な null または空のフィールドを区別できます。

    VAR text = UO.Journal(0)
    VAR index = UO.LineIndex()
    VAR value = UO.LineTextColor()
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
# 選択したログ エントリの数値の色を返します。
#
# Integer — 選択したレコードの UO hue (0…65535)。 0を選択せず​​に。色としてゼロを使用できます。これはRGBではありません
# 著者のIDではありません。

SUB Main()
    # 最初の検索では success が選択され、2 番目の検索では選択が置換またはリセットされます。 saved にはすでにコピーが含まれています
    # 必須フィールドです。
    # 保存された VAR は、新しい検索、メッセージのクリアまたは受信によって変更されません。

    IF UO.InJournal('success') > 0 THEN
        VAR saved = UO.LineTextColor()
        VAR nextMatch = UO.InJournal('failed')
        UO.Print('Saved: ' + STR(saved))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 最初の検索では success が選択され、2 番目の検索では選択が置換またはリセットされます。 saved には、必須フィールドのコピーがすでに含まれています。
- 保存された VAR は、新しい検索、メッセージのクリアまたは受信によって変更されません。

---

[ru](API-UO-LineTextColor) · [en](API-UO-LineTextColor-en) · [uk](API-UO-LineTextColor-uk) · [de](API-UO-LineTextColor-de) · [fr](API-UO-LineTextColor-fr) · [it](API-UO-LineTextColor-it) · [es](API-UO-LineTextColor-es) · [zh-tw](API-UO-LineTextColor-zh-tw) · [ja](API-UO-LineTextColor-ja) · [ko](API-UO-LineTextColor-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
