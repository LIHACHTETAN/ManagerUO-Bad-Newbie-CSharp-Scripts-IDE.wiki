# UO.GetJournalSerial

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

選択したエントリを変更せずに、現在のインデックスにある行の serial フィールドを読み取ります。

## 正確な構文

```text
UO.GetJournalSerial(index:Integer) -> String
```

## パラメーター

- `index` — 必須 Integer は現在のインデックスです。0 は最新の行を意味し、1 は前の行を意味します。インデックスはメッセージが到着するとシフトされます。これは、テンプレートの serial ではなく、ID バリアントでも、InJournal の肯定的な結果でもありません。

## 戻り値

String - 0x00001234 としての作者による serial。インデックス 0x00000000 が間違っている場合。

## 動作

- 各呼び出しは現在位置を読み取ります。同じレコードのテキストとフィールドに一貫性がある場合は、最初に Journal(index)、次に GetFoundedText/Line* となります。 Null 値は実際のデータである可能性があります。
- ファミリ Basic Journal: https://forum.yoko.com.ua/viewtopic.php?p=27633 。ミリ秒マークは、この runtime の Now() に適応したものです。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. JournalSerial

選択したエントリを変更せずに、現在のインデックスにある行の serial フィールドを読み取ります。この段階で、`JournalSerial` が呼び出されます。各呼び出しは現在位置を読み取ります。同じレコードのテキストとフィールドに一貫性を持たせるには、最初に Journal(index)、次に GetFoundedText/Line* を使用します。 Null 値は実際のデータである可能性があります。ファミリ Basic Journal: https://forum.yoko.com.ua/viewtopic.php?p=27633 。ミリ秒マークは、この runtime の Now() への適応です。

```csharp
public string JournalSerial(int index) => bridge.JournalSerial(index);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `JournalSerial`.

#### 2. JournalSerial

`JournalSerial` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public string JournalSerial(int index) => GetJournalEntry(index) is JournalEntry entry ? $"0x{entry.Serial:X8}" : "0x00000000";
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `JournalSerial`.

外部コマンドの結果: String - 0x00001234 としての serial 作成者。インデックス 0x00000000 が間違っている場合。


## 使用例

### 新しい入力フィールド

```vb
# 新しい入力フィールド
#
# 選択したエントリを変更せずに、現在のインデックスにある行の serial フィールドを読み取ります。
#
# String - 0x00001234 としての作者による serial。インデックス 0x00000000 が間違っている場合。

SUB Main()
    # 0 は新しい行のインデックスです。バッファの存在がチェックされます。
    # String - 0x00001234 としての作者による serial。インデックス 0x00000000 が間違っている場合。

    # 0 は新しい行のインデックスです。バッファの存在がチェックされます。
    IF UO.HighJournal() >= 0 THEN
        VAR value = UO.GetJournalSerial(0)
        UO.Print(STR(value))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 0 は新しい行のインデックスです。バッファの存在がチェックされます。
- String - 0x00001234 としての作者による serial。インデックス 0x00000000 が間違っている場合。

### 前の投稿フィールド

```vb
# 前の投稿フィールド
#
# 選択したエントリを変更せずに、現在のインデックスにある行の serial フィールドを読み取ります。
#
# String - 0x00001234 としての作者による serial。インデックス 0x00000000 が間違っている場合。

SUB Main()
    # 1 は前の行であり、serial=1 ではありません。
    # 検索で選択されたエントリ GetFoundedText/Line* は変更されません。

    # 1 は前の行であり、serial=1 ではありません。
    IF UO.HighJournal() >= 1 THEN
        VAR value = UO.GetJournalSerial(1)
        UO.Print(STR(value))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 1 は前の行であり、serial=1 ではありません。
- 検索で選択されたエントリ GetFoundedText/Line* は変更されません。

### 次のアクションの前に値を保存する

```vb
# 次のアクションの前に値を保存する
#
# 選択したエントリを変更せずに、現在のインデックスにある行の serial フィールドを読み取ります。
#
# String - 0x00001234 としての作者による serial。インデックス 0x00000000 が間違っている場合。

SUB Main()
    # value は呼び出し時にフィールドをコピーします。待機しても変数は更新されません。
    # 現在の行 0 を再度読み取るには、コマンドを再度呼び出します。これはすでに別のエントリである可能性があります。

    # value は呼び出し時にフィールドをコピーします。待機しても変数は更新されません。
    VAR value = UO.GetJournalSerial(0)
    UO.Wait(100)
    UO.Print('Saved value: ' + STR(value))
END SUB
```

**パラメーターと実行の説明:**

- value は呼び出し時にフィールドをコピーします。待機しても変数は更新されません。
- 現在の行 0 を再度読み取るには、コマンドを再度呼び出します。これはすでに別のエントリである可能性があります。

---

[ru](API-UO-GetJournalSerial) · [en](API-UO-GetJournalSerial-en) · [uk](API-UO-GetJournalSerial-uk) · [de](API-UO-GetJournalSerial-de) · [fr](API-UO-GetJournalSerial-fr) · [it](API-UO-GetJournalSerial-it) · [es](API-UO-GetJournalSerial-es) · [zh-tw](API-UO-GetJournalSerial-zh-tw) · [ja](API-UO-GetJournalSerial-ja) · [ko](API-UO-GetJournalSerial-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
