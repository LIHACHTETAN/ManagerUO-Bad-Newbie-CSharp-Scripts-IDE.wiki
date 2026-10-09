# UO.InJournalBetweenTimes

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

2 つの実行タイムスタンプ間の文字列を検索し、一致する最新のエントリを保存します。

## 正確な構文

```text
UO.InJournalBetweenTimes(pattern:String, startTime:Integer) -> Integer
UO.InJournalBetweenTimes(pattern:String, startTime:Integer, endTime:Integer) -> Integer
UO.InJournalBetweenTimes(pattern:String, startTime:Integer, endTime:Integer, limit:Integer) -> Integer
UO.InJournalBetweenTimes(text:Any, startTime:Any) -> Any
UO.InJournalBetweenTimes(text:Any, startTime:Any, endTime:Any) -> Any
UO.InJournalBetweenTimes(text:Any, startTime:Any, endTime:Any, maxLinesOrIgnoreCase:Any) -> Any
```

## パラメーター

- `pattern` — 検索された部分文字列または | を介した複数の代替文字列 (例: success|failed)。各選択肢の端にあるスペースは削除され、空の選択肢はスキップされます。これは正規表現ではなくプレーンテキストです。空ではないテンプレートを使用してください。
- `text` — 検索された部分文字列または | を介した複数の代替文字列 (例: success|failed)。各選択肢の端にあるスペースは削除され、空の選択肢はスキップされます。これは正規表現ではなくプレーンテキストです。空ではないテンプレートを使用してください。
- `startTime` — 必須ラベル Now(): runtime の開始から Integer ミリ秒。 0 - 実行の開始。これはレコードの経過時間や小数部分の日付 LineTime ではありません。
- `endTime` — オプションの終了ラベル Now()。省略または正でない場合は、現在の時間が使用されます。正の境界は逆の順序で伝達できます。将来の境界は現在時刻に限定されます。
- `limit` — オプションの 4 番目の引数: -1 - 制限なし、大文字と小文字は区別されません。正の数 — 間隔内の最大行数 (大文字と小文字は区別されます)。 0 および -1 を除く負の値 - 行をチェックしません。
- `maxLinesOrIgnoreCase` — 互換性登録における limit の 4 番目の引数の別名は次のとおりです。 -1 は制限と大文字小文字の区別を無効にし、それ以外の場合は非負の行制限を無効にします。

## 戻り値

Integer - 0 (一致するものがない場合)。それ以外の場合は、最新の一致行の現在のインデックスに 1 を加えたもの (1 が最新のエントリ、2 が前のエントリ)。これは試合数やserialではありません。 result > 0 をチェックしてください。テキストの場合は GetFoundedText() を使用し、数量の場合は LineCount() を使用します。この BASIC API は、インデックスに 1 を加えたものを使用します。ゼロは一致しないことを意味します。

## 動作

- 検索および Journal/GetJournal/LastJournalMessage は、現在のスクリプト内の 1 つのレコードのテキストとフィールドを保存します。新しいメッセージはこれらのフィールドを置き換えません。レコードが制限付きジャーナルから削除された場合、保持されたフィールドは残りますが、LineIndex/GetFoundedTextIndex は -1 を返します。次の検索または読み取りでは、別のエントリが選択されます。検索の失敗、インデックスの無効、およびこのスクリプトによるクリアにより、選択がリセットされます。
- 2 つまたは 3 つの引数を持つフォームでは大文字と小文字が区別されます。枠線が含まれています。間隔を計算してもスクリプトは一時停止しません。
- ここでは、ラベル全体を Now() に渡します。 LineTime は別のユニットを返します。プライマリディレクトリ: 

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. InJournalBetweenTimes

2 つの実行タイムスタンプ間の文字列を検索し、一致する最新のエントリを保存します。

登録フォーム:
```text
UO.InJournalBetweenTimes(pattern:String, startTime:Integer) -> Integer
UO.InJournalBetweenTimes(text:Any, startTime:Any) -> Any
UO.InJournalBetweenTimes(pattern:String, startTime:Integer, endTime:Integer) -> Integer
UO.InJournalBetweenTimes(text:Any, startTime:Any, endTime:Any) -> Any
UO.InJournalBetweenTimes(pattern:String, startTime:Integer, endTime:Integer, limit:Integer) -> Integer
UO.InJournalBetweenTimes(text:Any, startTime:Any, endTime:Any, maxLinesOrIgnoreCase:Any) -> Any
```

検索および Journal/GetJournal/LastJournalMessage は、現在のスクリプト内の 1 つのレコードのテキストとフィールドを保存します。新しいメッセージはこれらのフィールドを置き換えません。レコードが制限付きジャーナルから削除された場合、保持されたフィールドは残りますが、LineIndex/GetFoundedTextIndex は -1 を返します。次の検索または読み取りでは、別のエントリが選択されます。検索の失敗、インデックスの無効、およびこのスクリプトによるクリアにより、選択がリセットされます。

テストされたフラグメント C#:
```csharp
public int InJournalBetweenTimes(string pattern, int startTime)
            => InJournalBetweenTimesCore(pattern, startTime, CurrentJournalTime(), -1, ignoreCase: false);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `InJournalBetweenTimes`.

#### 2. InJournalBetweenTimes

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

2 つまたは 3 つの引数を持つフォームでは大文字と小文字が区別されます。枠線が含まれています。間隔を計算してもスクリプトは一時停止しません。

テストされたフラグメント C#:
```csharp
public int InJournalBetweenTimes(string pattern, int startTime, int endTime)
            => InJournalBetweenTimesCore(pattern, startTime, endTime, -1, ignoreCase: false);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `InJournalBetweenTimes`.

#### 3. InJournalBetweenTimes

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

ここでは、ラベル全体を Now() に渡します。 LineTime は別のユニットを返します。プライマリディレクトリ: 

テストされたフラグメント C#:
```csharp
public int InJournalBetweenTimes(string pattern, int startTime, int endTime, int limit)
            => InJournalBetweenTimesCore(pattern, startTime, endTime,
                limit == -1 ? -1 : Math.Max(0, limit), ignoreCase: limit == -1);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `InJournalBetweenTimes`.

#### 4. ExecuteClientApiCompatibility

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

ここでは、ラベル全体を Now() に渡します。 LineTime は別のユニットを返します。プライマリディレクトリ: 

テストされたフラグメント C#:
```csharp
case "injournalbetweentimes":
                    if (arguments.Length > 3)
                        return new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1), Arg(2), Arg(3)));
                    if (arguments.Length > 2)
                        return new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1), Arg(2)));
                    return new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1)));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

Integer - 0 (一致するものがない場合)。それ以外の場合は、最新の一致行の現在のインデックスに 1 を加えたもの (1 が最新のエントリ、2 が前のエントリ)。これは試合数やserialではありません。 result > 0 をチェックしてください。テキストの場合は GetFoundedText() を使用し、数量の場合は LineCount() を使用します。この BASIC API は、インデックスに 1 を加えたものを使用します。ゼロは一致しないことを意味します。


## 使用例

### アクション後のメッセージを確認する

```vb
# アクション後のメッセージを確認する
#
# 2 つの実行タイムスタンプ間の文字列を検索し、一致する最新のエントリを保存します。
#
# Integer — 0、一致するものがない場合。それ以外の場合は、最新の一致行の現在のインデックスに 1 (1) を加えたもの
# - 最新のエントリ、2 - 前のエントリ）。これは一致数や serial ではありません。チェックする
# result > 0。テキストの場合は GetFoundedText() を使用し、数量の場合は LineCount() を使用します。この中で
# BASIC API インデックスに 1 を加えたものが使用されます。ゼロは一致しないことを意味します。

SUB Main()
    # started は UseSkill まで保存されます。 endTime 省略 - 現在の時刻まで。 hidden - 例
    # サーバーテキスト。
    # 大文字と小文字が考慮されます。メッセージは現在のステータスを証明するものではありません。 UO.Hidden() は状態を読み取ります
    # キャラクター。

    VAR started = Now()
    UO.UseSkill('Hiding')
    UO.Wait(500)
    IF UO.InJournalBetweenTimes('hidden', started) > 0 THEN
        UO.Print(UO.GetFoundedText())
    END IF
END SUB
```

**パラメーターと実行の説明:**

- started は UseSkill まで保存されます。 endTime 省略 - 現在の時刻まで。 hidden はサーバー テキストの例です。
- 大文字と小文字が考慮されます。メッセージは現在のステータスを証明するものではありません。 UO.Hidden() はキャラクターの状態を読み取ります。

### 開始から一定間隔

```vb
# 開始から一定間隔
#
# 2 つの実行タイムスタンプ間の文字列を検索し、一致する最新のエントリを保存します。
#
# Integer — 0、一致するものがない場合。それ以外の場合は、最新の一致行の現在のインデックスに 1 (1) を加えたもの
# - 最新のエントリ、2 - 前のエントリ）。これは一致数や serial ではありません。チェックする
# result > 0。テキストの場合は GetFoundedText() を使用し、数量の場合は LineCount() を使用します。この中で
# BASIC API インデックスに 1 を加えたものが使用されます。ゼロは一致しないことを意味します。

SUB Main()
    # startTime=0 — 実行の開始。 ended は、ミリ秒単位で保存された終了ラベルです。
    # ended 以降の新しいメッセージは含まれません。 runtime発売前の古いエントリーも公開中
    # 間隔。

    VAR ended = Now()
    VAR found = UO.InJournalBetweenTimes('notice', 0, ended)
    UO.Print('Search result: ' + STR(found))
END SUB
```

**パラメーターと実行の説明:**

- startTime=0 — 実行の開始。 ended は、ミリ秒単位で保存された終了ラベルです。
- ended 以降の新しいメッセージは含まれません。 runtime発売以前の古い記録も区間外となります。

### 間隔と大文字小文字を区別しない代替案

```vb
# 間隔と大文字小文字を区別しない代替案
#
# 2 つの実行タイムスタンプ間の文字列を検索し、一致する最新のエントリを保存します。
#
# Integer — 0、一致するものがない場合。それ以外の場合は、最新の一致行の現在のインデックスに 1 (1) を加えたもの
# - 最新のエントリ、2 - 前のエントリ）。これは一致数や serial ではありません。チェックする
# result > 0。テキストの場合は GetFoundedText() を使用し、数量の場合は LineCount() を使用します。この中で
# BASIC API インデックスに 1 を加えたものが使用されます。ゼロは一致しないことを意味します。

SUB Main()
    # 最後の -1 は行制限を削除し、大文字と小文字を区別します。 3 番目の引数は終了ラベルです。
    # 遅れではありません。
    # 結果 ID: success の場合は 0、failed の場合は 1。 found > 0 の確認が必要です。

    VAR started = Now()
    UO.Wait(350)
    VAR found = UO.InJournalBetweenTimes('success|failed', started, Now(), -1)
    IF found > 0 THEN
        UO.Print(STR(UO.GetFoundedTextID()))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 最後の -1 は行制限を削除し、大文字と小文字を区別します。 3 番目の引数は終了ラベルであり、遅延ではありません。
- 結果 ID: success の場合は 0、failed の場合は 1。 found > 0 の確認が必要です。

---

[ru](API-UO-InJournalBetweenTimes) · [en](API-UO-InJournalBetweenTimes-en) · [uk](API-UO-InJournalBetweenTimes-uk) · [de](API-UO-InJournalBetweenTimes-de) · [fr](API-UO-InJournalBetweenTimes-fr) · [it](API-UO-InJournalBetweenTimes-it) · [es](API-UO-InJournalBetweenTimes-es) · [zh-tw](API-UO-InJournalBetweenTimes-zh-tw) · [ja](API-UO-InJournalBetweenTimes-ja) · [ko](API-UO-InJournalBetweenTimes-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
