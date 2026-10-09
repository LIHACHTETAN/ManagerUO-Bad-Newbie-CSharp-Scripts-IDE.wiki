# UO.JournalSerial

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

選択したエントリを変更せずに、現在のインデックスにある行の serial フィールドを読み取ります。

## 正確な構文

```text
UO.JournalSerial(index:Integer) -> String
```

## パラメーター

- `index` — 必須 Integer は現在のインデックスです。0 は最新の行を意味し、1 は前の行を意味します。インデックスはメッセージが到着するとシフトされます。これは、テンプレートの serial ではなく、ID バリアントでも、InJournal の肯定的な結果でもありません。

## 戻り値

String - 0x00001234 としての作者による serial。インデックス 0x00000000 が間違っている場合。

## 動作

- 各呼び出しは現在位置を読み取ります。同じレコードのテキストとフィールドに一貫性がある場合は、最初に Journal(index)、次に GetFoundedText/Line* となります。 Null 値は実際のデータである可能性があります。
- ファミリ Basic Journal: https://forum.yoko.com.ua/viewtopic.php?p=27633 。ミリ秒マークは、この runtime の Now() に適応したものです。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. JournalSerial

選択したエントリを変更せずに、現在のインデックスにある行の serial フィールドを読み取ります。

登録フォーム:
```text
UO.JournalSerial(index:Integer) -> String
```

各呼び出しは現在位置を読み取ります。同じレコードのテキストとフィールドに一貫性がある場合は、最初に Journal(index)、次に GetFoundedText/Line* となります。 Null 値は実際のデータである可能性があります。

テストされたフラグメント C#:
```csharp
public string JournalSerial(int index) => bridge.JournalSerial(index);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `JournalSerial`.

#### 2. JournalSerial

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

ファミリ Basic Journal: https://forum.yoko.com.ua/viewtopic.php?p=27633。ミリ秒マークは、この runtime の Now() への適応です。

検証済みフラグメント C#:
```csharp
public string JournalSerial(int index) => GetJournalEntry(index) is JournalEntry entry ? $"0x{entry.Serial:X8}" : "0x00000000";
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `JournalSerial`.

String - 0x00001234 としての作者による serial。インデックス 0x00000000 が間違っている場合。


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

    IF UO.HighJournal() >= 0 THEN
        VAR value = UO.JournalSerial(0)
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

    IF UO.HighJournal() >= 1 THEN
        VAR value = UO.JournalSerial(1)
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
    # 現在の行 0 を再度読み取るには、コマンドを再度呼び出します。それはすでに別の人である可能性があります
    # 記録する。

    VAR value = UO.JournalSerial(0)
    UO.Wait(100)
    UO.Print('Saved value: ' + STR(value))
END SUB
```

**パラメーターと実行の説明:**

- value は呼び出し時にフィールドをコピーします。待機しても変数は更新されません。
- 現在の行 0 を再度読み取るには、コマンドを再度呼び出します。これはすでに別のエントリである可能性があります。

---

[ru](API-UO-JournalSerial) · [en](API-UO-JournalSerial-en) · [uk](API-UO-JournalSerial-uk) · [de](API-UO-JournalSerial-de) · [fr](API-UO-JournalSerial-fr) · [it](API-UO-JournalSerial-it) · [es](API-UO-JournalSerial-es) · [zh-tw](API-UO-JournalSerial-zh-tw) · [ja](API-UO-JournalSerial-ja) · [ko](API-UO-JournalSerial-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
