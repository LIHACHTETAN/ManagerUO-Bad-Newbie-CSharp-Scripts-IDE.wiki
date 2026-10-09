# UO.Step

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

単一のステップ/ローテーションを要求し、ステップが送信された場合はサーバーの確認を待ちます。

## 正確な構文

```text
UO.Step(Direction:Any, Running:Any) -> Any
```

## パラメーター

- `Direction` — 方向 0=N、1=NE、2=E、3=SE、4=S、5=SW、6=W、 7=NW。この実装では、ビット単位の &7; が適用されます。わかりやすくするために、0..7 を使用してください。
- `Running` — TRUE/1 - リクエストの実行、FALSE/0 - ステップ。サーバー動作の遅延は継続します。速度倍率ではありません。

## 戻り値

Integer: 7 - ステップが確認されるか、ターンのみが実行されます。 5 - サーバーがステップを拒否しました。 4 — 確認がタイムアウトしました (最大 10000 ミリ秒)。 3 - ステップはクライアントによってブロックされました。 2 - キューがいっぱいです。 0 - 一般的な障害、シャットダウン、または耐久性が不十分です。これは true/false ではありません。たとえば、ゼロ以外のコード 5 は失敗を意味します。

## 動作

- 1 つのチームが最初にキャラクターをローテーションできます。これは必ずしも次のマスに移動することを意味するわけではありません。
- moveCheckStamina、moveExitOnDisconnect、moveOpenDoor が考慮されます。サーバーの禁止とローカルの禁止は異なります。
- 結果を分析せずにループ内でコマンドを繰り返さないでください。WAIT: モーション キューとサーバーの速度が制限されています。
- QueueStep はゲームスレッドでプレイヤー、接続、方向、キュー、歩行間隔、ローカル通行を確認します。各呼び出しは Player.Walk 前に自分の sequence の Confirm／Deny 世代と Walker を保存し、後でその記録と Result を返します。Step と待機する StepControlled は他要求で上書きされた共有フィールドではなくこの組を比較し、プレイヤー／Walker が変わると一般的な失敗で待機を終了します。別の命令の応答はこの歩行を確認しません。移動しない回転は別扱いです。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

単一のステップ/ローテーションを要求し、ステップが送信された場合はサーバーの確認を待ちます。

登録フォーム:
```text
UO.Step(Direction:Any, Running:Any) -> Any
```

1 つのチームが最初にキャラクターをローテーションできます。これは必ずしも次のマスに移動することを意味するわけではありません。

テストされたフラグメント C#:
```csharp
case "step":
                    if (state.MoveExitOnDisconnect != 0 && bridge.IsOnline() == 0)
                        return new InjectionValue(0);
                    if (state.MoveCheckStamina > 0 && bridge.Stamina < state.MoveCheckStamina)
                        return new InjectionValue(0);
                    if (state.MoveOpenDoor != 0)
                        bridge.OpenDoor();
                    return new InjectionValue(bridge.Step(Arg(0) & 7, Arg(1) != 0));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. IsOnline

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

moveCheckStamina、moveExitOnDisconnect、moveOpenDoor が考慮されます。サーバーの禁止とローカルの禁止は異なります。

テストされたフラグメント C#:
```csharp
public int IsOnline() => Invoke(() =>
            _world.InGame && NetClient.Socket.IsConnected ? 1 : 0
        );
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `IsOnline`.

#### 3. OpenDoor

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

結果を分析せずにループ内でコマンドを繰り返さないでください。WAIT: モーション キューとサーバー速度が制限されています。

テストされたフラグメント C#:
```csharp
public void OpenDoor() => Invoke(GameActions.OpenDoor);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `OpenDoor`.

#### 4. Step

QueueStep はゲームスレッドでプレイヤー、接続、方向、キュー、歩行間隔、ローカル通行を確認します。各呼び出しは Player.Walk 前に自分の sequence の Confirm／Deny 世代と Walker を保存し、後でその記録と Result を返します。Step と待機する StepControlled は他要求で上書きされた共有フィールドではなくこの組を比較し、プレイヤー／Walker が変わると一般的な失敗で待機を終了します。別の命令の応答はこの歩行を確認しません。移動しない回転は別扱いです。

```text
0 / 2 / 3 / 4 / 5 / 7
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `Step`.

#### 5. QueueStep

QueueStep はゲームスレッドでプレイヤー、接続、方向、キュー、歩行間隔、ローカル通行を確認します。各呼び出しは Player.Walk 前に自分の sequence の Confirm／Deny 世代と Walker を保存し、後でその記録と Result を返します。Step と待機する StepControlled は他要求で上書きされた共有フィールドではなくこの組を比較し、プレイヤー／Walker が変わると一般的な失敗で待機を終了します。別の命令の応答はこの歩行を確認しません。移動しない回転は別扱いです。

```text
(Result, ConfirmGeneration, DenyGeneration, Walker)
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `QueueStep`.

Integer: 7 - ステップが確認されるか、ターンのみが実行されます。 5 - サーバーがステップを拒否しました。 4 — 確認がタイムアウトしました (最大 10000 ミリ秒)。 3 - ステップはクライアントによってブロックされました。 2 - キューがいっぱいです。 0 - 一般的な障害、シャットダウン、または耐久性が不十分です。これは true/false ではありません。たとえば、ゼロ以外のコード 5 は失敗を意味します。


## 使用例

### ステップイースト

```vb
# ステップイースト
#
# 単一のステップ/ローテーションを要求し、ステップが送信された場合はサーバーの確認を待ちます。
#
# Integer: 7 - ステップが確認されるか、ターンのみが実行されます。 5 - サーバーがステップを拒否しました。 4 —
# 確認がタイムアウトしました (最大 10000 ミリ秒)。 3 - ステップはクライアントによってブロックされました。 2 - キュー
# 過密; 0 - 一般的な障害、シャットダウン、または耐久性が不十分です。これは true/false ではありません:
# たとえば、ゼロ以外のコード 5 は失敗を意味します。

SUB Main()
    # Direction=2 - E、Running=FALSE - ステップ。
    # 正確なコード 7 がチェックされます。動作を確認するには、前後のX/Yを比較してください。

    VAR result = UO.Step(2, FALSE)
    IF result == 7 THEN
        UO.Print('Step accepted or turn completed')
    ELSE
        UO.Print('Movement status: ' + STR(result))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- Direction=2 - E、Running=FALSE - ステップ。
- 正確なコード 7 がチェックされます。動作を確認するには、前後のX/Yを比較してください。

### 回転と平行移動を区別する

```vb
# 回転と平行移動を区別する
#
# 単一のステップ/ローテーションを要求し、ステップが送信された場合はサーバーの確認を待ちます。
#
# Integer: 7 - ステップが確認されるか、ターンのみが実行されます。 5 - サーバーがステップを拒否しました。 4 —
# 確認がタイムアウトしました (最大 10000 ミリ秒)。 3 - ステップはクライアントによってブロックされました。 2 - キュー
# 過密; 0 - 一般的な障害、シャットダウン、または耐久性が不十分です。これは true/false ではありません:
# たとえば、ゼロ以外のコード 5 は失敗を意味します。

SUB Main()
    # Direction=0 - N。座標は呼び出しの前後に読み取られます。
    # 旋回時や失敗時に一定位置が可能ですので別途resultが必要です。

    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR result = UO.Step(0, FALSE)
    IF UO.GetX() == x AND UO.GetY() == y THEN
        UO.Print('Position unchanged; status=' + STR(result))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- Direction=0 - N。座標は呼び出しの前後に読み取られます。
- 旋回時や失敗時に一定位置が可能ですので別途resultが必要です。

### 実行中のサーバー障害の処理

```vb
# 実行中のサーバー障害の処理
#
# 単一のステップ/ローテーションを要求し、ステップが送信された場合はサーバーの確認を待ちます。
#
# Integer: 7 - ステップが確認されるか、ターンのみが実行されます。 5 - サーバーがステップを拒否しました。 4 —
# 確認がタイムアウトしました (最大 10000 ミリ秒)。 3 - ステップはクライアントによってブロックされました。 2 - キュー
# 過密; 0 - 一般的な障害、シャットダウン、または耐久性が不十分です。これは true/false ではありません:
# たとえば、ゼロ以外のコード 5 は失敗を意味します。

SUB Main()
    # Direction=4 — S, Running=TRUE.
    # コード 5 - サーバー障害。 WAIT=250 ミリ秒はスクリプトの一時停止を指定しますが、次の一時停止が保証されるわけではありません。
    # 試みは成功するでしょう。

    VAR result = UO.Step(4, TRUE)
    IF result == 5 THEN
        UO.Print('Server denied the step')
        WAIT(250)
    END IF
END SUB
```

**パラメーターと実行の説明:**

- Direction=4 — S, Running=TRUE.
- コード 5 - サーバー障害。 WAIT=250 ms はスクリプトを一時停止しますが、次の試行が成功することは保証されません。

## 標準の移動速度

1 歩の最小間隔：徒歩時は歩行 400 ms、走行 200 ms。騎乗時は歩行 200 ms、走行 100 ms。

これはクライアントの標準制限であり、シャードの設定を自動検出した値ではありません。サーバーの速度モードと飛行は別途考慮されます。スクリプトのタイマーは移動を遅くできますが、この制限を下回ることはできません。

単歩、経路、Follow、マウス／キーボード、地図はキャラクターの移動キューを共有します。経路変更、方向転換、サーバーの位置補正でも、移動要求後に残っている待機時間は消えません。フレームが遅れても高速な連続送信で埋め合わせません。確認待ち、障害物、接続不良で移動が遅くなることがあります。

---

[ru](API-UO-Step) · [en](API-UO-Step-en) · [uk](API-UO-Step-uk) · [de](API-UO-Step-de) · [fr](API-UO-Step-fr) · [it](API-UO-Step-it) · [es](API-UO-Step-es) · [zh-tw](API-UO-Step-zh-tw) · [ja](API-UO-Step-ja) · [ko](API-UO-Step-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
