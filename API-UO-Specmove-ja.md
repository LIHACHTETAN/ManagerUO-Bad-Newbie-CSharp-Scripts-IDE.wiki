# UO.Specmove

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

Passes one step request directly to bridge.

## 正確な構文

```text
UO.Specmove(direction:Any) -> Unit
UO.Specmove(direction:Any, running:Any) -> Unit
```

## パラメーター

- `direction` — Integer; direction および 7 は、0..7 N、NE、E、SE、S、SW、W、NW となります。
- `running` — オプションの Integer Boolean: 0/なし - ウォーキング、非ゼロ - ランニング。

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- ExecuteLegacyManualAlias は bridge.Step(direction & 7, running != 0) を呼び、0/2/3/4/5/7 の結果全体を破棄して Unit を返します。1 回の歩行／回転で、経路ではありません。Step 内部の最大 10000 ミリ秒待機は残りますが、確認／拒否／タイムアウトのコードはスクリプトに返しません。
- ブランチは、UO.Step からの runtime 条件 MoveCheckStamina/MoveExitOnDisconnect/MoveOpenDoor を満たしていません。 bridge/Player.Walk本体とサーバーは引き続き動作を確認しています。
- QueueStep はゲームスレッドでプレイヤー、接続、方向、キュー、歩行間隔、ローカル通行を確認します。各呼び出しは Player.Walk 前に自分の sequence の Confirm／Deny 世代と Walker を保存し、後でその記録と Result を返します。Step と待機する StepControlled は他要求で上書きされた共有フィールドではなくこの組を比較し、プレイヤー／Walker が変わると一般的な失敗で待機を終了します。別の命令の応答はこの歩行を確認しません。移動しない回転は別扱いです。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteLegacyManualAlias

ExecuteLegacyManualAlias は bridge.Step(direction & 7, running != 0) を呼び、0/2/3/4/5/7 の結果全体を破棄して Unit を返します。1 回の歩行／回転で、経路ではありません。Step 内部の最大 10000 ミリ秒待機は残りますが、確認／拒否／タイムアウトのコードはスクリプトに返しません。

ExecuteLegacyManualAlias 原因 bridge.Step(direction&7,running!=0)、返されたものを破棄します 1/0。これは 1 つのステップであり、座標へのパスではありません。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteLegacyManualAlias`.

#### 2. Step

QueueStep はゲームスレッドでプレイヤー、接続、方向、キュー、歩行間隔、ローカル通行を確認します。各呼び出しは Player.Walk 前に自分の sequence の Confirm／Deny 世代と Walker を保存し、後でその記録と Result を返します。Step と待機する StepControlled は他要求で上書きされた共有フィールドではなくこの組を比較し、プレイヤー／Walker が変わると一般的な失敗で待機を終了します。別の命令の応答はこの歩行を確認しません。移動しない回転は別扱いです。

```text
0 / 2 / 3 / 4 / 5 / 7
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `Step`.

#### 3. QueueStep

QueueStep はゲームスレッドでプレイヤー、接続、方向、キュー、歩行間隔、ローカル通行を確認します。各呼び出しは Player.Walk 前に自分の sequence の Confirm／Deny 世代と Walker を保存し、後でその記録と Result を返します。Step と待機する StepControlled は他要求で上書きされた共有フィールドではなくこの組を比較し、プレイヤー／Walker が変わると一般的な失敗で待機を終了します。別の命令の応答はこの歩行を確認しません。移動しない回転は別扱いです。

```text
(Result, ConfirmGeneration, DenyGeneration, Walker)
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `QueueStep`.

ブランチは、UO.Step からの runtime 条件 MoveCheckStamina/MoveExitOnDisconnect/MoveOpenDoor を満たしていません。 bridge/Player.Walk本体とサーバーは引き続き動作を確認しています。


## 使用例

### 直接電話

```vb
# 直接電話
#
# Passes one step request directly to bridge.
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # Passes one step request directly to bridge.

    # Passes one step request directly to bridge.
    UO.Specmove(0)
End Sub
```

**パラメーターと実行の説明:**

- Passes one step request directly to bridge.

### 明示的なオプション

```vb
# 明示的なオプション
#
# Passes one step request directly to bridge.
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # ExecuteLegacyManualAlias 原因 bridge.Step(direction&7,running!=0)、その後破棄します
    # returned 1/0.これは 1 つのステップであり、座標へのパスではありません。

    # ExecuteLegacyManualAlias 原因 bridge.Step(direction&7,running!=0)、返されたものを破棄します 1/0。これは 1 つのステップであり、座標へのパスではありません。
    UO.Specmove(2, 1)
End Sub
```

**パラメーターと実行の説明:**

- ExecuteLegacyManualAlias 原因 bridge.Step(direction&7,running!=0)、返されたものを破棄します 1/0。これは 1 つのステップであり、座標へのパスではありません。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# Passes one step request directly to bridge.
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # ブランチは runtime 条件 MoveCheckStamina/MoveExitOnDisconnect/MoveOpenDoor を満たしていません。
    # UO.Step。 bridge/Player.Walk自体とサーバーはまだ動作をチェックしています。

    # ブランチは、UO.Step からの runtime 条件 MoveCheckStamina/MoveExitOnDisconnect/MoveOpenDoor を満たしていません。 bridge/Player.Walk本体とサーバーは引き続き動作を確認しています。
    Dim before = UO.GetX()
    UO.Specmove(2, 0)
    UO.Wait(500)
    UO.Print(UO.GetX() - before)
End Sub
```

**パラメーターと実行の説明:**

- ブランチは、UO.Step からの runtime 条件 MoveCheckStamina/MoveExitOnDisconnect/MoveOpenDoor を満たしていません。 bridge/Player.Walk本体とサーバーは引き続き動作を確認しています。

## 標準の移動速度

1 歩の最小間隔：徒歩時は歩行 400 ms、走行 200 ms。騎乗時は歩行 200 ms、走行 100 ms。

これはクライアントの標準制限であり、シャードの設定を自動検出した値ではありません。サーバーの速度モードと飛行は別途考慮されます。スクリプトのタイマーは移動を遅くできますが、この制限を下回ることはできません。

単歩、経路、Follow、マウス／キーボード、地図はキャラクターの移動キューを共有します。経路変更、方向転換、サーバーの位置補正でも、移動要求後に残っている待機時間は消えません。フレームが遅れても高速な連続送信で埋め合わせません。確認待ち、障害物、接続不良で移動が遅くなることがあります。

---

[ru](API-UO-Specmove) · [en](API-UO-Specmove-en) · [uk](API-UO-Specmove-uk) · [de](API-UO-Specmove-de) · [fr](API-UO-Specmove-fr) · [it](API-UO-Specmove-it) · [es](API-UO-Specmove-es) · [zh-tw](API-UO-Specmove-zh-tw) · [ja](API-UO-Specmove-ja) · [ko](API-UO-Specmove-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
