# UO.LineCount

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

最後の検索から一致する行の数を読み取ります。

## 正確な構文

```text
UO.LineCount() -> Any
```

## パラメーター

引数はありません。

## 戻り値

Integer は、最後にチェックされた領域内の一致するレコードの数です。一致するものがない場合は 0。 newestOnly=TRUE では 1 を超えません。 This is not the number of lines in the entire log, nor the number of occurrences of a substring in one message, nor the position of the text found.

## 動作

- 検索では、制限、時間、serial、hue、および単一引数 SetJournalLine が考慮されます。直接 Journal/GetJournal はカウンターを再計算しません。 Cleaning resets it.カウンタは現在のスクリプトのブリッジに属します。
- プライマリディレクトリ: 

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

最後の検索から一致する行の数を読み取ります。

登録フォーム:
```text
UO.LineCount() -> Any
```

検索では、制限、時間、serial、hue、および単一引数 SetJournalLine が考慮されます。直接 Journal/GetJournal はカウンターを再計算しません。 Cleaning resets it.カウンタは現在のスクリプトのブリッジに属します。

テストされたフラグメント C#:
```csharp
case "linecount": return new InjectionValue(bridge.JournalMatchCount());
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. JournalMatchCount

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

プライマリディレクトリ: 

テストされたフラグメント C#:
```csharp
public int JournalMatchCount() => _journalMatchCount;
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `JournalMatchCount`.

Integer は、最後にチェックされた領域内の一致するレコードの数です。一致するものがない場合は 0。 newestOnly=TRUE では 1 を超えません。 This is not the number of lines in the entire log, nor the number of occurrences of a substring in one message, nor the position of the text found.


## 使用例

### All matches

```vb
# All matches
#
# 最後の検索から一致する行の数を読み取ります。
#
# Integer は、最後にチェックされた領域内の一致するレコードの数です。 0 in the absence
# coincidences; newestOnly=TRUE では 1 を超えません。これはログ全体の行数ではなく、行数でもありません。
# 見つかったテキストの位置ではなく、1 つのメッセージ内の部分文字列の出現を確認します。

SUB Main()
    # 無制限に検索して登録してください。行内の ore の数ではなく、行がカウントされます。
    # result - 位置プラス 1; matches - 別途数量。

    VAR result = UO.InJournal('ore', -1)
    VAR matches = UO.LineCount()
    UO.Print(STR(matches))
END SUB
```

**パラメーターと実行の説明:**

- 無制限に検索して登録してください。行内の ore の数ではなく、行がカウントされます。
- result - 位置プラス 1; matches - 別途数量。

### 最後の 10 行間の一致

```vb
# 最後の 10 行間の一致
#
# 最後の検索から一致する行の数を読み取ります。
#
# Integer は、最後にチェックされた領域内の一致するレコードの数です。 0 in the absence
# coincidences; newestOnly=TRUE では 1 を超えません。これはログ全体の行数ではなく、行数でもありません。
# 見つかったテキストの位置ではなく、1 つのメッセージ内の部分文字列の出現を確認します。

SUB Main()
    # 10 — チェックされる最大行数。場合が考慮されます。
    # もっと古い一致がある場合でも、番号は 0 から 10 までになります。

    VAR result = UO.InJournal('ore', 10)
    UO.Print(STR(UO.LineCount()))
END SUB
```

**パラメーターと実行の説明:**

- 10 — チェックされる最大行数。場合が考慮されます。
- もっと古い一致がある場合でも、番号は 0 から 10 までになります。

### Early Finish Search

```vb
# Early Finish Search
#
# 最後の検索から一致する行の数を読み取ります。
#
# Integer は、最後にチェックされた領域内の一致するレコードの数です。 0 in the absence
# coincidences; newestOnly=TRUE では 1 を超えません。これはログ全体の行数ではなく、行数でもありません。
# 見つかったテキストの位置ではなく、1 つのメッセージ内の部分文字列の出現を確認します。

SUB Main()
    # serial/color=-1、時間=0/0 - フィルターは無効になっています。 TRUE は最初の適切な検索で検索を停止します
    # ライン。
    # checkedMatches は 0 または 1 と等しく、ログ全体の一致の総数を示しません。

    VAR result = UO.InJournal('ore', -1, -1, 0, 0, TRUE, FALSE)
    VAR checkedMatches = UO.LineCount()
    UO.Print(STR(checkedMatches))
END SUB
```

**パラメーターと実行の説明:**

- serial/color=-1、時間=0/0 - フィルターは無効になっています。 TRUE は、最初に一致した行で検索を停止します。
- checkedMatches は 0 または 1 と等しく、ログ全体の一致の総数を示しません。

---

[ru](API-UO-LineCount) · [en](API-UO-LineCount-en) · [uk](API-UO-LineCount-uk) · [de](API-UO-LineCount-de) · [fr](API-UO-LineCount-fr) · [it](API-UO-LineCount-it) · [es](API-UO-LineCount-es) · [zh-tw](API-UO-LineCount-zh-tw) · [ja](API-UO-LineCount-ja) · [ko](API-UO-LineCount-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
