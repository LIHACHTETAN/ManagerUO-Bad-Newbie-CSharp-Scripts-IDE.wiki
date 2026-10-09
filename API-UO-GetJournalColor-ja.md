# UO.GetJournalColor

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

選択したエントリを変更せずに、現在のインデックスにある行の hue フィールドを読み取ります。

## 正確な構文

```text
UO.GetJournalColor(index:Integer) -> String
```

## パラメーター

- `index` — 必須 Integer は現在のインデックスです。0 は最新の行を意味し、1 は前の行を意味します。インデックスはメッセージが到着するとシフトされます。これは、テンプレートの serial ではなく、ID バリアントでも、InJournal の肯定的な結果でもありません。

## 戻り値

String - UO hue として 0x0044;インデックス 0x0000 が間違っている場合。これはRGBではありません。

## 動作

- 各呼び出しは現在位置を読み取ります。同じレコードのテキストとフィールドに一貫性がある場合は、最初に Journal(index)、次に GetFoundedText/Line* となります。 Null 値は実際のデータである可能性があります。
- ファミリ Basic Journal: https://forum.yoko.com.ua/viewtopic.php?p=27633 。ミリ秒マークは、この runtime の Now() に適応したものです。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. JournalColor

選択したエントリを変更せずに、現在のインデックスにある行の hue フィールドを読み取ります。この段階で、`JournalColor` が呼び出されます。各呼び出しは現在位置を読み取ります。同じレコードのテキストとフィールドに一貫性を持たせるには、最初に Journal(index)、次に GetFoundedText/Line* を使用します。 Null 値は実際のデータである可能性があります。ファミリ Basic Journal: https://forum.yoko.com.ua/viewtopic.php?p=27633 。ミリ秒マークは、この runtime の Now() への適応です。

```csharp
public string JournalColor(int index) => bridge.JournalColor(index);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `JournalColor`.

#### 2. JournalColor

`JournalColor` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public string JournalColor(int index) => GetJournalEntry(index) is JournalEntry entry ? $"0x{entry.Hue:X4}" : "0x0000";
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `JournalColor`.

外部コマンドの結果: String - UO hue として 0x0044;インデックス 0x0000 が間違っている場合。これはRGBではありません。


## 使用例

### 新しい入力フィールド

```vb
# 新しい入力フィールド
#
# 選択したエントリを変更せずに、現在のインデックスにある行の hue フィールドを読み取ります。
#
# String - UO hue として 0x0044;インデックス 0x0000 が間違っている場合。これはRGBではありません。

SUB Main()
    # 0 は新しい行のインデックスです。バッファの存在がチェックされます。
    # String - UO hue として 0x0044;インデックス 0x0000 が間違っている場合。これはRGBではありません。

    # 0 は新しい行のインデックスです。バッファの存在がチェックされます。
    IF UO.HighJournal() >= 0 THEN
        VAR value = UO.GetJournalColor(0)
        UO.Print(STR(value))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 0 は新しい行のインデックスです。バッファの存在がチェックされます。
- String - UO hue として 0x0044;インデックス 0x0000 が間違っている場合。これはRGBではありません。

### 前の投稿フィールド

```vb
# 前の投稿フィールド
#
# 選択したエントリを変更せずに、現在のインデックスにある行の hue フィールドを読み取ります。
#
# String - UO hue として 0x0044;インデックス 0x0000 が間違っている場合。これはRGBではありません。

SUB Main()
    # 1 は前の行であり、serial=1 ではありません。
    # 検索で選択されたエントリ GetFoundedText/Line* は変更されません。

    # 1 は前の行であり、serial=1 ではありません。
    IF UO.HighJournal() >= 1 THEN
        VAR value = UO.GetJournalColor(1)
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
# 選択したエントリを変更せずに、現在のインデックスにある行の hue フィールドを読み取ります。
#
# String - UO hue として 0x0044;インデックス 0x0000 が間違っている場合。これはRGBではありません。

SUB Main()
    # value は呼び出し時にフィールドをコピーします。待機しても変数は更新されません。
    # 現在の行 0 を再度読み取るには、コマンドを再度呼び出します。これはすでに別のエントリである可能性があります。

    # value は呼び出し時にフィールドをコピーします。待機しても変数は更新されません。
    VAR value = UO.GetJournalColor(0)
    UO.Wait(100)
    UO.Print('Saved value: ' + STR(value))
END SUB
```

**パラメーターと実行の説明:**

- value は呼び出し時にフィールドをコピーします。待機しても変数は更新されません。
- 現在の行 0 を再度読み取るには、コマンドを再度呼び出します。これはすでに別のエントリである可能性があります。

---

[ru](API-UO-GetJournalColor) · [en](API-UO-GetJournalColor-en) · [uk](API-UO-GetJournalColor-uk) · [de](API-UO-GetJournalColor-de) · [fr](API-UO-GetJournalColor-fr) · [it](API-UO-GetJournalColor-it) · [es](API-UO-GetJournalColor-es) · [zh-tw](API-UO-GetJournalColor-zh-tw) · [ja](API-UO-GetJournalColor-ja) · [ko](API-UO-GetJournalColor-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
