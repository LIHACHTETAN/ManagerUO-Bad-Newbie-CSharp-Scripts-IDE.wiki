# UO.FoundedParamId

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

一致した検索パターンの選択肢の番号を返します。

## 正確な構文

```text
UO.FoundedParamId() -> Any
```

## パラメーター

引数はありません。

## 戻り値

Integer - | を介した空でない代替のリスト内の 0 からのインデックス: success|failed は、success には 0、failed には 1 を与えます。適切な代替案が複数ある場合は、テンプレート内の最初の代替案が採用されます。マッチングなし、または直接 Journal の後に 0 も。これは作成者の serial ではなく、行番号でも、メッセージの type でもありません。

## 動作

- 検索および Journal/GetJournal/LastJournalMessage は、現在のスクリプト内の 1 つのレコードのテキストとフィールドを保存します。新しいメッセージはこれらのフィールドを置き換えません。レコードが制限付きジャーナルから削除された場合、保持されたフィールドは残りますが、LineIndex/GetFoundedTextIndex は -1 を返します。次の検索または読み取りでは、別のエントリが選択されます。検索の失敗、インデックスの無効、およびこのスクリプトによるクリアにより、選択がリセットされます。
- まずは検索結果＞0を確認してください。 0 値自体は成功を確認するものではありません。エッジスペースと空の代替は、番号を付ける前に削除されます。
- プライマリディレクトリ: https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  。この適応では、ID は代替を表し、作成者フィールドとタイプ フィールドは LineID/LineMsgType 経由で個別に利用可能です。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteClientApiCompatibility

一致した検索パターンの代替の番号を返します。検索および Journal/GetJournal/LastJournalMessage は、現在のスクリプト内の 1 つのレコードのテキストとフィールドを保存します。新しいメッセージはこれらのフィールドを置き換えません。レコードが制限付きジャーナルから削除された場合、保持されたフィールドは残りますが、LineIndex/GetFoundedTextIndex は -1 を返します。次の検索または読み取りでは、別のエントリが選択されます。検索の失敗、インデックスの無効、およびこのスクリプトによるクリアにより、選択がリセットされます。まずは検索結果＞0を確認してください。 0 値自体は成功を確認するものではありません。エッジスペースと空の代替部分は、番号を付ける前に削除されます。プライマリディレクトリ: https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  。この適応では、ID は代替を表し、作成者フィールドとタイプ フィールドは LineID/LineMsgType を通じて個別に利用できます。

```csharp
case "foundedparamid":
                    return new InjectionValue(foundedTextId >= 0 ? foundedTextId : 0);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

外部コマンドの結果: Integer - | を介した空でない代替のリスト内の 0 からのインデックス: success|failed は、success には 0、failed には 1 を与えます。適切な代替案が複数ある場合は、テンプレート内の最初の代替案が採用されます。マッチングなし、または直接 Journal の後に 0 も。これは作成者の serial ではなく、行番号でも、メッセージの type でもありません。


## 使用例

### 2 つの結果

```vb
# 2 つの結果
#
# 一致した検索パターンの選択肢の番号を返します。
#
# Integer - | を介した空でない代替のリスト内の 0 からのインデックス: success|failed は、success には 0、failed には 1
# を与えます。適切な代替案が複数ある場合は、テンプレート内の最初の代替案が採用されます。マッチングなし、または直接 Journal の後に 0 も。これは作成者の serial
# ではなく、行番号でも、メッセージの type でもありません。

SUB Main()
    # success は 0 の代替品であり、failed は 1 の代替品です。検索の成功は個別にチェックされます。
    # これはテキスト解析であり、サーバーによるゲーム動作の確認ではありません。

    # success は 0 の代替品であり、failed は 1 の代替品です。検索の成功は個別にチェックされます。
    IF UO.InJournal('success|failed') > 0 THEN
        VAR outcome = UO.FoundedParamId()
        IF outcome = 0 THEN
            UO.Print('Success text')
        ELSE
            UO.Print('Failure text')
        END IF
    END IF
END SUB
```

**パラメーターと実行の説明:**

- success は 0 の代替品であり、failed は 1 の代替品です。検索の成功は個別にチェックされます。
- これはテキスト解析であり、サーバーによるゲーム動作の確認ではありません。

### ケースなし3選

```vb
# ケースなし3選
#
# 一致した検索パターンの選択肢の番号を返します。
#
# Integer - | を介した空でない代替のリスト内の 0 からのインデックス: success|failed は、success には 0、failed には 1
# を与えます。適切な代替案が複数ある場合は、テンプレート内の最初の代替案が採用されます。マッチングなし、または直接 Journal の後に 0 も。これは作成者の serial
# ではなく、行番号でも、メッセージの type でもありません。

SUB Main()
    # -1 はレジスタを無効にします。結果 0、1、2 は選択肢の順序に対応します。
    # 文字列に複数のオプションが含まれている場合は、順序で最初に一致したパターンが返されます。

    # -1 はレジスタを無効にします。結果 0、1、2 は選択肢の順序に対応します。
    IF UO.InJournal('mining|ore|empty', -1) > 0 THEN
        VAR kind = UO.FoundedParamId()
        UO.Print('Alternative: ' + STR(kind))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- -1 はレジスタを無効にします。結果 0、1、2 は選択肢の順序に対応します。
- 文字列に複数のオプションが含まれている場合は、順序で最初に一致したパターンが返されます。

### 別の行を読む前に結果を保存する

```vb
# 別の行を読む前に結果を保存する
#
# 一致した検索パターンの選択肢の番号を返します。
#
# Integer - | を介した空でない代替のリスト内の 0 からのインデックス: success|failed は、success には 0、failed には 1
# を与えます。適切な代替案が複数ある場合は、テンプレート内の最初の代替案が採用されます。マッチングなし、または直接 Journal の後に 0 も。これは作成者の serial
# ではなく、行番号でも、メッセージの type でもありません。

SUB Main()
    # Journal(0) は選択を反転し、ID の選択肢をリセットするため、outcome が事前に保存されます。
    # Journal の後の新しい呼び出し getter は、以前のパターンを記述しなくなりました。

    # Journal(0) は選択を反転し、ID の選択肢をリセットするため、outcome が事前に保存されます。
    IF UO.InJournal('success|failed') > 0 THEN
        VAR outcome = UO.FoundedParamId()
        VAR latest = UO.Journal(0)
        UO.Print('Saved outcome: ' + STR(outcome))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- Journal(0) は選択を反転し、ID の選択肢をリセットするため、outcome が事前に保存されます。
- Journal の後の新しい呼び出し getter は、以前のパターンを記述しなくなりました。

---

[ru](API-UO-FoundedParamId) · [en](API-UO-FoundedParamId-en) · [uk](API-UO-FoundedParamId-uk) · [de](API-UO-FoundedParamId-de) · [fr](API-UO-FoundedParamId-fr) · [it](API-UO-FoundedParamId-it) · [es](API-UO-FoundedParamId-es) · [zh-tw](API-UO-FoundedParamId-zh-tw) · [ja](API-UO-FoundedParamId-ja) · [ko](API-UO-FoundedParamId-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
