# UO.StepQ

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

リクエストはキューを 1 ステップ通過します。追加のフォームは、キューが空いて確認されるまで待機する場合があります。

## 正確な構文

```text
UO.StepQ(direction:Any, run:Any) -> Integer
UO.StepQ(direction:Any, run:Any, timeout:Any) -> Integer
UO.StepQ(direction:Any, run:Any, timeout:Any, queue:Any) -> Integer
UO.StepQ(direction:Any, run:Any, timeout:Any, queue:Any, waitForAck:Any) -> Integer
```

## パラメーター

- `direction` — 方向 0=N、1=NE、2=E、3=SE、4=S、5=SW、6=W、 7=NW。この実装では、ビット単位の &7; が適用されます。わかりやすくするために、0..7 を使用してください。
- `run` — TRUE/1 - リクエストの実行、FALSE/0 - ステップ。サーバー動作の遅延は継続します。速度倍率ではありません。
- `timeout` — オプションのキュー待機時間 (ミリ秒)。 0/negative はリリースを待ちません。 waitForAck=TRUE および timeout=0 の場合、10000 ミリ秒前に確認が必要です。値が正の場合、確認の待機は同じ期間の別の期間を受け取ります。
- `queue` — オプションのフラグ、デフォルトは TRUE。 FALSE は、ステップを要求するときに forcePacket を送信します。サーバー制限をオーバーライドしたり、蓄積されたキューをクリアしたりしません。
- `waitForAck` — FALSE/absence - ステートメントの結果をすぐに返します。 TRUE — 送信されたステップの確認/拒否を待ちます。

## 戻り値

waitForAck なしの Integer: 0..255 - 有効な 0 を含む、送信されたリクエストの sequence。 256 - 回転のみ。 -2 - クライアント上の障害。 -1 - 一般的な障害/キューがいっぱい/シャットダウン/耐久性。 waitForAck=TRUEの場合: 7 - 確認、5 - サーバー障害、4 - タイムアウト。 -1/-2/256 は以前の意味を保持します。待たずにフォームにある番号 7 は sequence であり、確認ではありません。 IF result をチェックするだけでは十分ではありません。

## 動作

- 1 つのチームが最初にキャラクターをローテーションできます。これは必ずしも次のマスに移動することを意味するわけではありません。
- moveCheckStamina、moveExitOnDisconnect、moveOpenDoor が考慮されます。サーバーの禁止とローカルの禁止は異なります。
- 結果を分析せずにループ内でコマンドを繰り返さないでください。WAIT: モーション キューとサーバーの速度が制限されています。
- 待機しないと、コマンドは位置の変更を確認しません。 LastStepQUsedDoor は、ステップの結果ではなく、ドアを開けようとする試みを示します。
- QueueStep はゲームスレッドでプレイヤー、接続、方向、キュー、歩行間隔、ローカル通行を確認します。各呼び出しは Player.Walk 前に自分の sequence の Confirm／Deny 世代と Walker を保存し、後でその記録と Result を返します。Step と待機する StepControlled は他要求で上書きされた共有フィールドではなくこの組を比較し、プレイヤー／Walker が変わると一般的な失敗で待機を終了します。別の命令の応答はこの歩行を確認しません。移動しない回転は別扱いです。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. Register

リクエストはキューを 1 ステップ通過します。追加のフォームは、キューが空いて確認されるまで待機する場合があります。

登録フォーム:
```text
UO.StepQ(direction:Any, run:Any) -> Integer
UO.StepQ(direction:Any, run:Any, timeout:Any) -> Integer
UO.StepQ(direction:Any, run:Any, timeout:Any, queue:Any) -> Integer
UO.StepQ(direction:Any, run:Any, timeout:Any, queue:Any, waitForAck:Any) -> Integer
```

1 つのチームが最初にキャラクターをローテーションできます。これは必ずしも次のマスに移動することを意味するわけではありません。

テストされたフラグメント C#:
```csharp
                string[] names = { "direction", "run", "timeout", "queue", "waitForAck" };
                metadata.Add(new NativeSubrutineDefinition("UO.StepQ", capturedArity,
                    values => new InjectionValue(CompactStepQ(values)),
                    names.Take(capturedArity).ToArray(),
                    CompactRoute("CompactStepQ", names, capturedArity,
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `Register`.

#### 2. QueueStep

QueueStep はゲームスレッドでプレイヤー、接続、方向、キュー、歩行間隔、ローカル通行を確認します。各呼び出しは Player.Walk 前に自分の sequence の Confirm／Deny 世代と Walker を保存し、後でその記録と Result を返します。Step と待機する StepControlled は他要求で上書きされた共有フィールドではなくこの組を比較し、プレイヤー／Walker が変わると一般的な失敗で待機を終了します。別の命令の応答はこの歩行を確認しません。移動しない回転は別扱いです。

```text
(Result, ConfirmGeneration, DenyGeneration, Walker)
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `QueueStep`.

#### 3. StepControlled

QueueStep はゲームスレッドでプレイヤー、接続、方向、キュー、歩行間隔、ローカル通行を確認します。各呼び出しは Player.Walk 前に自分の sequence の Confirm／Deny 世代と Walker を保存し、後でその記録と Result を返します。Step と待機する StepControlled は他要求で上書きされた共有フィールドではなくこの組を比較し、プレイヤー／Walker が変わると一般的な失敗で待機を終了します。別の命令の応答はこの歩行を確認しません。移動しない回転は別扱いです。

```text
sequence: 0..255; turn: 256; error: -1/-2; waitForAck: 7/5/4
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `StepControlled`.

waitForAck なしの Integer: 0..255 - 有効な 0 を含む、送信されたリクエストの sequence。 256 - 回転のみ。 -2 - クライアント上の障害。 -1 - 一般的な障害/キューがいっぱい/シャットダウン/耐久性。 waitForAck=TRUEの場合: 7 - 確認、5 - サーバー障害、4 - タイムアウト。 -1/-2/256 は以前の意味を保持します。待たずにフォームにある番号 7 は sequence であり、確認ではありません。 IF result をチェックするだけでは十分ではありません。


## 使用例

### 待たずにsequenceを入手

```vb
# 待たずにsequenceを入手
#
# リクエストはキューを 1 ステップ通過します。追加フォームはキューが空くまで待つことができ、
# 確認。
#
# waitForAck なしの Integer: 0..255 - 有効な 0 を含む、送信されたリクエストの sequence。 256 —
# ターンのみ。 -2 - クライアント上の障害。 -1 - 一般的な失敗/完了
# キュー/カット/耐久。 waitForAck=TRUEの場合: 7 - 確認、5 - サーバー障害、4 -
# タイムアウト。 -1/-2/256 は以前の意味を保持します。待機なしのフォーム内の番号 7 は、sequence ではありません。
# 確認。 IF result をチェックするだけでは十分ではありません。

SUB Main()
    # direction=2 - E、run=FALSE。引数が 2 つある場合は、待機せずに通常の設定を意味します
    # 確認。
    # sequence=0 は許容可能なステージングの成功です。 sequence=256 はターンを意味します。

    VAR sequence = UO.StepQ(2, FALSE)
    IF sequence >= 0 AND sequence <= 255 THEN
        UO.Print('Queued sequence: ' + STR(sequence))
    ELSE
        UO.Print('Queue status: ' + STR(sequence))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- direction=2 - E、run=FALSE。引数が 2 つある場合は、確認を待たずに通常の設定を行うことを意味します。
- sequence=0 は許容可能なステージングの成功です。 sequence=256 はターンを意味します。

### 確認を待ちます

```vb
# 確認を待ちます
#
# リクエストはキューを 1 ステップ通過します。追加フォームはキューが空くまで待つことができ、
# 確認。
#
# waitForAck なしの Integer: 0..255 - 有効な 0 を含む、送信されたリクエストの sequence。 256 —
# ターンのみ。 -2 - クライアント上の障害。 -1 - 一般的な失敗/完了
# キュー/カット/耐久。 waitForAck=TRUEの場合: 7 - 確認、5 - サーバー障害、4 -
# タイムアウト。 -1/-2/256 は以前の意味を保持します。待機なしのフォーム内の番号 7 は、sequence ではありません。
# 確認。 IF result をチェックするだけでは十分ではありません。

SUB Main()
    # direction=4 - S、run=TRUE、timeout=1500 ミリ秒。 queue=TRUE、waitForAck=TRUE。
    # 席を待ってから確認するには、最大 2 1500 ミリ秒の間隔がかかる場合があります。 256 には次のものが必要です
    # ローテーションを個別に計算します。

    VAR status = UO.StepQ(4, TRUE, 1500, TRUE, TRUE)
    IF status == 7 THEN
        UO.Print('Server confirmed')
    ELSE
        UO.Print('Step status: ' + STR(status))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- direction=4 - S、run=TRUE、timeout=1500 ミリ秒。 queue=TRUE、waitForAck=TRUE。
- 席を待ってから確認するには、最大 2 1500 ミリ秒の間隔がかかる場合があります。 256 では、回転について別途考慮する必要があります。

### 局所壁を個別に処理する

```vb
# 局所壁を個別に処理する
#
# リクエストはキューを 1 ステップ通過します。追加フォームはキューが空くまで待つことができ、
# 確認。
#
# waitForAck なしの Integer: 0..255 - 有効な 0 を含む、送信されたリクエストの sequence。 256 —
# ターンのみ。 -2 - クライアント上の障害。 -1 - 一般的な失敗/完了
# キュー/カット/耐久。 waitForAck=TRUEの場合: 7 - 確認、5 - サーバー障害、4 -
# タイムアウト。 -1/-2/256 は以前の意味を保持します。待機なしのフォーム内の番号 7 は、sequence ではありません。
# 確認。 IF result をチェックするだけでは十分ではありません。

SUB Main()
    # direction=6 - W、run=FALSE; timeout=0 は列に並びません。 queue=FALSE は forcePacket をリクエストします。
    # waitForAck=FALSE.
    # ForcePacket には壁を通過する権利は与えられません。 -2 の場合は、代わりに別のルートを計算します
    # 同じセルに再送信します。

    VAR status = UO.StepQ(6, FALSE, 0, FALSE, FALSE)
    IF status == -2 THEN
        UO.Print('Local obstacle; calculate another route')
    END IF
END SUB
```

**パラメーターと実行の説明:**

- direction=6 - W、run=FALSE; timeout=0 は列に並びません。 queue=FALSE は forcePacket、waitForAck=FALSE をリクエストします。
- ForcePacket には壁を通過する権利は与えられません。 -2 を使用すると、同じマスに再度送信するのではなく、別のルートを計算します。

## 標準の移動速度

1 歩の最小間隔：徒歩時は歩行 400 ms、走行 200 ms。騎乗時は歩行 200 ms、走行 100 ms。

これはクライアントの標準制限であり、シャードの設定を自動検出した値ではありません。サーバーの速度モードと飛行は別途考慮されます。スクリプトのタイマーは移動を遅くできますが、この制限を下回ることはできません。

単歩、経路、Follow、マウス／キーボード、地図はキャラクターの移動キューを共有します。経路変更、方向転換、サーバーの位置補正でも、移動要求後に残っている待機時間は消えません。フレームが遅れても高速な連続送信で埋め合わせません。確認待ち、障害物、接続不良で移動が遅くなることがあります。

---

[ru](API-UO-StepQ) · [en](API-UO-StepQ-en) · [uk](API-UO-StepQ-uk) · [de](API-UO-StepQ-de) · [fr](API-UO-StepQ-fr) · [it](API-UO-StepQ-it) · [es](API-UO-StepQ-es) · [zh-tw](API-UO-StepQ-zh-tw) · [ja](API-UO-StepQ-ja) · [ko](API-UO-StepQ-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
