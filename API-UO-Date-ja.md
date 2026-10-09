# UO.Date

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

PC のローカル日付を YYMMDD として読み、日別作業名や日付変更の検出に使います。

## 正確な構文

```text
UO.Date() -> Integer
```

## パラメーター

引数はありません。

## 戻り値

Integer YYMMDD。2026-09-30 -> 260930。区切りや先頭ゼロは保持しません。経過時間、Unix 時刻、TRUE/FALSE ではありません。

## 動作

- 引数はなく、引数付き形式もありません。空の括弧は時計を読むだけです。待機、タイマー作成、ゲームへのパケット送信は行いません。
- RealTimeSource.Now は DateTime.Now、つまり PC のローカル日時を読みます。UTC、シャード時刻、ゲーム内時刻ではありません。タイムゾーン、夏時間、手動変更が影響し、各呼び出しは別の瞬間を取得します。
- 年は末尾 2 桁だけです。2000-01-01 と 2100-01-01 は両方 101 となり、世紀を区別できません。別々の Date と Time 呼び出しが午前零時をまたぐ場合があります。
- 待機時間の計測で暦の数値を引き算しないでください。同じ実行の Timer() を 2 回読みます。暦の時計は逆行する場合があります。

### 内部関数：呼び出しから結果まで

実際の C# 内部処理です。例の補助関数はすべて定義済みのユーザー関数で、追加の runtime コマンドではありません。

#### 1. Date

Date は timeSource.Now を一度読み、(Year % 100) * 10000 + Month * 100 + Day を計算します。

Integer YYMMDD。2026-09-30 -> 260930。区切りや先頭ゼロは保持しません。経過時間、Unix 時刻、TRUE/FALSE ではありません。

プロジェクトのソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 関数 `Date`.

RealTimeSource.Now は DateTime.Now、つまり PC のローカル日時を読みます。UTC、シャード時刻、ゲーム内時刻ではありません。タイムゾーン、夏時間、手動変更が影響し、各呼び出しは別の瞬間を取得します。 `external/InjectionScript/src/InjectionScript/Runtime/RealTimeSource.cs`. 年は末尾 2 桁だけです。2000-01-01 と 2100-01-01 は両方 101 となり、世紀を区別できません。別々の Date と Time 呼び出しが午前零時をまたぐ場合があります。


## 使用例

### 日別の採集作業に名前を付ける

```vb
# 日別の採集作業に名前を付ける
#
# PC のローカル日付を YYMMDD として読み、日別作業名や日付変更の検出に使います。
#
# Integer YYMMDD。2026-09-30 -> 260930。区切りや先頭ゼロは保持しません。経過時間、Unix 時刻、TRUE/FALSE ではありません。

SUB Main()
    # 引数なしの結果を一度保存します。sessionLabel は harvest-260930 のような文字列です。Print は名前を表示するだけで、ファイル作成や採集を始めません。

    VAR dateStamp = UO.Date()
    VAR sessionLabel = "harvest-" + CStr(dateStamp)
    UO.Print(sessionLabel)
END SUB
```

**パラメーターと実行の説明:**

- 引数なしの結果を一度保存します。sessionLabel は harvest-260930 のような文字列です。Print は名前を表示するだけで、ファイル作成や採集を始めません。

### ローカル日付が変わったら終了する

```vb
# ローカル日付が変わったら終了する
#
# PC のローカル日付を YYMMDD として読み、日別作業名や日付変更の検出に使います。
#
# Integer YYMMDD。2026-09-30 -> 260930。区切りや先頭ゼロは保持しません。経過時間、Unix 時刻、TRUE/FALSE ではありません。

SUB Main()
    # originalDate は開始日の記録です。Timer は観測を 60 秒に制限し、WAIT(1000) で約 1 秒ごとに確認します。変化で Main
    # を終了します。午前零時を無限に待たず、サーバーの日付変更とも断定しません。

    VAR originalDate = UO.Date()
    VAR started = Timer()
    WHILE Timer() - started < 60.0
        IF UO.Date() <> originalDate THEN
            UO.Print("Local date changed; end this batch")
            RETURN
        END IF
        WAIT(1000)
    WEND
    UO.Print("No date change observed within one minute")
END SUB
```

**パラメーターと実行の説明:**

- originalDate は開始日の記録です。Timer は観測を 60 秒に制限し、WAIT(1000) で約 1 秒ごとに確認します。変化で Main を終了します。午前零時を無限に待たず、サーバーの日付変更とも断定しません。

### 年・月・日を取り出す

```vb
# 年・月・日を取り出す
#
# PC のローカル日付を YYMMDD として読み、日別作業名や日付変更の検出に使います。
#
# Integer YYMMDD。2026-09-30 -> 260930。区切りや先頭ゼロは保持しません。経過時間、Unix 時刻、TRUE/FALSE ではありません。

# manual-check: calendar-date
SUB Main()
    # MonthPart(stamp) は完全に記載されています。切り下げ除算と MOD 100 で月を取り出し、day は末尾 2 桁、shortYear は省略した年です。260930 なら
    # 26、9、30 になります。

    VAR stamp = UO.Date()
    VAR month = MonthPart(stamp)
    VAR day = stamp MOD 100
    VAR shortYear = Int(stamp / 10000)
    UO.Print(CStr(shortYear) + "/" + CStr(month) + "/" + CStr(day))
END SUB

FUNCTION MonthPart(stamp)
    RETURN Int(stamp / 100) MOD 100
END FUNCTION
```

**パラメーターと実行の説明:**

- MonthPart(stamp) は完全に記載されています。切り下げ除算と MOD 100 で月を取り出し、day は末尾 2 桁、shortYear は省略した年です。260930 なら 26、9、30 になります。

---

[ru](API-UO-Date) · [en](API-UO-Date-en) · [uk](API-UO-Date-uk) · [de](API-UO-Date-de) · [fr](API-UO-Date-fr) · [it](API-UO-Date-it) · [es](API-UO-Date-es) · [zh-tw](API-UO-Date-zh-tw) · [ja](API-UO-Date-ja) · [ko](API-UO-Date-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
