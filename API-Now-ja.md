# Now

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

runtime の経過ミリ秒を読み、短いタイムアウトに使います。このエンジンの Now() は日付を返しません。

## 正確な構文

```text
Now() -> Integer
```

## パラメーター

引数はありません。

## 戻り値

Integer 0..2147483647 ミリ秒。399 ms なら 399。時計の読み値であり、Boolean や日付ではありません。

## 動作

- 引数はなく、引数付き形式もありません。空の括弧は時計を読むだけです。待機、タイマー作成、ゲームへのパケット送信は行いません。
- 起点はこの runtime インスタンスに属します。新しく開始した手続きでは新しい時計になる場合があります。異なる実行の値を比較したり、絶対日時として保存したりしないでください。WAIT やスクリプト停止中も実時間は進みます。
- UO.Timer() は 0.1 秒、Now() はミリ秒、Timer() は Decimal 秒。両方の測定には同じ関数を使います。同名の Visual Basic 関数とは意味が異なります。
- 1 ミリ秒未満の部分は切り捨てます。約 24.85 日で 2147483647 に達し、そのまま飽和して桁あふれしません。
- 測るのは自分の待機時間で、サーバーのスキル／呪文クールダウンや成功確認ではありません。移動やスクリプトのサーバー制限は回避できません。

### 内部関数：呼び出しから結果まで

実際の C# 内部処理です。例の補助関数はすべて定義済みのユーザー関数で、追加の runtime コマンドではありません。

#### 1. Now

floor(max(0, min(2147483647, 経過ミリ秒)))。

Integer 0..2147483647 ミリ秒。399 ms なら 399。時計の読み値であり、Boolean や日付ではありません。

プロジェクトのソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 関数 `Now`.

RealTimeSource のコンストラクターが Stopwatch を開始します。get_SinceStart は PC の日時変更に影響されない単調な経過時間を返します。 `external/InjectionScript/src/InjectionScript/Runtime/RealTimeSource.cs`. 起点はこの runtime インスタンスに属します。新しく開始した手続きでは新しい時計になる場合があります。異なる実行の値を比較したり、絶対日時として保存したりしないでください。WAIT やスクリプト停止中も実時間は進みます。


## 使用例

### 処理時間を測る

```vb
# 処理時間を測る
#
# runtime の経過ミリ秒を読み、短いタイムアウトに使います。このエンジンの Now() は日付を返しません。
#
# Integer 0..2147483647 ミリ秒。399 ms なら 399。時計の読み値であり、Boolean や日付ではありません。

SUB Main()
    # WAIT(250) は 250 ms を要求しますが、実際には長くなる場合があります。2 回の読み値の差を 1000.0 で割ると秒になります。UO.Timer の分解能は 100 ms
    # です。

    VAR started = Now()
    WAIT(250)
    VAR elapsed = Now() - started
    VAR seconds = elapsed / 1000.0
    UO.Print("Elapsed seconds: " + CStr(seconds))
END SUB
```

**パラメーターと実行の説明:**

- WAIT(250) は 250 ms を要求しますが、実際には長くなる場合があります。2 回の読み値の差を 1000.0 で割ると秒になります。UO.Timer の分解能は 100 ms です。

### 要求済みのターゲットカーソルを最大約 3 秒待つ

```vb
# 要求済みのターゲットカーソルを最大約 3 秒待つ
#
# runtime の経過ミリ秒を読み、短いタイムアウトに使います。このエンジンの Now() は日付を返しません。
#
# Integer 0..2147483647 ミリ秒。399 ms なら 399。時計の読み値であり、Boolean や日付ではありません。

SUB Main()
    # 上限 3000 はこの関数の単位です。WAIT(50) は確認の間に実行を譲ります。UO.Targeting
    # はカーソルを確認するだけで、例は詠唱やターゲット選択を行いません。カーソルが出なくてもループは終了します。
    # 追加の上限確認により、Integer 時計が飽和しても待機を終了します。最後のカーソル状態は再度読むため、読み取りの間に変化する可能性があります。

    VAR started = Now()
    WHILE Now() - started < 3000 AND NOT UO.Targeting()
        IF Now() >= 2147483647 THEN
            EXIT WHILE
        END IF
        WAIT(50)
    WEND
    IF UO.Targeting() THEN
        UO.Print("Target cursor available")
    ELSE
        UO.Print("Target wait ended")
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 上限 3000 はこの関数の単位です。WAIT(50) は確認の間に実行を譲ります。UO.Targeting はカーソルを確認するだけで、例は詠唱やターゲット選択を行いません。カーソルが出なくてもループは終了します。
- 追加の上限確認により、Integer 時計が飽和しても待機を終了します。最後のカーソル状態は再度読むため、読み取りの間に変化する可能性があります。

### 再利用できる試行間隔

```vb
# 再利用できる試行間隔
#
# runtime の経過ミリ秒を読み、短いタイムアウトに使います。このエンジンの Now() は日付を返しません。
#
# Integer 0..2147483647 ミリ秒。399 ms なら 399。時計の読み値であり、Boolean や日付ではありません。

# manual-check: clock-interval integer
SUB Main()
    # IntervalPassed(started,current,interval) は Main の下に完全に定義されています。interval=500
    # は半秒です。負の間隔、逆行した時計、Integer 上限では FALSE。間隔の下限ちょうどなら TRUE です。
    # 測るのは自分の待機時間で、サーバーのスキル／呪文クールダウンや成功確認ではありません。移動やスクリプトのサーバー制限は回避できません。

    VAR started = Now()
    WAIT(500)
    VAR ready = IntervalPassed(started, Now(), 500)
    IF ready THEN
        UO.Print("Local retry interval passed")
    END IF
END SUB

FUNCTION IntervalPassed(started, current, interval)
    IF interval < 0 OR current < started THEN
        RETURN FALSE
    END IF
    IF current >= 2147483647 THEN
        RETURN FALSE
    END IF
    RETURN current - started >= interval
END FUNCTION
```

**パラメーターと実行の説明:**

- IntervalPassed(started,current,interval) は Main の下に完全に定義されています。interval=500 は半秒です。負の間隔、逆行した時計、Integer 上限では FALSE。間隔の下限ちょうどなら TRUE です。
- 測るのは自分の待機時間で、サーバーのスキル／呪文クールダウンや成功確認ではありません。移動やスクリプトのサーバー制限は回避できません。

---

[ru](API-Now) · [en](API-Now-en) · [uk](API-Now-uk) · [de](API-Now-de) · [fr](API-Now-fr) · [it](API-Now-it) · [es](API-Now-es) · [zh-tw](API-Now-zh-tw) · [ja](API-Now-ja) · [ko](API-Now-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
