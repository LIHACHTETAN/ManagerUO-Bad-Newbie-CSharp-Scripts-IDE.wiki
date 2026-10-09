# UO.JournalTimer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

選択したエントリを変更せずに、現在のインデックスにある行の timestamp フィールドを読み取ります。

## 正確な構文

```text
UO.JournalTimer(index:Integer) -> Integer
```

## パラメーター

- `index` — 必須 Integer は現在のインデックスです。0 は最新の行を意味し、1 は前の行を意味します。インデックスはメッセージが到着するとシフトされます。これは、テンプレートの serial ではなく、ID バリアントでも、InJournal の肯定的な結果でもありません。

## 戻り値

Integer - runtime の開始からのミリ秒単位のレコード ラベル。Now() と互換性があります。 0 は runtime を開始する前に記録します。無効なインデックス/時間の場合は -1。これは、録音の経過時間や UO.Timer() の 10 分の 1 秒ではありません。

## 動作

- 各呼び出しは現在位置を読み取ります。同じレコードのテキストとフィールドに一貫性がある場合は、最初に Journal(index)、次に GetFoundedText/Line* となります。 Null 値は実際のデータである可能性があります。
- ファミリ Basic Journal: https://forum.yoko.com.ua/viewtopic.php?p=27633 。ミリ秒マークは、この runtime の Now() に適応したものです。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. JournalTimer

選択したエントリを変更せずに、現在のインデックスにある行の timestamp フィールドを読み取ります。

登録フォーム:
```text
UO.JournalTimer(index:Integer) -> Integer
```

各呼び出しは現在位置を読み取ります。同じレコードのテキストとフィールドに一貫性がある場合は、最初に Journal(index)、次に GetFoundedText/Line* となります。 Null 値は実際のデータである可能性があります。

テストされたフラグメント C#:
```csharp
public int JournalTimer(int index) => JournalEntryTime(index);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `JournalTimer`.

Integer - runtime の開始からのミリ秒単位のレコード ラベル。Now() と互換性があります。 0 は runtime を開始する前に記録します。無効なインデックス/時間の場合は -1。これは、録音の経過時間や UO.Timer() の 10 分の 1 秒ではありません。


## 使用例

### 新しい入力フィールド

```vb
# 新しい入力フィールド
#
# 選択したエントリを変更せずに、現在のインデックスにある行の timestamp フィールドを読み取ります。
#
# Integer - runtime の開始からのミリ秒単位のレコード ラベル。Now() と互換性があります。 0まで録画可能
# runtimeを起動します。無効なインデックス/時間の場合は -1。これは録音の年齢ではなく、10分の1秒でもありません
# UO.Timer().

SUB Main()
    # 0 は新しい行のインデックスです。バッファの存在がチェックされます。
    # Integer - runtime の開始からのミリ秒単位のレコード ラベル。Now() と互換性があります。 0まで録画可能
    # runtimeを起動します。無効なインデックス/時間の場合は -1。これは録音の年齢ではなく、10分の1秒でもありません
    # UO.Timer().

    IF UO.HighJournal() >= 0 THEN
        VAR value = UO.JournalTimer(0)
        UO.Print(STR(value))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 0 は新しい行のインデックスです。バッファの存在がチェックされます。
- Integer - runtime の開始からのミリ秒単位のレコード ラベル。Now() と互換性があります。 0 は runtime を開始する前に記録します。無効なインデックス/時間の場合は -1。これは、録音の経過時間や UO.Timer() の 10 分の 1 秒ではありません。

### 前の投稿フィールド

```vb
# 前の投稿フィールド
#
# 選択したエントリを変更せずに、現在のインデックスにある行の timestamp フィールドを読み取ります。
#
# Integer - runtime の開始からのミリ秒単位のレコード ラベル。Now() と互換性があります。 0まで録画可能
# runtimeを起動します。無効なインデックス/時間の場合は -1。これは録音の年齢ではなく、10分の1秒でもありません
# UO.Timer().

SUB Main()
    # 1 は前の行であり、serial=1 ではありません。
    # 検索で選択されたエントリ GetFoundedText/Line* は変更されません。

    IF UO.HighJournal() >= 1 THEN
        VAR value = UO.JournalTimer(1)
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
# 選択したエントリを変更せずに、現在のインデックスにある行の timestamp フィールドを読み取ります。
#
# Integer - runtime の開始からのミリ秒単位のレコード ラベル。Now() と互換性があります。 0まで録画可能
# runtimeを起動します。無効なインデックス/時間の場合は -1。これは録音の年齢ではなく、10分の1秒でもありません
# UO.Timer().

SUB Main()
    # value は呼び出し時にフィールドをコピーします。待機しても変数は更新されません。
    # 現在の行 0 を再度読み取るには、コマンドを再度呼び出します。それはすでに別の人である可能性があります
    # 記録する。

    VAR value = UO.JournalTimer(0)
    UO.Wait(100)
    UO.Print('Saved value: ' + STR(value))
END SUB
```

**パラメーターと実行の説明:**

- value は呼び出し時にフィールドをコピーします。待機しても変数は更新されません。
- 現在の行 0 を再度読み取るには、コマンドを再度呼び出します。これはすでに別のエントリである可能性があります。

---

[ru](API-UO-JournalTimer) · [en](API-UO-JournalTimer-en) · [uk](API-UO-JournalTimer-uk) · [de](API-UO-JournalTimer-de) · [fr](API-UO-JournalTimer-fr) · [it](API-UO-JournalTimer-it) · [es](API-UO-JournalTimer-es) · [zh-tw](API-UO-JournalTimer-zh-tw) · [ja](API-UO-JournalTimer-ja) · [ko](API-UO-JournalTimer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
