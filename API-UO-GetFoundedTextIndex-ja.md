# UO.GetFoundedTextIndex

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

選択したエントリがまだログに保存されている場合は、そのエントリの現在のインデックスを返します。

## 正確な構文

```text
UO.GetFoundedTextIndex() -> Integer
```

## パラメーター

引数はありません。

## 戻り値

Integer は、0 (最新の行) からの現在のインデックスです。 -1 は、選択の余地がない、または選択したエントリがすでに削除/削除されていることを意味します。これは InJournal の結果ではありません。インデックスから 1 を減算する必要はありません。

## 動作

- 検索および Journal/GetJournal/LastJournalMessage は、現在のスクリプト内の 1 つのレコードのテキストとフィールドを保存します。新しいメッセージはこれらのフィールドを置き換えません。レコードが制限付きジャーナルから削除された場合、保持されたフィールドは残りますが、LineIndex/GetFoundedTextIndex は -1 を返します。次の検索または読み取りでは、別のエントリが選択されます。検索の失敗、インデックスの無効、およびこのスクリプトによるクリアにより、選択がリセットされます。
- インデックスはレコードの ID に基づいて再計算されます。新しいメッセージを受信すると増加します。古いストアド インデックスは永続的な ID ではありません。テキストの場合は、GetFoundedText の方が安全です。
- プライマリディレクトリ:  ;インデックスの順序は Basic に適応されます: https://forum.yoko.com.ua/viewtopic.php?p=27633 。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. GetFoundedTextIndex

選択したエントリがまだログに保存されている場合は、そのエントリの現在のインデックスを返します。検索および Journal/GetJournal/LastJournalMessage は、現在のスクリプト内の 1 つのレコードのテキストとフィールドを保存します。新しいメッセージはこれらのフィールドを置き換えません。レコードが制限付きジャーナルから削除された場合、保持されたフィールドは残りますが、LineIndex/GetFoundedTextIndex は -1 を返します。次の検索または読み取りでは、別のエントリが選択されます。検索の失敗、インデックスの無効、およびこのスクリプトによるクリアにより、選択がリセットされます。インデックスはレコードの ID に基づいて再計算されます。新しいメッセージを受信すると増加します。保存された古いインデックスは永続的な ID ではありません。テキストの場合は、GetFoundedText の方が安全です。プライマリディレクトリ:  ;インデックスの順序は Basic に適合します: https://forum.yoko.com.ua/viewtopic.php?p=27633。

```csharp
public int GetFoundedTextIndex() => selectedJournalEntry != null && bridge is IApiJournalReader reader
            ? reader.FindJournalEntryIndex(selectedJournalEntry.Identity) : foundedTextIndex;
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `GetFoundedTextIndex`.

外部コマンドの結果: Integer - 0 からの現在のインデックス (最新行)。 -1 は、選択の余地がない、または選択したエントリがすでに削除/削除されていることを意味します。これは InJournal の結果ではありません。インデックスから 1 を減算する必要はありません。


## 使用例

### 見つかったレコードのインデックス

```vb
# 見つかったレコードのインデックス
#
# 選択したエントリがまだログに保存されている場合は、そのエントリの現在のインデックスを返します。
#
# Integer は、0 (最新の行) からの現在のインデックスです。 -1 は、選択の余地がない、または選択したエントリがすでに削除/削除されていることを意味します。これは
# InJournal の結果ではありません。インデックスから 1 を減算する必要はありません。

SUB Main()
    # 引数なしの Getter は、現在のスクリプトの選択内容を読み取ります。 0 - 新しい行、-1 - 現在のバッファーに行がありません。
    # テキストは保存されたエントリから取得されるため、新しいメッセージによって置き換えられることはありません。

    # 引数なしの Getter は、現在のスクリプトの選択内容を読み取ります。 0 - 新しい行、-1 - 現在のバッファーに行がありません。
    IF UO.InJournal('notice') > 0 THEN
        VAR index = UO.GetFoundedTextIndex()
        VAR text = UO.GetFoundedText()
        UO.Print(STR(index) + ': ' + text)
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 引数なしの Getter は、現在のスクリプトの選択内容を読み取ります。 0 - 新しい行、-1 - 現在のバッファーに行がありません。
- テキストは保存されたエントリから取得されるため、新しいメッセージによって置き換えられることはありません。

### 先読みを確認する

```vb
# 先読みを確認する
#
# 選択したエントリがまだログに保存されている場合は、そのエントリの現在のインデックスを返します。
#
# Integer は、0 (最新の行) からの現在のインデックスです。 -1 は、選択の余地がない、または選択したエントリがすでに削除/削除されていることを意味します。これは
# InJournal の結果ではありません。インデックスから 1 を減算する必要はありません。

SUB Main()
    # Journal(0) は最後のエントリを選択します。チェックでは空のログは除外されます。
    # 空の text は有効なエントリとして許可されます。

    # Journal(0) は最後のエントリを選択します。チェックでは空のログは除外されます。
    VAR text = UO.Journal(0)
    IF UO.GetFoundedTextIndex() >= 0 THEN
        UO.Print(text)
    END IF
END SUB
```

**パラメーターと実行の説明:**

- Journal(0) は最後のエントリを選択します。チェックでは空のログは除外されます。
- 空の text は有効なエントリとして許可されます。

### 待機後にインデックスを更新する

```vb
# 待機後にインデックスを更新する
#
# 選択したエントリがまだログに保存されている場合は、そのエントリの現在のインデックスを返します。
#
# Integer は、0 (最新の行) からの現在のインデックスです。 -1 は、選択の余地がない、または選択したエントリがすでに削除/削除されていることを意味します。これは
# InJournal の結果ではありません。インデックスから 1 を減算する必要はありません。

SUB Main()
    # 100 ミリ秒待つと、新しいメッセージが到着できるようになります。 after は同じエントリを再度見つけます。
    # after は、削除されると増加するか、-1 になる可能性があります。 GetFoundedText には保存されたテキストがまだ含まれています。

    # 100 ミリ秒待つと、新しいメッセージが到着できるようになります。 after は同じエントリを再度見つけます。
    IF UO.InJournal('needle') > 0 THEN
        VAR before = UO.GetFoundedTextIndex()
        UO.Wait(100)
        VAR after = UO.GetFoundedTextIndex()
        UO.Print(STR(before) + ' -> ' + STR(after))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 100 ミリ秒待つと、新しいメッセージが到着できるようになります。 after は同じエントリを再度見つけます。
- after は、削除されると増加するか、-1 になる可能性があります。 GetFoundedText には保存されたテキストがまだ含まれています。

---

[ru](API-UO-GetFoundedTextIndex) · [en](API-UO-GetFoundedTextIndex-en) · [uk](API-UO-GetFoundedTextIndex-uk) · [de](API-UO-GetFoundedTextIndex-de) · [fr](API-UO-GetFoundedTextIndex-fr) · [it](API-UO-GetFoundedTextIndex-it) · [es](API-UO-GetFoundedTextIndex-es) · [zh-tw](API-UO-GetFoundedTextIndex-zh-tw) · [ja](API-UO-GetFoundedTextIndex-ja) · [ko](API-UO-GetFoundedTextIndex-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
