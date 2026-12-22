[Українська](API-UO-LimitMove) · [Русский](RU-API-UO-LimitMove) · [English](EN-API-UO-LimitMove) · [Deutsch](DE-API-UO-LimitMove) · [Français](FR-API-UO-LimitMove) · [Italiano](IT-API-UO-LimitMove) · [Español](ES-API-UO-LimitMove) · [繁體中文](ZH-TW-API-UO-LimitMove) · [日本語](JA-API-UO-LimitMove) · [한국어](KO-API-UO-LimitMove)

# UO.LimitMove

[エントリーポイントの実装](JA-Runtime-Entry-Points#entry-uo-limitmove)

```csharp
int UO.LimitMove();
int UO.LimitMove(object? distance);
```

UO.LimitMove() は目的地までの最大タイル数を返します。UO.LimitMove(distance) は設定を変更して新しい値を返します。初期値は 2000。0 は距離制限なし、負数はエラーとなり設定を変更しません。

距離は max(abs(targetX-startX), abs(targetY-startY)) です。指定した目的地までの距離であり、迂回経路の長さではありません。明示した maxDistance、maxSteps、timeout は引き続き適用されます。

MoveXY、MoveXYZ、Follow、GetPathArray/GetPathArray3D、Manager のマップ移動に適用されます。ゲームウィンドウの有無にかかわらずマップを読み込みます。移動には有効なゲームセッションが必要で、壁や別マップへの移動を無視できません。

この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。

単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)も参照してください。

## 例

```csharp
int previousLimit = UO.LimitMove();
UO.LimitMove(2000);
UO.Print(UO.LimitMove().ToString());
```


```csharp
int previousLimit = UO.LimitMove();
try
{
    UO.LimitMove(6000);
    var route = UO.GetPathArray(5000, 1500, true, 1);
    UO.Print(route.Length.ToString());
}
finally
{
    UO.LimitMove(previousLimit);
}
```

## 内部関数

`InjectionRuntimeState.LimitMove` → `InjectionApiUO.MoveToCanonical` / `BuildPortablePath` → `ClassicUOInjectionApiBridge.MoveTo` → `Pathfinder.WalkTo`. `NativeFollowController` / `WorldMapController` → `Pathfinder.WalkTo`.

UO.LimitMove は目的地の距離を制限します。初期値 2000、0 は無制限です。4096 ステップ／ノード、10000 ノードの隠れた上限はありません。処理は分割され停止できます。GetPathArray は moveThroughNPC のスタミナ閾値と moveOpenDoor を使います。


```csharp
int savedLimit = UO.LimitMove();
try
{
    int applied = ApplyLimit(6000);
    UO.Print(applied.ToString());
}
finally { UO.LimitMove(savedLimit); }

int ApplyLimit(int distance)
{
    if (distance < 0) throw new ArgumentOutOfRangeException(nameof(distance));
    return UO.LimitMove(distance);
}
```

```csharp
UO.Print(new MovementLimits(UO).Current().ToString());

class MovementLimits(ClassicUO.CSharp.CSharpGameApi api)
{
    public int Current() => api.LimitMove();
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
## コマンドの実装

ソースコードの抜粋 `InjectionApiUO.cs`.

```csharp INTERNALIMPLEMENTATION
            for (int arity = 0; arity <= 1; arity++)
            {
                int count = arity;
                metadata.Add(new NativeSubrutineDefinition("UO.LimitMove", count,
                    values =>
                    {
                        if (count != 0)
                        {
                            int limit = NumberConversions.ToInt(values[0]);
                            if (limit < 0) throw new NativeSubrutineException("UO.LimitMove requires a non-negative tile distance; 0 means unlimited.");
                            state.LimitMove = limit;
                        }
                        return new InjectionValue(state.LimitMove);
                    }, count == 0 ? Array.Empty<string>() : new[] { "distance" },
                    new[] { "STATE -> InjectionRuntimeState.LimitMove; default 2000; 0 disables the distance bound",
                        "RESULT -> current maximum Chebyshev distance to a movement/pathfinding destination" }, InjectionValueKind.Integer));
            }
```

- **呼び出し先または参照先** · `InjectionRuntimeState.LimitMove` → `InjectionApiUO.MoveToCanonical` → `NativeFollowController.Start` → `NativeFollowController.StartAt` → `Pathfinder.WalkTo`

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
