# Timer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

runtime の経過秒数を小数部も含めて読みます。所要時間の計測や待機時間の制限に使います。

## 正確な構文

```text
Timer() -> Decimal
```

## パラメーター

引数はありません。

## 戻り値

Decimal 秒数。399 ms なら約 0.399。Integer、Boolean、日付、午前零時からの秒数ではありません。

## 動作

- 引数はなく、引数付き形式もありません。空の括弧は時計を読むだけです。待機、タイマー作成、ゲームへのパケット送信は行いません。
- 起点はこの runtime インスタンスに属します。新しく開始した手続きでは新しい時計になる場合があります。異なる実行の値を比較したり、絶対日時として保存したりしないでください。WAIT やスクリプト停止中も実時間は進みます。
- UO.Timer() は 0.1 秒、Now() はミリ秒、Timer() は Decimal 秒。両方の測定には同じ関数を使います。同名の Visual Basic 関数とは意味が異なります。
- Int32 の飽和上限はありません。精度は単調増加ストップウォッチと浮動小数点表現に依存し、スケジューラーの精度を保証しません。
- 測るのは自分の待機時間で、サーバーのスキル／呪文クールダウンや成功確認ではありません。移動やスクリプトのサーバー制限は回避できません。

### 内部関数：呼び出しから結果まで

実際の C# 内部処理です。例の補助関数はすべて定義済みのユーザー関数で、追加の runtime コマンドではありません。

#### 1. Register

Register は Timer を timeSource.SinceStart.TotalSeconds に結び付け、Decimal を返します。

Decimal 秒数。399 ms なら約 0.399。Integer、Boolean、日付、午前零時からの秒数ではありません。

プロジェクトのソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 関数 `Register`.

RealTimeSource のコンストラクターが Stopwatch を開始します。get_SinceStart は PC の日時変更に影響されない単調な経過時間を返します。 `external/InjectionScript/src/InjectionScript/Runtime/RealTimeSource.cs`. 起点はこの runtime インスタンスに属します。新しく開始した手続きでは新しい時計になる場合があります。異なる実行の値を比較したり、絶対日時として保存したりしないでください。WAIT やスクリプト停止中も実時間は進みます。


## 使用例

### 処理時間を測る

```vb
# 処理時間を測る
#
# runtime の経過秒数を小数部も含めて読みます。所要時間の計測や待機時間の制限に使います。
#
# Decimal 秒数。399 ms なら約 0.399。Integer、Boolean、日付、午前零時からの秒数ではありません。

SUB Main()
    # WAIT(250) は 250 ms を要求しますが、実際には長くなる場合があります。2 回の読み値の差を 1.0 で割ると秒になります。UO.Timer の分解能は 100 ms です。

    VAR started = Timer()
    WAIT(250)
    VAR elapsed = Timer() - started
    VAR seconds = elapsed / 1.0
    UO.Print("Elapsed seconds: " + CStr(seconds))
END SUB
```

**パラメーターと実行の説明:**

- WAIT(250) は 250 ms を要求しますが、実際には長くなる場合があります。2 回の読み値の差を 1.0 で割ると秒になります。UO.Timer の分解能は 100 ms です。

### 要求済みのターゲットカーソルを最大約 3 秒待つ

```vb
# 要求済みのターゲットカーソルを最大約 3 秒待つ
#
# runtime の経過秒数を小数部も含めて読みます。所要時間の計測や待機時間の制限に使います。
#
# Decimal 秒数。399 ms なら約 0.399。Integer、Boolean、日付、午前零時からの秒数ではありません。

SUB Main()
    # 上限 3.0 はこの関数の単位です。WAIT(50) は確認の間に実行を譲ります。UO.Targeting
    # はカーソルを確認するだけで、例は詠唱やターゲット選択を行いません。カーソルが出なくてもループは終了します。
    # ポーリングと実行待ちで期限を超える場合があります。最後にカーソル状態を読み直します。

    VAR started = Timer()
    WHILE Timer() - started < 3.0 AND NOT UO.Targeting()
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

- 上限 3.0 はこの関数の単位です。WAIT(50) は確認の間に実行を譲ります。UO.Targeting はカーソルを確認するだけで、例は詠唱やターゲット選択を行いません。カーソルが出なくてもループは終了します。
- ポーリングと実行待ちで期限を超える場合があります。最後にカーソル状態を読み直します。

### 再利用できる試行間隔

```vb
# 再利用できる試行間隔
#
# runtime の経過秒数を小数部も含めて読みます。所要時間の計測や待機時間の制限に使います。
#
# Decimal 秒数。399 ms なら約 0.399。Integer、Boolean、日付、午前零時からの秒数ではありません。

# manual-check: clock-interval decimal
SUB Main()
    # IntervalPassed(started,current,interval) は Main の下に完全に定義されています。interval=0.5
    # は半秒です。負の間隔、逆行した時計、Integer 上限では FALSE。間隔の下限ちょうどなら TRUE です。
    # 測るのは自分の待機時間で、サーバーのスキル／呪文クールダウンや成功確認ではありません。移動やスクリプトのサーバー制限は回避できません。

    VAR started = Timer()
    WAIT(500)
    VAR ready = IntervalPassed(started, Timer(), 0.5)
    IF ready THEN
        UO.Print("Local retry interval passed")
    END IF
END SUB

FUNCTION IntervalPassed(started, current, interval)
    IF interval < 0 OR current < started THEN
        RETURN FALSE
    END IF
    RETURN current - started >= interval
END FUNCTION
```

**パラメーターと実行の説明:**

- IntervalPassed(started,current,interval) は Main の下に完全に定義されています。interval=0.5 は半秒です。負の間隔、逆行した時計、Integer 上限では FALSE。間隔の下限ちょうどなら TRUE です。
- 測るのは自分の待機時間で、サーバーのスキル／呪文クールダウンや成功確認ではありません。移動やスクリプトのサーバー制限は回避できません。

---

[ru](API-Timer) · [en](API-Timer-en) · [uk](API-Timer-uk) · [de](API-Timer-de) · [fr](API-Timer-fr) · [it](API-Timer-it) · [es](API-Timer-es) · [zh-tw](API-Timer-zh-tw) · [ja](API-Timer-ja) · [ko](API-Timer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
