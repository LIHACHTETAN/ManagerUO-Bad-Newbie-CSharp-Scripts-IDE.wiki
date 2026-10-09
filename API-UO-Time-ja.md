# UO.Time

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

PC のローカル時刻を HHMMSS として読みます。時間帯の選択用で、経過時間の計測用ではありません。

## 正確な構文

```text
UO.Time() -> Integer
```

## パラメーター

引数はありません。

## 戻り値

Integer HHMMSS、0..235959 で有効な分・秒を持ちます。07:29:35 -> 72935、午前零時 -> 0。ゼロも有効な時刻で、エラーや FALSE フラグではありません。

## 動作

- 引数はなく、引数付き形式もありません。空の括弧は時計を読むだけです。待機、タイマー作成、ゲームへのパケット送信は行いません。
- RealTimeSource.Now は DateTime.Now、つまり PC のローカル日時を読みます。UTC、シャード時刻、ゲーム内時刻ではありません。タイムゾーン、夏時間、手動変更が影響し、各呼び出しは別の瞬間を取得します。
- 先頭ゼロやミリ秒は含みません。13:00:00 から 12:59:59 を数値で引くと 4041 ですが、経過は 1 秒です。午前零時にゼロへ戻ります。
- 待機時間の計測で暦の数値を引き算しないでください。同じ実行の Timer() を 2 回読みます。暦の時計は逆行する場合があります。

### 内部関数：呼び出しから結果まで

実際の C# 内部処理です。例の補助関数はすべて定義済みのユーザー関数で、追加の runtime コマンドではありません。

#### 1. Time

Time は timeSource.Now を一度読み、Hour * 10000 + Minute * 100 + Second を計算します。

Integer HHMMSS、0..235959 で有効な分・秒を持ちます。07:29:35 -> 72935、午前零時 -> 0。ゼロも有効な時刻で、エラーや FALSE フラグではありません。

プロジェクトのソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 関数 `Time`.

RealTimeSource.Now は DateTime.Now、つまり PC のローカル日時を読みます。UTC、シャード時刻、ゲーム内時刻ではありません。タイムゾーン、夏時間、手動変更が影響し、各呼び出しは別の瞬間を取得します。 `external/InjectionScript/src/InjectionScript/Runtime/RealTimeSource.cs`. 先頭ゼロやミリ秒は含みません。13:00:00 から 12:59:59 を数値で引くと 4041 ですが、経過は 1 秒です。午前零時にゼロへ戻ります。


## 使用例

### 時・分・秒を表示する

```vb
# 時・分・秒を表示する
#
# PC のローカル時刻を HHMMSS として読みます。時間帯の選択用で、経過時間の計測用ではありません。
#
# Integer HHMMSS、0..235959 で有効な分・秒を持ちます。07:29:35 -> 72935、午前零時 -> 0。ゼロも有効な時刻で、エラーや FALSE
# フラグではありません。

SUB Main()
    # stamp は一度読みます。Int(stamp/10000) は時、Int(stamp/100) MOD 100 は分、MOD 100 は秒です。この単純な表示はゼロ埋めしません。

    VAR stamp = UO.Time()
    VAR hour = Int(stamp / 10000)
    VAR minute = Int(stamp / 100) MOD 100
    VAR second = stamp MOD 100
    UO.Print(CStr(hour) + ":" + CStr(minute) + ":" + CStr(second))
END SUB
```

**パラメーターと実行の説明:**

- stamp は一度読みます。Int(stamp/10000) は時、Int(stamp/100) MOD 100 は分、MOD 100 は秒です。この単純な表示はゼロ埋めしません。

### 夕方の時間帯だけ許可する

```vb
# 夕方の時間帯だけ許可する
#
# PC のローカル時刻を HHMMSS として読みます。時間帯の選択用で、経過時間の計測用ではありません。
#
# Integer HHMMSS、0..235959 で有効な分・秒を持ちます。07:29:35 -> 72935、午前零時 -> 0。ゼロも有効な時刻で、エラーや FALSE
# フラグではありません。

SUB Main()
    # 180000 は 18:00:00 を含み、220000 は 22:00:00 を含みません。一度の読み取りで Main の続行を決めるだけで、予定登録や自動開始はしません。

    VAR stamp = UO.Time()
    IF stamp >= 180000 AND stamp < 220000 THEN
        UO.Print("Evening batch permitted by local schedule")
    ELSE
        UO.Print("Outside the local schedule")
        RETURN
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 180000 は 18:00:00 を含み、220000 は 22:00:00 を含みません。一度の読み取りで Main の続行を決めるだけで、予定登録や自動開始はしません。

### 午前零時をまたぐ時間帯を扱う

```vb
# 午前零時をまたぐ時間帯を扱う
#
# PC のローカル時刻を HHMMSS として読みます。時間帯の選択用で、経過時間の計測用ではありません。
#
# Integer HHMMSS、0..235959 で有効な分・秒を持ちます。07:29:35 -> 72935、午前零時 -> 0。ゼロも有効な時刻で、エラーや FALSE
# フラグではありません。

# manual-check: calendar-window
SUB Main()
    # ClockInWindow(stamp,first,last) には有効な HHMMSS を渡します。230000..20000 は 23:00 を含み 02:00
    # を含まない時間帯で、OR が午前零時を処理します。同じ境界は空の時間帯です。静穏時間には Main を終了し、補助関数の定義もすべて含みます。

    IF ClockInWindow(UO.Time(), 230000, 20000) THEN
        UO.Print("Local quiet period; do not start a new batch")
        RETURN
    END IF
    UO.Print("Outside the local quiet period")
END SUB

FUNCTION ClockInWindow(stamp, first, last)
    IF first = last THEN
        RETURN FALSE
    END IF
    IF first < last THEN
        RETURN stamp >= first AND stamp < last
    END IF
    RETURN stamp >= first OR stamp < last
END FUNCTION
```

**パラメーターと実行の説明:**

- ClockInWindow(stamp,first,last) には有効な HHMMSS を渡します。230000..20000 は 23:00 を含み 02:00 を含まない時間帯で、OR が午前零時を処理します。同じ境界は空の時間帯です。静穏時間には Main を終了し、補助関数の定義もすべて含みます。

---

[ru](API-UO-Time) · [en](API-UO-Time-en) · [uk](API-UO-Time-uk) · [de](API-UO-Time-de) · [fr](API-UO-Time-fr) · [it](API-UO-Time-it) · [es](API-UO-Time-es) · [zh-tw](API-UO-Time-zh-tw) · [ja](API-UO-Time-ja) · [ko](API-UO-Time-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
