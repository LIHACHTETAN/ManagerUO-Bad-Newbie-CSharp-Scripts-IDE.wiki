# UO.SetWalkUnmountTimer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

モード：徒歩での歩行。減速または標準速度への復帰のために間隔を設定します。標準の移動間隔より速くはできません。

## 正確な構文

```text
UO.SetWalkUnmountTimer(Value:Any) -> Unit
```

## パラメーター

- `Value` — 必須の整数ミリ秒、400..2000。ゼロや負数を含む下限未満の値は 400 に、2000 を超える値は 2000 になります。

## 戻り値

Unit：戻り値なし。独立した文として呼び出します。適用値は UO.GetWalkUnmountTimer() で確認できます。設定は一歩の移動確認ではありません。

## 動作

- このモードだけを変更し、残り三つには別の設定があります。呼び出し自体は移動、騎乗、歩行と走行の選択を行いません。
- このクライアントの手動移動、地図経路、スクリプトで共有される設定です。一時変更は保存して元に戻し、複数の処理から同時に変更しないでください。
- サーバーの速度モードや飛行状態も移動モードに影響します。障害物、旋回、確認応答や通信遅延で実際の所要時間は増えます。フレーム落ちを補う高速なパケット連送は行いません。
- 通常のクライアント host では、この状態データは manager.GetPersistentState から取得し、同じ世界・プロファイルのスクリプト、チャット、マクロで共有します。単一スクリプト専用ではありません。別プロセスや明示的に独立した InjectionRuntimeState は別状態です。プロファイルの読み込み・消去で置き換わり、保存した serial は現在の世界で確認が必要です。

### 内部関数：呼び出しから結果まで

モード：徒歩での歩行。減速または標準速度への復帰のために間隔を設定します。標準の移動間隔より速くはできません。

#### 1. ExecuteClientApiCompatibility

Value → ClampMoveTimer

Value を Integer に変換して範囲内に制限します。SetMovementTimers は四つの間隔をゲームスレッドへ渡し、ConfigureYokoMovementTimers が再度範囲を確認します。

プロジェクトのソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 関数 `ExecuteClientApiCompatibility`.

#### 2. SetMovementTimers

RunMount, RunUnmount, WalkMount, WalkUnmount

Value を Integer に変換して範囲内に制限します。SetMovementTimers は四つの間隔をゲームスレッドへ渡し、ConfigureYokoMovementTimers が再度範囲を確認します。

プロジェクトのソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 関数 `SetMovementTimers`.

#### 3. ConfigureYokoMovementTimers

100 / 200 / 200 / 400 .. 2000 ms

Value を Integer に変換して範囲内に制限します。SetMovementTimers は四つの間隔をゲームスレッドへ渡し、ConfigureYokoMovementTimers が再度範囲を確認します。

プロジェクトのソース: `src/ClassicUO.Client/Game/Data/MovementSpeed.cs`; 関数 `ConfigureYokoMovementTimers`.

#### 4. Walk

LastStepRequestTime

PlayerMobile.Walk は間隔、キュー制限、次の要求が許可される時刻を確認します。FPS が高くても間隔は短くなりません。設定自体は移動パケットを送りません。

プロジェクトのソース: `src/ClassicUO.Client/Game/GameObjects/PlayerMobile.cs`; 関数 `Walk`.

PlayerMobile.Walk は間隔、キュー制限、次の要求が許可される時刻を確認します。FPS が高くても間隔は短くなりません。設定自体は移動パケットを送りません。


## 使用例

### 標準速度に戻す

```vb
# 標準速度に戻す
#
# モード：徒歩での歩行。減速または標準速度への復帰のために間隔を設定します。標準の移動間隔より速くはできません。
#
# Unit：戻り値なし。独立した文として呼び出します。適用値は UO.GetWalkUnmountTimer() で確認できます。設定は一歩の移動確認ではありません。

SUB Main()
    # Value=400 ミリ秒でこのモードを標準に戻します。経路は開始せず、他のモードも変更しません。

    # Value=400 ミリ秒でこのモードを標準に戻します。経路は開始せず、他のモードも変更しません。
    UO.SetWalkUnmountTimer(400)
END SUB
```

**パラメーターと実行の説明:**

- Value=400 ミリ秒でこのモードを標準に戻します。経路は開始せず、他のモードも変更しません。

### 移動要求を一時的に遅くする

```vb
# 移動要求を一時的に遅くする
#
# モード：徒歩での歩行。減速または標準速度への復帰のために間隔を設定します。標準の移動間隔より速くはできません。
#
# Unit：戻り値なし。独立した文として呼び出します。適用値は UO.GetWalkUnmountTimer() で確認できます。設定は一歩の移動確認ではありません。

SUB Main()
    # Value=500 は 100 ミリ秒を追加します。Direction=2 は東、Running=FALSE です。障害物のない方向を選び、騎乗モードでは先に騎乗してください。Step の
    # 7 は確認済み要求または旋回だけの場合もあり、Boolean や別のマスへの移動の証明ではありません。FINALLY は正常終了またはエラー処理後に元の間隔へ戻します。

    # 移動要求を一時的に遅くする
    VAR previous = UO.GetWalkUnmountTimer()
    TRY
        UO.SetWalkUnmountTimer(500)
        # Direction=2, Running=FALSE; 7: confirmed / turn only.
        VAR result = UO.Step(2, FALSE)
        IF result <> 7 THEN
            UO.Print(CStr(result))
        END IF
    FINALLY
        UO.SetWalkUnmountTimer(previous)
    END TRY
END SUB
```

**パラメーターと実行の説明:**

- Value=500 は 100 ミリ秒を追加します。Direction=2 は東、Running=FALSE です。障害物のない方向を選び、騎乗モードでは先に騎乗してください。Step の 7 は確認済み要求または旋回だけの場合もあり、Boolean や別のマスへの移動の証明ではありません。FINALLY は正常終了またはエラー処理後に元の間隔へ戻します。

### 下限を確認する

```vb
# 下限を確認する
#
# モード：徒歩での歩行。減速または標準速度への復帰のために間隔を設定します。標準の移動間隔より速くはできません。
#
# Unit：戻り値なし。独立した文として呼び出します。適用値は UO.GetWalkUnmountTimer() で確認できます。設定は一歩の移動確認ではありません。

SUB Main()
    # Value=1 は 400 に制限されます。この例は移動要求を送らず、元の設定を復元します。

    # 下限を確認する
    VAR previous = UO.GetWalkUnmountTimer()
    TRY
        UO.SetWalkUnmountTimer(1)
        VAR applied = UO.GetWalkUnmountTimer()
        UO.Print(CStr(applied))
    FINALLY
        UO.SetWalkUnmountTimer(previous)
    END TRY
END SUB
```

**パラメーターと実行の説明:**

- Value=1 は 400 に制限されます。この例は移動要求を送らず、元の設定を復元します。

---

[ru](API-UO-SetWalkUnmountTimer) · [en](API-UO-SetWalkUnmountTimer-en) · [uk](API-UO-SetWalkUnmountTimer-uk) · [de](API-UO-SetWalkUnmountTimer-de) · [fr](API-UO-SetWalkUnmountTimer-fr) · [it](API-UO-SetWalkUnmountTimer-it) · [es](API-UO-SetWalkUnmountTimer-es) · [zh-tw](API-UO-SetWalkUnmountTimer-zh-tw) · [ja](API-UO-SetWalkUnmountTimer-ja) · [ko](API-UO-SetWalkUnmountTimer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
