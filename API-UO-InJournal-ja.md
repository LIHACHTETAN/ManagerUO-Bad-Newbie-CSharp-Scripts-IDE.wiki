# UO.InJournal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

ローカル ログでメッセージを検索し、見つかったレコードをそのフィールドとともに保存します。

## 正確な構文

```text
UO.InJournal(Str:Any) -> Any
UO.InJournal(pattern:Any, serial:Any, color:Any) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any, startTime:Any) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any, startTime:Any, endTime:Any) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any, startTime:Any, endTime:Any, newestOnly:Any) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any, startTime:Any, endTime:Any, newestOnly:Any, caseSensitive:Any) -> Integer
UO.InJournal(pattern:String) -> Integer
UO.InJournal(pattern:String, maxLinesOrIgnoreCase:Integer) -> Integer
```

## パラメーター

- `pattern` — 検索された部分文字列または | を介した複数の代替文字列 (例: success|failed)。各選択肢の端にあるスペースは削除され、空の選択肢はスキップされます。これは正規表現ではなくプレーンテキストです。空ではないテンプレートを使用してください。
- `Str` — 検索された部分文字列または | を介した複数の代替文字列 (例: success|failed)。各選択肢の端にあるスペースは削除され、空の選択肢はスキップされます。これは正規表現ではなくプレーンテキストです。空ではないテンプレートを使用してください。
- `maxLinesOrIgnoreCase` — 2 つの引数の形式のみ: -1 - 利用可能なログ全体 (大文字と小文字は区別されません)。 0 - どの行もチェックしません。正の数 - この数の最後の行をチェックしてください。大文字と小文字は区別されます。その他の負の値は 0 に限定されます。
- `serial` — 3 番目以降の引数には拡張形式が含まれます。この形式の 2 番目の引数は、graphic/type ではなく、メッセージ作成者の数値 serial です。 -1 はフィルターを無効にします。 0 は serial=0 を選択します。数値を含む Hex 文字列も数値に変換されます。ここではオブジェクトのエイリアス名は許可されません。
- `color` — 拡張形式の 3 番目の引数は、数値 UO hue です。 -1 または 0xFFFF はフィルターを無効にします。 0 は hue=0 を選択します。これはRGBではありません。
- `startTime` — オプションの開始ラベル Now()、ミリ秒単位の Integer。正の endTime が指定された場合、値 startTime=0 は実行の開始を意味します。両方のマークがないか、正でない場合、時間フィルターはありません。
- `endTime` — オプションの終了ラベル Now()、ミリ秒単位の Integer。不在または 0 - 現在の時刻。正の境界の順序は重要ではありません。未来のラベルは現在の時間に限定されます。
- `newestOnly` — オプションの Boolean、デフォルトは FALSE。 TRUE は、最初の一致後に検索を停止します。 LineCount、次に 0 または 1。 FALSE は一致するすべての行をカウントし、引き続き最新のものを選択します。
- `caseSensitive` — オプションの拡張形式は Boolean、デフォルトは FALSE。 TRUE では大文字と小文字が区別されます。一方、pattern のみのフォームでは、常に大文字と小文字が区別されます。

## 戻り値

Integer - 0 (一致するものがない場合)。それ以外の場合は、最新の一致行の現在のインデックスに 1 を加えたもの (1 が最新のエントリ、2 が前のエントリ)。これは試合数やserialではありません。 result > 0 をチェックしてください。テキストの場合は GetFoundedText() を使用し、数量の場合は LineCount() を使用します。この BASIC API は、インデックスに 1 を加えたものを使用します。ゼロは一致しないことを意味します。

## 動作

- 検索および Journal/GetJournal/LastJournalMessage は、現在のスクリプト内の 1 つのレコードのテキストとフィールドを保存します。新しいメッセージはこれらのフィールドを置き換えません。レコードが制限付きジャーナルから削除された場合、保持されたフィールドは残りますが、LineIndex/GetFoundedTextIndex は -1 を返します。次の検索または読み取りでは、別のエントリが選択されます。検索の失敗、インデックスの無効、およびこのスクリプトによるクリアにより、選択がリセットされます。
- 検索では新しいテキストは必要ありません。現在の InJournal の空のパターンは任意の文字列と一致しますが、ID の代替を指定しません。文字列を確認するには、HighJournal/LowJournal を使用します。
- 2 つの引数形式では、serial ではなく制限/レジスタを指定します。 serialの場合はcolorも送信することが必須です。 1 引数の SetJournalLine は検索範囲を制限できます。
- プライマリディレクトリ: https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. InJournal

ローカル ログでメッセージを検索し、見つかったレコードをそのフィールドとともに保存します。

登録フォーム:
```text
UO.InJournal(pattern:String) -> Integer
UO.InJournal(Str:Any) -> Any
UO.InJournal(pattern:String, maxLinesOrIgnoreCase:Integer) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any, startTime:Any) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any, startTime:Any, endTime:Any) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any, startTime:Any, endTime:Any, newestOnly:Any) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any, startTime:Any, endTime:Any, newestOnly:Any, caseSensitive:Any) -> Integer
```

検索および Journal/GetJournal/LastJournalMessage は、現在のスクリプト内の 1 つのレコードのテキストとフィールドを保存します。新しいメッセージはこれらのフィールドを置き換えません。レコードが制限付きジャーナルから削除された場合、保持されたフィールドは残りますが、LineIndex/GetFoundedTextIndex は -1 を返します。次の検索または読み取りでは、別のエントリが選択されます。検索の失敗、インデックスの無効、およびこのスクリプトによるクリアにより、選択がリセットされます。

テストされたフラグメント C#:
```csharp
public int InJournal(string pattern)
            => InJournalCore(pattern, -1, ignoreCase: false);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `InJournal`.

#### 2. InJournal

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

検索では新しいテキストは必要ありません。現在の InJournal の空のパターンは任意の文字列と一致しますが、ID の代替を指定しません。文字列をチェックするには、HighJournal/LowJournal を使用します。

テストされたフラグメント C#:
```csharp
public int InJournal(string pattern, int maxLinesOrIgnoreCase)
            => InJournalCore(pattern,
                maxLinesOrIgnoreCase == -1 ? -1 : Math.Max(0, maxLinesOrIgnoreCase),
                ignoreCase: maxLinesOrIgnoreCase == -1);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `InJournal`.

#### 3. ExecuteClientApiCompatibility

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

2 つの引数形式では、serial ではなく、制限/レジスタを指定します。 serialの場合はcolorも転送することが必須です。 1 引数の SetJournalLine は検索範囲を制限できます。

テストされたフラグメント C#:
```csharp
case "injournal": return new InjectionValue(InJournal(Text(0)));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 4. Register

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

プライマリディレクトリ: https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  。

検証済みフラグメント C#:
```csharp

            metadata.Add(new NativeSubrutineDefinition("UO.InJournal", (Func<string, int>)InJournal));
            metadata.Add(new NativeSubrutineDefinition("UO.InJournal", (Func<string, int, int>)InJournal));
            // Compact journal search keeps the historical 1/2-argument meanings intact and
            // extends arities 3..7 with real serial/color/time/newest/case filters.
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `Register`.

#### 5. Register

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

プライマリディレクトリ: https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  。

検証済みフラグメント C#:
```csharp
            metadata.Add(new NativeSubrutineDefinition("UO.InJournal", (Func<string, int>)InJournal));
            metadata.Add(new NativeSubrutineDefinition("UO.InJournal", (Func<string, int, int>)InJournal));
            // Compact journal search keeps the historical 1/2-argument meanings intact and
            // extends arities 3..7 with real serial/color/time/newest/case filters.
            for (int arity = 3; arity <= 7; arity++)
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `Register`.

#### 6. Register

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

プライマリディレクトリ: https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  。

検証済みフラグメント C#:
```csharp
                string[] names = { "pattern", "serial", "color", "startTime", "endTime", "newestOnly", "caseSensitive" };
                metadata.Add(new NativeSubrutineDefinition("UO.InJournal", capturedArity,
                    values => new InjectionValue(CompactInJournal(values)),
                    names.Take(capturedArity).ToArray(),
                    CompactRoute("CompactInJournal", names, capturedArity,
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `Register`.

Integer - 0 (一致するものがない場合)。それ以外の場合は、最新の一致行の現在のインデックスに 1 を加えたもの (1 が最新のエントリ、2 が前のエントリ)。これは試合数やserialではありません。 result > 0 をチェックしてください。テキストの場合は GetFoundedText() を使用し、数量の場合は LineCount() を使用します。この BASIC API は、インデックスに 1 を加えたものを使用します。ゼロは一致しないことを意味します。


## 使用例

### 大文字と小文字を区別してメッセージを確認する

```vb
# 大文字と小文字を区別してメッセージを確認する
#
# ローカル ログでメッセージを検索し、見つかったレコードをそのフィールドとともに保存します。
#
# Integer — 0、一致するものがない場合。それ以外の場合は、最新の一致行の現在のインデックスに 1 (1) を加えたもの
# - 最新のエントリ、2 - 前のエントリ）。これは一致数や serial ではありません。チェックする
# result > 0。テキストの場合は GetFoundedText() を使用し、数量の場合は LineCount() を使用します。この中で
# BASIC API インデックスに 1 を加えたものが使用されます。ゼロは一致しないことを意味します。

SUB Main()
    # pattern=You see は部分文字列であり、大文字と小文字が重要です。 found=0は欠席を意味します。
    # テキストは見つかったエントリからコピーされます。新しいメッセージが到着しても、それは置き換えられません。

    VAR found = UO.InJournal('You see')
    IF found > 0 THEN
        VAR text = UO.GetFoundedText()
        UO.Print(text)
    END IF
END SUB
```

**パラメーターと実行の説明:**

- pattern=You see は部分文字列であり、大文字と小文字が重要です。 found=0は欠席を意味します。
- テキストは見つかったエントリからコピーされます。新しいメッセージが到着しても、それは置き換えられません。

### 複数選択では大文字と小文字が区別されません

```vb
# 複数選択では大文字と小文字が区別されません
#
# ローカル ログでメッセージを検索し、見つかったレコードをそのフィールドとともに保存します。
#
# Integer — 0、一致するものがない場合。それ以外の場合は、最新の一致行の現在のインデックスに 1 (1) を加えたもの
# - 最新のエントリ、2 - 前のエントリ）。これは一致数や serial ではありません。チェックする
# result > 0。テキストの場合は GetFoundedText() を使用し、数量の場合は LineCount() を使用します。この中で
# BASIC API インデックスに 1 を加えたものが使用されます。ゼロは一致しないことを意味します。

SUB Main()
    # 2 番目の引数 -1 は行制限を削除し、大文字と小文字の区別を無効にします。
    # outcome=success の場合は 0、failed の場合は 1。これはスピーカーの ID ではなく、代替品の番号です。

    VAR found = UO.InJournal('success|failed', -1)
    IF found > 0 THEN
        VAR outcome = UO.GetFoundedTextID()
        UO.Print('Alternative: ' + STR(outcome))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 2 番目の引数 -1 は行制限を削除し、大文字と小文字の区別を無効にします。
- outcome=success の場合は 0、failed の場合は 1。これはスピーカーの ID ではなく、代替品の番号です。

### 最後の20行だけをチェックしてください

```vb
# 最後の20行だけをチェックしてください
#
# ローカル ログでメッセージを検索し、見つかったレコードをそのフィールドとともに保存します。
#
# Integer — 0、一致するものがない場合。それ以外の場合は、最新の一致行の現在のインデックスに 1 (1) を加えたもの
# - 最新のエントリ、2 - 前のエントリ）。これは一致数や serial ではありません。チェックする
# result > 0。テキストの場合は GetFoundedText() を使用し、数量の場合は LineCount() を使用します。この中で
# BASIC API インデックスに 1 を加えたものが使用されます。ゼロは一致しないことを意味します。

SUB Main()
    # 20 - チェックする最大行数。大文字と小文字が重要です。 matches - 該当する行の数
    # チェックされたエリア。
    # found には、matches ではなく、ポジションに 1 を加えたものが含まれます。診断テキストを記録することもできます。
    # マガジンを補充します。

    VAR found = UO.InJournal('bank', 20)
    VAR matches = UO.LineCount()
    UO.Print('Matches: ' + STR(matches))
END SUB
```

**パラメーターと実行の説明:**

- 20 - チェックする最大行数。大文字と小文字が重要です。 matches は、チェックされた領域内の一致する行の数です。
- found には、matches ではなく、ポジションに 1 を加えたものが含まれます。診断テキストを書き込むと、ログが追加される場合もあります。

### すべての詳細オプション

```vb
# すべての詳細オプション
#
# ローカル ログでメッセージを検索し、見つかったレコードをそのフィールドとともに保存します。
#
# Integer — 0、一致するものがない場合。それ以外の場合は、最新の一致行の現在のインデックスに 1 (1) を加えたもの
# - 最新のエントリ、2 - 前のエントリ）。これは一致数や serial ではありません。チェックする
# result > 0。テキストの場合は GetFoundedText() を使用し、数量の場合は LineCount() を使用します。この中で
# BASIC API インデックスに 1 を加えたものが使用されます。ゼロは一致しないことを意味します。

SUB Main()
    # serial=0x00001234 - 著者の例、color=0x0044 - hue。実際の値に置き換えます。
    # started/endTime - ミリ秒マーク。
    # TRUE は最初の行で検索を停止します。 FALSE は大文字と小文字を区別しません。 350 ミリ秒待機中
    # 別に、InJournal 自身は待ちません。

    VAR started = Now()
    UO.Wait(350)
    VAR found = UO.InJournal('hello', 0x00001234, 0x0044, started, Now(), TRUE, FALSE)
    IF found > 0 THEN
        UO.Print(UO.GetFoundedText())
    END IF
END SUB
```

**パラメーターと実行の説明:**

- serial=0x00001234 - 著者の例、color=0x0044 - hue。実際の値に置き換えます。 started/endTime - ミリ秒マーク。
- TRUE は最初の行で検索を停止します。 FALSE は大文字と小文字を区別しません。 350 は個別に ms 待機しますが、InJournal はそれ自体を待機しません。

### 時間のみでフィルターをかける

```vb
# 時間のみでフィルターをかける
#
# ローカル ログでメッセージを検索し、見つかったレコードをそのフィールドとともに保存します。
#
# Integer — 0、一致するものがない場合。それ以外の場合は、最新の一致行の現在のインデックスに 1 (1) を加えたもの
# - 最新のエントリ、2 - 前のエントリ）。これは一致数や serial ではありません。チェックする
# result > 0。テキストの場合は GetFoundedText() を使用し、数量の場合は LineCount() を使用します。この中で
# BASIC API インデックスに 1 を加えたものが使用されます。ゼロは一致しないことを意味します。

SUB Main()
    # serial=-1 および color=-1 は両方のフィルターを無効にします。 2 つのマーカーが時間を制限します。
    # newestOnly および caseSensitive は省略されます: FALSE および FALSE。一致しない場合は、0 が返されます。

    VAR started = Now()
    UO.Wait(100)
    VAR found = UO.InJournal('notice', -1, -1, started, Now())
    IF found = 0 THEN
        UO.Print('No matching message')
    END IF
END SUB
```

**パラメーターと実行の説明:**

- serial=-1 および color=-1 は両方のフィルターを無効にします。 2 つのマーカーが時間を制限します。
- newestOnly および caseSensitive は省略されます: FALSE および FALSE。一致しない場合は、0 が返されます。

---

[ru](API-UO-InJournal) · [en](API-UO-InJournal-en) · [uk](API-UO-InJournal-uk) · [de](API-UO-InJournal-de) · [fr](API-UO-InJournal-fr) · [it](API-UO-InJournal-it) · [es](API-UO-InJournal-es) · [zh-tw](API-UO-InJournal-zh-tw) · [ja](API-UO-InJournal-ja) · [ko](API-UO-InJournal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
