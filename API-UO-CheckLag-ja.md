# UO.CheckLag

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

新しいゲームサーバー応答が期限内に届くか確認します。通信遅延の後にスクリプトを続ける判断などに使います。

## 正確な構文

```text
UO.CheckLag() -> Integer
UO.CheckLag(timeout:Any, retries:Any) -> Integer
UO.CheckLag(timeoutMS:Any) -> Any
```

## パラメーター

- `timeout` — timeout / timeoutMS：一回の試行の待機ミリ秒数。Integer に変換し最小値は 0。0 でも要求を送る場合がありますが待機しません。無限待機ではありません。
- `timeoutMS` — timeout / timeoutMS：一回の試行の待機ミリ秒数。Integer に変換し最小値は 0。0 でも要求を送る場合がありますが待機しません。無限待機ではありません。
- `retries` — retries は追加再試行数ではなく総試行回数です。Integer、最小 1。(250, 3) は各 250 ミリ秒で最大三回、最初の成功で終了します。

## 戻り値

Integer Boolean：1 = TRUE は新しい応答、0 = FALSE は要求不能または時間切れ。一引数の Any 登録も実際にはこの Integer を返します。遅延値や試行回数ではありません。

## 動作

- CheckLag() は一回、最大 10000 ミリ秒。CheckLag(timeoutMS) は指定時間で一回。CheckLag(timeout, retries) は成功または総回数に達するまで繰り返します。
- 待機は呼び出し元スクリプトを遅延させるだけで、ゲーム動作の成功確認ではありません。再接続や通信設定変更はしません。サーバーは echo を無視する場合があり、失敗だけで切断と断定できません。時間はスケジューリングにも依存します。毎フレーム実行せず、スクリプト停止で待機を中断できます。
- [UO.GetPing](API-UO-GetPing-ja) · [UO.CheckLag](API-UO-CheckLag-ja) · [UO.IsOnline](API-UO-IsOnline-ja)

### 内部関数：呼び出しから結果まで

新しいゲームサーバー応答が期限内に届くか確認します。通信遅延の後にスクリプトを続ける判断などに使います。

#### 1. CheckLag

timeout, retries

CheckLag() は一回、最大 10000 ミリ秒。CheckLag(timeoutMS) は指定時間で一回。CheckLag(timeout, retries) は成功または総回数に達するまで繰り返します。

プロジェクトのソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 関数 `CheckLag`.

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

### CheckLag — 1

```vb
# CheckLag — 1
#
# 新しいゲームサーバー応答が期限内に届くか確認します。通信遅延の後にスクリプトを続ける判断などに使います。
#
# Integer Boolean：1 = TRUE は新しい応答、0 = FALSE は要求不能または時間切れ。一引数の Any 登録も実際にはこの Integer
# を返します。遅延値や試行回数ではありません。

SUB Main()
    # 引数なしでは最大十秒待機します。TRUE は新しい echo を意味します。Hiding は別の要求で、ゲーム側が拒否する場合があります。

    IF UO.CheckLag() = TRUE THEN
        UO.UseSkill("Hiding")
    ELSE
        UO.Print("No fresh server response")
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 引数なしでは最大十秒待機します。TRUE は新しい echo を意味します。Hiding は別の要求で、ゲーム側が拒否する場合があります。

### CheckLag — 2

```vb
# CheckLag — 2
#
# 新しいゲームサーバー応答が期限内に届くか確認します。通信遅延の後にスクリプトを続ける判断などに使います。
#
# Integer Boolean：1 = TRUE は新しい応答、0 = FALSE は要求不能または時間切れ。一引数の Any 登録も実際にはこの Integer
# を返します。遅延値や試行回数ではありません。

SUB Main()
    # 250 は各回の待機、3 は総回数です。成功で再試行を止め、0 なら次の動作をしません。250 ミリ秒の測定や追加三回ではありません。

    VAR responsive = UO.CheckLag(250, 3)
    IF responsive = 0 THEN
        UO.Print("No response after the allowed attempts")
        RETURN
    END IF
    UO.Print("Fresh response received; the script can continue")
END SUB
```

**パラメーターと実行の説明:**

- 250 は各回の待機、3 は総回数です。成功で再試行を止め、0 なら次の動作をしません。250 ミリ秒の測定や追加三回ではありません。

### CheckLag — 3

```vb
# CheckLag — 3
#
# 新しいゲームサーバー応答が期限内に届くか確認します。通信遅延の後にスクリプトを続ける判断などに使います。
#
# Integer Boolean：1 = TRUE は新しい応答、0 = FALSE は要求不能または時間切れ。一引数の Any 登録も実際にはこの Integer
# を返します。遅延値や試行回数ではありません。

SUB Main()
    # CanContinue(timeoutMs, attempts) は UO.IsOnline の後に新しい応答を確認します。この述語では FALSE = 0。500
    # ミリ秒と二回は別の引数で、自動再接続はしません。

    IF NOT CanContinue(500, 2) THEN
        RETURN
    END IF
    UO.UseSkill("Hiding")
END SUB

FUNCTION CanContinue(timeoutMs, attempts)
    IF UO.IsOnline() = FALSE THEN
        RETURN FALSE
    END IF
    RETURN UO.CheckLag(timeoutMs, attempts) = TRUE
END FUNCTION
```

**パラメーターと実行の説明:**

- CanContinue(timeoutMs, attempts) は UO.IsOnline の後に新しい応答を確認します。この述語では FALSE = 0。500 ミリ秒と二回は別の引数で、自動再接続はしません。

---

[ru](API-UO-CheckLag) · [en](API-UO-CheckLag-en) · [uk](API-UO-CheckLag-uk) · [de](API-UO-CheckLag-de) · [fr](API-UO-CheckLag-fr) · [it](API-UO-CheckLag-it) · [es](API-UO-CheckLag-es) · [zh-tw](API-UO-CheckLag-zh-tw) · [ja](API-UO-CheckLag-ja) · [ko](API-UO-CheckLag-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
