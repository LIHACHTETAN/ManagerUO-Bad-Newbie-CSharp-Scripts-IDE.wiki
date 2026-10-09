# UO.SetJournalLine

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

行のテキストを変更します。別の 1 引数形式で検索の下限を指定します。

## 正確な構文

```text
UO.SetJournalLine(StringIndex:Any, Text:Any) -> Unit
UO.SetJournalLine(index:Integer) -> Unit
UO.SetJournalLine(index:Integer, text:String) -> Unit
```

## パラメーター

- `index` — フォーム (index,text) の場合: 現在のインデックスは 0 からのもので、0 は新しい行です。形式 (index) の場合: インデックス Journal ではなく、内部バッファーの先頭からスキップされる古い行の数。 0 は制限を解除します。負の 1 つの引数の境界は、0 に制限されます。
- `StringIndex` — 互換性のある 2 つの引数の登録で index という名前を付けます: 0 からの現在のインデックス Journal。
- `text` — 空の行を含む既存の行の新しいテキスト。テキスト置換フォームでは必須です。
- `Text` — 互換登録のtextと同じ値。

## 戻り値

Unit - 戻り値はありません。インデックスが無効な場合、2 引数形式は何も変更しません。引数が 1 つの形式ではテキストは変更されません。

## 動作

- 置換はローカルで行われ、サーバーには何も送信されません。著者/時間フィールドは保持されます。すでに選択されているテキスト スナップショットは、Journal または検索が繰り返されるまで同じままです。
- 1 つの引数の境界は、非推奨の拡張機能です。つまり、現在のバッファー内の古い行の数です。記録が追放/削除されると、その意味が変わります。アクション間の信頼できる境界を得るには、InJournalBetweenTimes を Now() とともに使用します。
- 2 引数形式の主参照:  。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. SetJournalLine

行のテキストを変更します。別の 1 引数形式で検索の下限を指定します。

登録フォーム:
```text
UO.SetJournalLine(index:Integer) -> Unit
UO.SetJournalLine(index:Integer, text:String) -> Unit
UO.SetJournalLine(StringIndex:Any, Text:Any) -> Unit
```

置換はローカルで行われ、サーバーには何も送信されません。著者/時間フィールドは保持されます。すでに選択されているテキスト スナップショットは、Journal または検索が繰り返されるまで同じままです。

テストされたフラグメント C#:
```csharp
public void SetJournalLine(int index) => bridge.SetJournalLine(index);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `SetJournalLine`.

#### 2. SetJournalLine

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

1 つの引数の境界は、非推奨の拡張機能です。つまり、現在のバッファー内の古い行の数です。記録が追放/削除されると、その意味が変わります。アクション間の信頼できる境界を得るには、InJournalBetweenTimes と Now() を使用します。

テストされたフラグメント C#:
```csharp
public void SetJournalLine(int index, string text) => bridge.SetJournalLine(index, text);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `SetJournalLine`.

#### 3. ExecuteClientApiCompatibility

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

2 引数形式の主参照:  。

テストされたフラグメント C#:
```csharp
case "setjournalline":
                    if (arguments.Length > 1) bridge.SetJournalLine(Arg(0), Text(1));
                    else bridge.SetJournalLine(Arg(0));
                    return InjectionValue.Unit;
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 4. SetJournalLine

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

2 引数形式の主参照:  。

テストされたフラグメント C#:
```csharp
public void SetJournalLine(int index) => _journalLine = Math.Max(0, index);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `SetJournalLine`.

#### 5. SetJournalLine

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

2 引数形式の主参照:  。

テストされたフラグメント C#:
```csharp
public void SetJournalLine(int index, string text) => Invoke(() =>
        {
            JournalEntry entry = GetJournalEntryUnsafe(index);
            if (entry != null)
            {
                entry.Text = text ?? string.Empty;
            }
        });
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `SetJournalLine`.

Unit - 戻り値はありません。インデックスが無効な場合、2 引数形式は何も変更しません。引数が 1 つの形式ではテキストは変更されません。


## 使用例

### 最後の行にマークを付ける

```vb
# 最後の行にマークを付ける
#
# 行のテキストを変更します。別の 1 引数形式で検索の下限を指定します。
#
# Unit - 戻り値はありません。インデックスが無効な場合、2 引数形式は何も行いません。
# 変化します。引数が 1 つの形式ではテキストは変更されません。

SUB Main()
    # 0 - 新しい行。 2 番目の引数は新しい全文です。
    # これにより、ローカル バッファが変更されます。読み取りと書き込みの間に新しいメッセージが到着する場合があります。インデックスなし
    # は定数 ID です。

    IF UO.HighJournal() >= 0 THEN
        VAR text = UO.Journal(0)
        UO.SetJournalLine(0, '[read] ' + text)
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 0 - 新しい行。 2 番目の引数は新しい全文です。
- これにより、ローカル バッファが変更されます。読み取りと書き込みの間に新しいメッセージが到着する場合があります。インデックスは定数 ID ではありません。

### テキストを空の文字列に置き換えます

```vb
# テキストを空の文字列に置き換えます
#
# 行のテキストを変更します。別の 1 引数形式で検索の下限を指定します。
#
# Unit - 戻り値はありません。インデックスが無効な場合、2 引数形式は何も行いません。
# 変化します。引数が 1 つの形式ではテキストは変更されません。

SUB Main()
    # 空行はテキストを置き換えますが、エントリやその作成者は削除されません。
    # 無効なインデックスはスキップされます。 exists は、text="" であっても TRUE になる可能性があります。

    UO.SetJournalLine(0, '')
    VAR text = UO.Journal(0)
    VAR exists = UO.LineIndex() >= 0
    UO.Print(STR(exists))
END SUB
```

**パラメーターと実行の説明:**

- 空行はテキストを置き換えますが、エントリやその作成者は削除されません。
- 無効なインデックスはスキップされます。 exists は、text="" であっても TRUE になる可能性があります。

### 検索制限を解除する

```vb
# 検索制限を解除する
#
# 行のテキストを変更します。別の 1 引数形式で検索の下限を指定します。
#
# Unit - 戻り値はありません。インデックスが無効な場合、2 引数形式は何も行いません。
# 変化します。引数が 1 つの形式ではテキストは変更されません。

SUB Main()
    # 1 つの引数 0 は、古い行をスキップしないことを意味します。これはコマンドの別の形式です。
    # 制限なしで大文字と小文字を区別せずに検索します。このフォームではテキストは置き換えられません。

    UO.SetJournalLine(0)
    VAR found = UO.InJournal('notice', -1)
    UO.Print(STR(found))
END SUB
```

**パラメーターと実行の説明:**

- 1 つの引数 0 は、古い行をスキップしないことを意味します。これはコマンドの別の形式です。
- 制限なしで大文字と小文字を区別せずに検索します。このフォームではテキストは置き換えられません。

---

[ru](API-UO-SetJournalLine) · [en](API-UO-SetJournalLine-en) · [uk](API-UO-SetJournalLine-uk) · [de](API-UO-SetJournalLine-de) · [fr](API-UO-SetJournalLine-fr) · [it](API-UO-SetJournalLine-it) · [es](API-UO-SetJournalLine-es) · [zh-tw](API-UO-SetJournalLine-zh-tw) · [ja](API-UO-SetJournalLine-ja) · [ko](API-UO-SetJournalLine-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
