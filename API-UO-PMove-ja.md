# UO.PMove

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

30 秒の制限付きで、個別のキー ステップを介した X/Y への互換性のある移動コマンド。

## 正確な構文

```text
UO.PMove(targetX:Integer, targetY:Integer) -> Unit
UO.PMove(x:Integer, y:Integer, z:Integer) -> Unit
```

## パラメーター

- `targetX` — ターゲットワールド X。
- `x` — ターゲットワールド X。
- `targetY` — ターゲットワールド Y。
- `y` — ターゲットワールド Y。
- `z` — 3 番目の互換引数は受け入れられますが、無視されます。高さ調節にはMoveXYZを使用してください。

## 戻り値

Unit - 戻り値はありません。別の回線で電話してください。これは true/false ではなく、ステップ数でもありません。

## 動作

- これは、迂回路を完全に探索することなく、試行間に 75 ミリ秒の一時停止を挟んでターゲットに向かう単純な動きです。障害物のある新しいシナリオの場合は、NewMoveXY を使用します。
- 30 秒以内に正確な X/Y に到達しない場合、メッセージが表示されます。結果 Unit から成功を導き出すことはできません。座標を比較します。
- MoveOff はこのコマンドの主要なステップを無効にし、MoveOn は再び有効にします。動作をオフにしたPMoveでも限界まで待つことができます。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. PMove

30 秒の制限付きで、個別のキー ステップを介した X/Y への互換性のある移動コマンド。

登録フォーム:
```text
UO.PMove(targetX:Integer, targetY:Integer) -> Unit
UO.PMove(x:Integer, y:Integer, z:Integer) -> Unit
```

これは、迂回路を探すための本格的な探索を行わず、試行間に 75 ミリ秒の一時停止を挟んでターゲットに向かう単純な動きです。障害物のある新しいシナリオの場合は、NewMoveXY を使用します。

テストされたフラグメント C#:
```csharp
public void PMove(int x, int y, int z) => PMove(x, y);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `PMove`.

#### 2. PMove

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

30 秒以内に正確な X/Y に到達しない場合、メッセージが表示されます。結果 Unit から成功を導き出すことはできません。座標を比較します。

テストされたフラグメント C#:
```csharp
public void PMove(int targetX, int targetY)
        {
            var currentX = GetX();
            var currentY = GetY();
            var timeout = timeSource.Now.AddSeconds(30);

            while ((targetX != currentX || targetY != currentY) && timeSource.Now < timeout)
            {
                var direction = GetDirection(currentX, currentY, targetX, targetY);
                var key = GetKey(direction);

                bridge.MakeStepByKey(key);
                bridge.Wait(75);

                currentX = GetX();
                currentY = GetY();
            }

            if (targetX != currentX || targetY != currentY)
                SystemMessage("PMove stopped: destination was not reached in 30 seconds.");
        }
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `PMove`.

#### 3. MakeStepByKey

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

MoveOff はこのコマンドの主要なステップを無効にし、MoveOn は再び有効にします。動作をオフにしたPMoveでも限界まで待つことができます。

テストされたフラグメント C#:
```csharp
public void MakeStepByKey(int key)
        {
            if (!State.MoveEnabled)
            {
                return;
            }

            Direction? direction = key switch
            {
                33 => (Direction)0,
                39 => (Direction)1,
                34 => (Direction)2,
                40 => (Direction)3,
                35 => (Direction)4,
                37 => (Direction)5,
                36 => (Direction)6,
                38 => (Direction)7,
                >= 0 and <= 7 => (Direction)key,
                _ => null
            };
            if (direction.HasValue)
            {
                Invoke(() =>
                {
                    _manager.StopFollowing();
                    _world.Player?.Walk(direction.Value, false);
                });
            }
        }
        private const int STEP_QUEUE_GENERAL_ERROR = -1;
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `MakeStepByKey`.

#### 4. Wait

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

MoveOff はこのコマンドの主要なステップを無効にし、MoveOn は再び有効にします。動作をオフにしたPMoveでも限界まで待つことができます。

テストされたフラグメント C#:
```csharp
public void Wait(int ms)
        {
            if (ms <= 0)
            {
                _cancellationToken.ThrowIfCancellationRequested();
                return;
            }

            if (_cancellationToken.WaitHandle.WaitOne(ms))
            {
                _cancellationToken.ThrowIfCancellationRequested();
            }
        }
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `Wait`.

Unit - 戻り値はありません。別の回線で電話してください。これは true/false ではなく、ステップ数でもありません。


## 使用例

### 次の広場を通過

```vb
# 次の広場を通過
#
# 30 秒の制限付きで、個別のキー ステップを介した X/Y への互換性のある移動コマンド。
#
# Unit - 戻り値はありません。別の回線で電話してください。これは true/false ではなく、数字でもありません
# ステップ。

SUB Main()
    # x/y 目的地を設定します。 MoveOn はキーボードステップを有効にします。
    # PMove は数値を返しません。位置は個別に読み取られます。

    VAR x = UO.GetX() + 1
    VAR y = UO.GetY()
    UO.MoveOn()
    UO.PMove(x, y)
    UO.Print('X=' + STR(UO.GetX()))
END SUB
```

**パラメーターと実行の説明:**

- x/y 目的地を設定します。 MoveOn はキーボードステップを有効にします。
- PMove は数値を返しません。位置は個別に読み取られます。

### 結果を座標で確認する

```vb
# 結果を座標で確認する
#
# 30 秒の制限付きで、個別のキー ステップを介した X/Y への互換性のある移動コマンド。
#
# Unit - 戻り値はありません。別の回線で電話してください。これは true/false ではなく、数字でもありません
# ステップ。

SUB Main()
    # 1445/1690 をアクセス可能なポイントに置き換えます。
    # チェックでは両方の座標が比較されます。 Unit は IF UO.PMove(...) には適合しません。

    VAR x = 1445
    VAR y = 1690
    UO.PMove(x, y)
    IF UO.GetX() == x AND UO.GetY() == y THEN
        UO.Print('Exact XY reached')
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 1445/1690 をアクセス可能なポイントに置き換えます。
- チェックでは両方の座標が比較されます。 Unit は IF UO.PMove(...) には適合しません。

### 3番目の引数と互換性のある形式

```vb
# 3番目の引数と互換性のある形式
#
# 30 秒の制限付きで、個別のキー ステップを介した X/Y への互換性のある移動コマンド。
#
# Unit - 戻り値はありません。別の回線で電話してください。これは true/false ではなく、数字でもありません
# ステップ。

SUB Main()
    # X/Yは現在のものと一致するので行く必要はありません。
    # z=20 は無視され、最上階には上がりません。このためには、実際のポイントを含む MoveXYZ が必要です
    # 階段。

    UO.PMove(UO.GetX(), UO.GetY(), 20)
    UO.Print('Actual Z=' + STR(UO.GetZ()))
END SUB
```

**パラメーターと実行の説明:**

- X/Yは現在のものと一致するので行く必要はありません。
- z=20 は無視され、最上階には上がりません。このためには、実際のラダー ポイントを備えた MoveXYZ が必要です。

## 標準の移動速度

1 歩の最小間隔：徒歩時は歩行 400 ms、走行 200 ms。騎乗時は歩行 200 ms、走行 100 ms。

これはクライアントの標準制限であり、シャードの設定を自動検出した値ではありません。サーバーの速度モードと飛行は別途考慮されます。スクリプトのタイマーは移動を遅くできますが、この制限を下回ることはできません。

単歩、経路、Follow、マウス／キーボード、地図はキャラクターの移動キューを共有します。経路変更、方向転換、サーバーの位置補正でも、移動要求後に残っている待機時間は消えません。フレームが遅れても高速な連続送信で埋め合わせません。確認待ち、障害物、接続不良で移動が遅くなることがあります。

---

[ru](API-UO-PMove) · [en](API-UO-PMove-en) · [uk](API-UO-PMove-uk) · [de](API-UO-PMove-de) · [fr](API-UO-PMove-fr) · [it](API-UO-PMove-it) · [es](API-UO-PMove-es) · [zh-tw](API-UO-PMove-zh-tw) · [ja](API-UO-PMove-ja) · [ko](API-UO-PMove-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
