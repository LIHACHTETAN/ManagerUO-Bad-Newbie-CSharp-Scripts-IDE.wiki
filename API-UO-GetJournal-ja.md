# UO.GetJournal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

現在のインデックスにある行のテキストを読み取り、GetFoundedText/Line* のこのエントリを選択します。

## 正確な構文

```text
UO.GetJournal(index:Integer) -> String
```

## パラメーター

- `index` — 必須 Integer は現在のインデックスです。0 は最新の行を意味し、1 は前の行を意味します。インデックスはメッセージが到着するとシフトされます。これは、テンプレートの serial ではなく、ID バリアントでも、InJournal の肯定的な結果でもありません。
- `StringIndex` — 必須 Integer は現在のインデックスです。0 は最新の行を意味し、1 は前の行を意味します。インデックスはメッセージが到着するとシフトされます。これは、テンプレートの serial ではなく、ID バリアントでも、InJournal の肯定的な結果でもありません。

## 戻り値

String - 行のテキスト、またはインデックスが正しくない/ジャーナルが空の場合は空の行。既存の行には空のテキストを含めることもできます。LineIndex >= 0 を読み取った後、エントリが選択されたことが確認されます。行数ではありません。

## 動作

- 検索および Journal/GetJournal/LastJournalMessage は、現在のスクリプト内の 1 つのレコードのテキストとフィールドを保存します。新しいメッセージはこれらのフィールドを置き換えません。レコードが制限付きジャーナルから削除された場合、保持されたフィールドは残りますが、LineIndex/GetFoundedTextIndex は -1 を返します。次の検索または読み取りでは、別のエントリが選択されます。検索の失敗、インデックスの無効、およびこのスクリプトによるクリアにより、選択がリセットされます。
- 直接読み取ると、ID の選択肢がリセットされます。 0を与えた後のGetFoundedTextID/FoundedParamId。 Journal 自体は LineCount を再計算しません。
- プライマリディレクトリ: https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. GetJournalText

現在のインデックスにある行のテキストを読み取り、GetFoundedText/Line* のこのエントリを選択します。検索および Journal/GetJournal/LastJournalMessage は、現在のスクリプト内の 1 つのレコードのテキストとフィールドを保存します。新しいメッセージはこれらのフィールドを置き換えません。レコードが制限付きジャーナルから削除された場合、保持されたフィールドは残りますが、LineIndex/GetFoundedTextIndex は -1 を返します。次の検索または読み取りでは、別のエントリが選択されます。検索の失敗、インデックスの無効、およびこのスクリプトによるクリアにより、選択がリセットされます。直接読み取ると、ID の選択肢がリセットされます。 0を与えた後はGetFoundedTextID/FoundedParamId。 Journal 自体は LineCount を再計算しません。プライマリディレクトリ: https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  。

```csharp
public string GetJournalText(int index)
        {
            SelectJournalEntry(ReadJournalSnapshot(index));
            return selectedJournalEntry?.Text ?? string.Empty;
        }
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `GetJournalText`.

外部コマンドの結果: String - 行のテキスト、またはインデックスが正しくない/空のログの場合は空の行。既存の行には空のテキストを含めることもできます。LineIndex >= 0 を読み取った後、エントリが選択されたことが確認されます。行数ではありません。


## 使用例

### 最後の行とその作者

```vb
# 最後の行とその作者
#
# 現在のインデックスにある行のテキストを読み取り、GetFoundedText/Line* のこのエントリを選択します。
#
# String - 行のテキスト、またはインデックスが正しくない/ジャーナルが空の場合は空の行。既存の行には空のテキストを含めることもできます。LineIndex >= 0
# を読み取った後、エントリが選択されたことが確認されます。行数ではありません。

SUB Main()
    # 0 は最新のラインです。まずテキストと著者が読み取られ、結果が表示されます。
    # Print はメッセージを追加できます。保存された text/author は、以前に選択したエントリを参照します。

    # 0 は最新のラインです。まずテキストと著者が読み取られ、結果が表示されます。
    VAR text = UO.GetJournal(0)
    VAR author = UO.LineName()
    UO.Print(author + ': ' + text)
END SUB
```

**パラメーターと実行の説明:**

- 0 は最新のラインです。まずテキストと著者が読み取られ、結果が表示されます。
- Print はメッセージを追加できます。保存された text/author は、以前に選択したエントリを参照します。

### 前の行 (存在する場合)

```vb
# 前の行 (存在する場合)
#
# 現在のインデックスにある行のテキストを読み取り、GetFoundedText/Line* のこのエントリを選択します。
#
# String - 行のテキスト、またはインデックスが正しくない/ジャーナルが空の場合は空の行。既存の行には空のテキストを含めることもできます。LineIndex >= 0
# を読み取った後、エントリが選択されたことが確認されます。行数ではありません。

SUB Main()
    # 1 は前のエントリ、HighJournal は使用可能な最大インデックスです。
    # ログは呼び出しの間に変更される場合があります。すでに見つかった行データの場合は、GetFoundedText を使用します。

    # 1 は前のエントリ、HighJournal は使用可能な最大インデックスです。
    IF UO.HighJournal() >= 1 THEN
        VAR text = UO.GetJournal(1)
        UO.Print(text)
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 1 は前のエントリ、HighJournal は使用可能な最大インデックスです。
- ログは呼び出しの間に変更される場合があります。すでに見つかった行データの場合は、GetFoundedText を使用します。

### 空のテキストと行のないテキストを区別する

```vb
# 空のテキストと行のないテキストを区別する
#
# 現在のインデックスにある行のテキストを読み取り、GetFoundedText/Line* のこのエントリを選択します。
#
# String - 行のテキスト、またはインデックスが正しくない/ジャーナルが空の場合は空の行。既存の行には空のテキストを含めることもできます。LineIndex >= 0
# を読み取った後、エントリが選択されたことが確認されます。行数ではありません。

SUB Main()
    # LineIndex=-1 は、選択したエントリが見つからない/削除されたことを意味します。 Len(text)=0 自体はこれを意味しません。
    # 診断出力がログに追加されるまで、テスト結果を保存します。

    # LineIndex=-1 は、選択したエントリが見つからない/削除されたことを意味します。 Len(text)=0 自体はこれを意味しません。
    VAR text = UO.GetJournal(0)
    VAR index = UO.LineIndex()
    IF index < 0 THEN
        UO.Print('No record')
    ELSE
        UO.Print('Text length: ' + STR(Len(text)))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- LineIndex=-1 は、選択したエントリが見つからない/削除されたことを意味します。 Len(text)=0 自体はこれを意味しません。
- 診断出力がログに追加されるまで、テスト結果を保存します。

---

[ru](API-UO-GetJournal) · [en](API-UO-GetJournal-en) · [uk](API-UO-GetJournal-uk) · [de](API-UO-GetJournal-de) · [fr](API-UO-GetJournal-fr) · [it](API-UO-GetJournal-it) · [es](API-UO-GetJournal-es) · [zh-tw](API-UO-GetJournal-zh-tw) · [ja](API-UO-GetJournal-ja) · [ko](API-UO-GetJournal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
