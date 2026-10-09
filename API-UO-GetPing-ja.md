# UO.GetPing

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

ゲームサーバーの応答遅延を読みます。引数なしは最新の測定値、タイムアウト付きは新しい応答を要求します。

## 正確な構文

```text
UO.GetPing() -> Integer
UO.GetPing(timeout:Any) -> Integer
```

## パラメーター

- `timeout` — timeout / timeoutMS：一回の試行の待機ミリ秒数。Integer に変換し最小値は 0。0 でも要求を送る場合がありますが待機しません。無限待機ではありません。

## 戻り値

Integer、ミリ秒。>= 0 は測定値で、0 ミリ秒も有効です。-1 は利用不可。時間指定時は要求不能または応答期限切れです。Boolean ではなく、0 は失敗、-1 は成功という意味ではありません。

## 動作

- GetPing() は送信せず、最新 ServerPing を直ちに読みます。古い値では現在の正常な接続を証明できません。サーバー echo であり、表示用の平滑値/TCP 代替値や ICMP Ping(host) ではありません。GetPing(timeout) は新しい応答を待ち、最新サーバー測定値を読みます。
- 待機は呼び出し元スクリプトを遅延させるだけで、ゲーム動作の成功確認ではありません。再接続や通信設定変更はしません。サーバーは echo を無視する場合があり、失敗だけで切断と断定できません。時間はスケジューリングにも依存します。毎フレーム実行せず、スクリプト停止で待機を中断できます。
- [UO.GetPing](API-UO-GetPing-ja) · [UO.CheckLag](API-UO-CheckLag-ja) · [UO.IsOnline](API-UO-IsOnline-ja)

### 内部関数：呼び出しから結果まで

ゲームサーバーの応答遅延を読みます。引数なしは最新の測定値、タイムアウト付きは新しい応答を要求します。

#### 1. GetPing

timeout

GetPing() は送信せず、最新 ServerPing を直ちに読みます。古い値では現在の正常な接続を証明できません。サーバー echo であり、表示用の平滑値/TCP 代替値や ICMP Ping(host) ではありません。GetPing(timeout) は新しい応答を待ち、最新サーバー測定値を読みます。

プロジェクトのソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 関数 `GetPing`.

#### 2. TryProbeServerPing

timeoutMs

TryProbeServerPing はゲームスレッドで世界と接続を確認し、SendPingProbe でトークンを送ります。最大 10 ミリ秒の Wait で、そのトークンの応答世代変更を待ちます。PingReceived が ServerPing を更新します。時間切れ時に古い成功値を代用しません。

プロジェクトのソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 関数 `TryProbeServerPing`.

#### 3. PingReceived

idx

TryProbeServerPing はゲームスレッドで世界と接続を確認し、SendPingProbe でトークンを送ります。最大 10 ミリ秒の Wait で、そのトークンの応答世代変更を待ちます。PingReceived が ServerPing を更新します。時間切れ時に古い成功値を代用しません。

プロジェクトのソース: `src/ClassicUO.Client/Network/NetStatistics.cs`; 関数 `PingReceived`.

待機は呼び出し元スクリプトを遅延させるだけで、ゲーム動作の成功確認ではありません。再接続や通信設定変更はしません。サーバーは echo を無視する場合があり、失敗だけで切断と断定できません。時間はスケジューリングにも依存します。毎フレーム実行せず、スクリプト停止で待機を中断できます。


## 使用例

### GetPing — 1

```vb
# GetPing — 1
#
# ゲームサーバーの応答遅延を読みます。引数なしは最新の測定値、タイムアウト付きは新しい応答を要求します。
#
# Integer、ミリ秒。>= 0 は測定値で、0 ミリ秒も有効です。-1 は利用不可。時間指定時は要求不能または応答期限切れです。Boolean ではなく、0 は失敗、-1
# は成功という意味ではありません。

SUB Main()
    # 追加通信なしでキャッシュを読みます。250 ミリ秒を境にスクリプトを 50 または 200 ミリ秒待機し、不明値は別処理します。値は例であり全サーバー共通の制限ではありません。

    VAR pingMs = UO.GetPing()
    IF pingMs < 0 THEN
        UO.Print("No server latency sample")
        RETURN
    END IF
    VAR delayMs = 50
    IF pingMs > 250 THEN
        delayMs = 200
    END IF
    WAIT(delayMs)
END SUB
```

**パラメーターと実行の説明:**

- 追加通信なしでキャッシュを読みます。250 ミリ秒を境にスクリプトを 50 または 200 ミリ秒待機し、不明値は別処理します。値は例であり全サーバー共通の制限ではありません。

### GetPing — 2

```vb
# GetPing — 2
#
# ゲームサーバーの応答遅延を読みます。引数なしは最新の測定値、タイムアウト付きは新しい応答を要求します。
#
# Integer、ミリ秒。>= 0 は測定値で、0 ミリ秒も有効です。-1 は利用不可。時間指定時は要求不能または応答期限切れです。Boolean ではなく、0 は失敗、-1
# は成功という意味ではありません。

SUB Main()
    # 1000 は新しい応答の待機ミリ秒数。-1 なら終了します。測定成功後に別途 Hiding を要求しますが、echo は技能成功の確認ではありません。

    VAR pingMs = UO.GetPing(1000)
    IF pingMs = -1 THEN
        UO.Print("No fresh server response")
        RETURN
    END IF
    UO.UseSkill("Hiding")
END SUB
```

**パラメーターと実行の説明:**

- 1000 は新しい応答の待機ミリ秒数。-1 なら終了します。測定成功後に別途 Hiding を要求しますが、echo は技能成功の確認ではありません。

### GetPing — 3

```vb
# GetPing — 3
#
# ゲームサーバーの応答遅延を読みます。引数なしは最新の測定値、タイムアウト付きは新しい応答を要求します。
#
# Integer、ミリ秒。>= 0 は測定値で、0 ミリ秒も有効です。-1 は利用不可。時間指定時は要求不能または応答期限切れです。Boolean ではなく、0 は失敗、-1
# は成功という意味ではありません。

SUB Main()
    # MeanPing(samples, timeoutMs) を全て掲載。三回、各 500 ミリ秒。失敗値は平均から除き、成功がなければ -1。samples は 1–10、WAIT(100)
    # で要求間隔を空けます。

    VAR meanMs = MeanPing(3, 500)
    IF meanMs < 0 THEN
        UO.Print("No successful samples")
    ELSE
        UO.Print("Measured mean, ms: " + CStr(meanMs))
    END IF
END SUB

FUNCTION MeanPing(samples, timeoutMs)
    IF samples < 1 OR samples > 10 THEN
        RETURN -1
    END IF
    VAR total = 0
    VAR count = 0
    FOR VAR i = 1 TO samples
        VAR current = UO.GetPing(timeoutMs)
        IF current >= 0 THEN
            total = total + current
            count = count + 1
        END IF
        WAIT(100)
    NEXT
    IF count = 0 THEN
        RETURN -1
    END IF
    RETURN total / count
END FUNCTION
```

**パラメーターと実行の説明:**

- MeanPing(samples, timeoutMs) を全て掲載。三回、各 500 ミリ秒。失敗値は平均から除き、成功がなければ -1。samples は 1–10、WAIT(100) で要求間隔を空けます。

---

[ru](API-UO-GetPing) · [en](API-UO-GetPing-en) · [uk](API-UO-GetPing-uk) · [de](API-UO-GetPing-de) · [fr](API-UO-GetPing-fr) · [it](API-UO-GetPing-it) · [es](API-UO-GetPing-es) · [zh-tw](API-UO-GetPing-zh-tw) · [ja](API-UO-GetPing-ja) · [ko](API-UO-GetPing-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
