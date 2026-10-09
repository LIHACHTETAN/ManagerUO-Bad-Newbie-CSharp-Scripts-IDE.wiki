# UO.Connected

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

現在のセッションがゲーム世界へ入り、ゲーム接続が開いているか調べます。キャラクターの操作前やログイン待機に使います。

## 正確な構文

```text
UO.Connected() -> Any
```

## パラメーター

引数はありません。

## 戻り値

Integer. プレイヤー、読み込み済みマップ、有効なゲームソケットがすべてあれば1、そうでなければ0です。ウィンドウ、キャラクター一覧、ログイン途中のTCP接続だけでは1になりません。 Integer Boolean：1 = TRUE、0 = FALSE。数値または引用符のない論理定数と比較できます。

論理的な結果です。1 = TRUE、0 = FALSE。VAR result = command(...) で保存した後は IF result = TRUE THEN または IF result = 1 THEN、否定時は IF result = FALSE THEN または IF result = 0 THEN と書けます。TRUE/FALSE に引用符は付けません。一度呼び出して保存してください。再呼び出しは動作を繰り返したり、変更後の状態を読んだりする場合があります。

## 動作

- 引数はありません。serial、type、名前、IPは渡しません。UO.Online()、UO.Connected()、UO.IsOnline()は同じ条件を調べます。対象はこのセッション所有者であり、別のプロファイルではありません。
- ローカル状態の読み取りだけです。ping、接続、一時停止解除、インターネット確認は行いません。読み取り直後に切断する可能性があり、1は次の操作の成功を保証しません。
- WAITの単位はミリ秒です。切断時の自動一時停止や手動一時停止中は例の処理も止まり、再開後に時間を確認します。この取得コマンドは一時停止を解除したり自動再接続を有効にしたりしません。

### 内部関数：呼び出しから結果まで

実際の C# 内部処理を示します。ReadState は例に完全な定義を含む補助関数で、隠れた組み込み命令ではありません。

#### 1. ExecuteClientApiCompatibility

`UO.Connected()` → `bridge.IsOnline()`.

引数はありません。serial、type、名前、IPは渡しません。UO.Online()、UO.Connected()、UO.IsOnline()は同じ条件を調べます。対象はこのセッション所有者であり、別のプロファイルではありません。

プロジェクトのソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 関数 `ExecuteClientApiCompatibility`.

#### 2. IsOnline

IsOnlineはセッションスレッドでWorld.InGame && NetClient.Socket.IsConnectedを評価します。World.InGameにはPlayerとMapが必要です。結果は1または0です。

Invoke はゲームスレッドで読み取ります。ワーカースレッドはマネージャーによる処理を待ち、スクリプトのキャンセルで待機を中断します。追加の遅延や通信要求はありません。

プロジェクトのソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 関数 `IsOnline`.

ローカル状態の読み取りだけです。ping、接続、一時停止解除、インターネット確認は行いません。読み取り直後に切断する可能性があり、1は次の操作の成功を保証しません。


## 使用例

### オフラインでスキルを使わない

```vb
# オフラインでスキルを使わない
#
# 現在のセッションがゲーム世界へ入り、ゲーム接続が開いているか調べます。キャラクターの操作前やログイン待機に使います。
#
# Integer. プレイヤー、読み込み済みマップ、有効なゲームソケットがすべてあれば1、そうでなければ0です。ウィンドウ、キャラクター一覧、ログイン途中のTCP接続だけでは1になりません。
# Integer Boolean：1 = TRUE、0 = FALSE。数値または引用符のない論理定数と比較できます。
#
# 論理的な結果です。1 = TRUE、0 = FALSE。VAR result = command(...) で保存した後は IF result = TRUE THEN または IF
# result = 1 THEN、否定時は IF result = FALSE THEN または IF result = 0 THEN と書けます。TRUE/FALSE
# に引用符は付けません。一度呼び出して保存してください。再呼び出しは動作を繰り返したり、変更後の状態を読んだりする場合があります。

SUB Main()
    # FALSEは0です。RETURNでUseSkillより前にMainを終了します。HidingはUseSkill唯一の引数であるスキル名です。1でも使用要求を出すだけで、成否はキャラクターとサーバーによります。
    # ローカル状態の読み取りだけです。ping、接続、一時停止解除、インターネット確認は行いません。読み取り直後に切断する可能性があり、1は次の操作の成功を保証しません。

    If UO.Connected() = FALSE Then
        Return
    End If
    UO.UseSkill("Hiding")
END SUB
```

**パラメーターと実行の説明:**

- FALSEは0です。RETURNでUseSkillより前にMainを終了します。HidingはUseSkill唯一の引数であるスキル名です。1でも使用要求を出すだけで、成否はキャラクターとサーバーによります。
- ローカル状態の読み取りだけです。ping、接続、一時停止解除、インターネット確認は行いません。読み取り直後に切断する可能性があり、1は次の操作の成功を保証しません。

### オフラインなら接続を要求する

```vb
# オフラインなら接続を要求する
#
# 現在のセッションがゲーム世界へ入り、ゲーム接続が開いているか調べます。キャラクターの操作前やログイン待機に使います。
#
# Integer. プレイヤー、読み込み済みマップ、有効なゲームソケットがすべてあれば1、そうでなければ0です。ウィンドウ、キャラクター一覧、ログイン途中のTCP接続だけでは1になりません。
# Integer Boolean：1 = TRUE、0 = FALSE。数値または引用符のない論理定数と比較できます。
#
# 論理的な結果です。1 = TRUE、0 = FALSE。VAR result = command(...) で保存した後は IF result = TRUE THEN または IF
# result = 1 THEN、否定時は IF result = FALSE THEN または IF result = 0 THEN と書けます。TRUE/FALSE
# に引用符は付けません。一度呼び出して保存してください。再呼び出しは動作を繰り返したり、変更後の状態を読んだりする場合があります。

SUB Main()
    # 0との比較は接続状態であり、自動再接続設定ではありません。引数なしのConnectは保存設定で接続を要求し、入場完了を待ちません。ログイン途中の再要求で別セッションを作るべきではありません。
    # ローカル状態の読み取りだけです。ping、接続、一時停止解除、インターネット確認は行いません。読み取り直後に切断する可能性があり、1は次の操作の成功を保証しません。

    If UO.Connected() = 0 Then
        UO.Connect()
    End If
END SUB
```

**パラメーターと実行の説明:**

- 0との比較は接続状態であり、自動再接続設定ではありません。引数なしのConnectは保存設定で接続を要求し、入場完了を待ちません。ログイン途中の再要求で別セッションを作るべきではありません。
- ローカル状態の読み取りだけです。ping、接続、一時停止解除、インターネット確認は行いません。読み取り直後に切断する可能性があり、1は次の操作の成功を保証しません。

### 制限時間付きで世界を待つ

```vb
# 制限時間付きで世界を待つ
#
# 現在のセッションがゲーム世界へ入り、ゲーム接続が開いているか調べます。キャラクターの操作前やログイン待機に使います。
#
# Integer. プレイヤー、読み込み済みマップ、有効なゲームソケットがすべてあれば1、そうでなければ0です。ウィンドウ、キャラクター一覧、ログイン途中のTCP接続だけでは1になりません。
# Integer Boolean：1 = TRUE、0 = FALSE。数値または引用符のない論理定数と比較できます。
#
# 論理的な結果です。1 = TRUE、0 = FALSE。VAR result = command(...) で保存した後は IF result = TRUE THEN または IF
# result = 1 THEN、否定時は IF result = FALSE THEN または IF result = 0 THEN と書けます。TRUE/FALSE
# に引用符は付けません。一度呼び出して保存してください。再呼び出しは動作を繰り返したり、変更後の状態を読んだりする場合があります。

SUB Main()
    # WaitForWorld(timeoutMs)は完全に定義したユーザー関数です。5000はミリ秒の予算、WAIT(50)は確認間隔です。負数ならFALSE、0なら既に準備済みの場合だけ成功します。Timerは秒なので1000倍します。自動一時停止は事前に無効にし、有効ならMainは終了します。関数はConnectを呼ばず、時間切れでもログインを取り消しません。
    # ローカル状態の読み取りだけです。ping、接続、一時停止解除、インターネット確認は行いません。読み取り直後に切断する可能性があり、1は次の操作の成功を保証しません。

    If UO.GetPauseScriptOnDisconnectStatus() Then
        Return
    End If
    If WaitForWorld(5000) Then
        UO.UseSkill("Hiding")
    End If
END SUB

Function WaitForWorld(timeoutMs) As Boolean
    If timeoutMs < 0 Then
        Return FALSE
    End If
    Dim started = Timer()
    While Not UO.Connected()
        If (Timer() - started) * 1000.0 >= timeoutMs Then
            Return FALSE
        End If
        WAIT(50)
    Wend
    Return TRUE
End Function
```

**パラメーターと実行の説明:**

- WaitForWorld(timeoutMs)は完全に定義したユーザー関数です。5000はミリ秒の予算、WAIT(50)は確認間隔です。負数ならFALSE、0なら既に準備済みの場合だけ成功します。Timerは秒なので1000倍します。自動一時停止は事前に無効にし、有効ならMainは終了します。関数はConnectを呼ばず、時間切れでもログインを取り消しません。
- ローカル状態の読み取りだけです。ping、接続、一時停止解除、インターネット確認は行いません。読み取り直後に切断する可能性があり、1は次の操作の成功を保証しません。

---

[ru](API-UO-Connected) · [en](API-UO-Connected-en) · [uk](API-UO-Connected-uk) · [de](API-UO-Connected-de) · [fr](API-UO-Connected-fr) · [it](API-UO-Connected-it) · [es](API-UO-Connected-es) · [zh-tw](API-UO-Connected-zh-tw) · [ja](API-UO-Connected-ja) · [ko](API-UO-Connected-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
