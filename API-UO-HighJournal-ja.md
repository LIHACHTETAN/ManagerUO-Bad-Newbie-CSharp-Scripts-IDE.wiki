# UO.HighJournal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

利用可能な最大のログ インデックスを返します。

## 正確な構文

```text
UO.HighJournal() -> Any
```

## パラメーター

引数はありません。

## 戻り値

Integer — 行数から空ではないジャーナルの場合は 1、空のジャーナルの場合は -1 を引いた数。 Basic では、インデックス 0 が最新の行で、最大インデックスが最も古い行になります。これはインデックスの制限であり、一致の数ではありません。

## 動作

- 新しいメッセージとクリーニングによって境界が変わります。ここでの順序は、新しいレコードから古いレコードへの Journal(0) です。
- プライマリディレクトリ: 

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

利用可能な最大のログ インデックスを返します。

登録フォーム:
```text
UO.HighJournal() -> Any
```

新しいメッセージとクリーニングによって境界が変わります。ここでの順序は、新しいレコードから古いレコードへの Journal(0) です。

テストされたフラグメント C#:
```csharp
case "highjournal": return new InjectionValue(bridge.JournalEntryCount() == 0 ? -1 : bridge.JournalEntryCount() - 1);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. JournalEntryCount

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

プライマリディレクトリ: 

テストされたフラグメント C#:
```csharp
public int JournalEntryCount() => Invoke(() => JournalManager.Entries.Count);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `JournalEntryCount`.

Integer — 行数から空ではないジャーナルの場合は 1、空のジャーナルの場合は -1 を引いた数。 Basic では、インデックス 0 が最新の行で、最大インデックスが最も古い行になります。これはインデックスの制限であり、一致の数ではありません。


## 使用例

### エントリを確認する

```vb
# エントリを確認する
#
# 利用可能な最大のログ インデックスを返します。
#
# Integer — 行数から空ではないジャーナルの場合は 1、空のジャーナルの場合は -1 を引いた数。 Basic では、インデックス 0 は次のとおりです。
# 最新の行、最大のインデックスが最も古いものになります。これはインデックスの制限であり、数値ではありません
# 偶然。

SUB Main()
    # 負の境界は空のバッファを意味します。
    # バッファが空でない場合、Journal(0) は新しいエントリを読み取ります。

    IF UO.HighJournal() >= 0 THEN
        VAR text = UO.Journal(0)
        UO.Print(text)
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 負の境界は空のバッファを意味します。
- バッファが空でない場合、Journal(0) は新しいエントリを読み取ります。

### 利用可能回線数

```vb
# 利用可能回線数
#
# 利用可能な最大のログ インデックスを返します。
#
# Integer — 行数から空ではないジャーナルの場合は 1、空のジャーナルの場合は -1 を引いた数。 Basic では、インデックス 0 は次のとおりです。
# 最新の行、最大のインデックスが最も古いものになります。これはインデックスの制限であり、数値ではありません
# 偶然。

SUB Main()
    # ジャーナルが空の場合は HighJournal=-1、つまり total=0。 LowJournal は下限を説明するものではなく、
    # 行数。
    # これは、ローカルに保存されている行の総数です。 LineCount は最後の検索を指します。

    VAR total = UO.HighJournal() + 1
    UO.Print('Rows: ' + STR(total))
END SUB
```

**パラメーターと実行の説明:**

- ジャーナルが空の場合は HighJournal=-1、つまり total=0。 LowJournal は行数ではなく、下限を表します。
- これは、ローカルに保存されている行の総数です。 LineCount は最後の検索を指します。

### 境界線の読み取り

```vb
# 境界線の読み取り
#
# 利用可能な最大のログ インデックスを返します。
#
# Integer — 行数から空ではないジャーナルの場合は 1、空のジャーナルの場合は -1 を引いた数。 Basic では、インデックス 0 は次のとおりです。
# 最新の行、最大のインデックスが最も古いものになります。これはインデックスの制限であり、数値ではありません
# 偶然。

SUB Main()
    # index は 1 を減算することなく、直接 Journal に転送されます。
    # インデックスは受信メッセージによって変化する可能性があります。バッファは呼び出し間でフリーズされません。

    VAR index = UO.HighJournal()
    IF index >= 0 THEN
        VAR text = UO.Journal(index)
        UO.Print(text)
    END IF
END SUB
```

**パラメーターと実行の説明:**

- index は 1 を減算することなく、直接 Journal に転送されます。
- インデックスは受信メッセージによって変化する可能性があります。バッファは呼び出し間でフリーズされません。

---

[ru](API-UO-HighJournal) · [en](API-UO-HighJournal-en) · [uk](API-UO-HighJournal-uk) · [de](API-UO-HighJournal-de) · [fr](API-UO-HighJournal-fr) · [it](API-UO-HighJournal-it) · [es](API-UO-HighJournal-es) · [zh-tw](API-UO-HighJournal-zh-tw) · [ja](API-UO-HighJournal-ja) · [ko](API-UO-HighJournal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
