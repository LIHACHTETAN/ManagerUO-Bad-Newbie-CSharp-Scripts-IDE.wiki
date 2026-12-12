[Українська](API-UO-FollowState) · [Русский](RU-API-UO-FollowState) · [English](EN-API-UO-FollowState) · [Deutsch](DE-API-UO-FollowState) · [Français](FR-API-UO-FollowState) · [Italiano](IT-API-UO-FollowState) · [Español](ES-API-UO-FollowState) · [繁體中文](ZH-TW-API-UO-FollowState) · [日本語](JA-API-UO-FollowState) · [한국어](KO-API-UO-FollowState)

# UO.FollowState

[内部関数の役割とソースコード](JA-Runtime-Movement-Internals#follow-state)

[UO API](JA-Runtime-API-Alphabetical-Index) · [UO.Follow](JA-UO-Topic-movement#uo-follow)

現在のスクリプト実行が開始した `UO.Follow` の状態を取得します。

## C# のシグネチャ

```csharp
int UO.FollowState();
```

## 引数

引数はありません。

## 戻り値

- `0` — 現在のスクリプト実行に属する有効な `Follow` はありません。
- `1` — 経路が有効です。経路の計算中、移動中、またはサーバーからの移動確認を待っている状態です。
- `2` — 現在の経路で、見えない障害物を迂回しています。

次の一歩を送信できる状態で 2 秒間、一歩も送信キューに入らずに経路を再計算する場合も、状態は `1` のままです。状態 `2` は見えない障害物を迂回していることを示します。

`0` が返ったときに到着を確認するには、キャラクターの座標と目的地までの許容距離を別途確認してください。

## スクリプト例

移動先には現在のマップ上の座標を指定してください。

### 1. 現在の状態を表示する

```csharp
UO.Print("FollowState = " + UO.FollowState());
```

### 2. 経路を開始して状態を確認する

指定地点への `UO.Follow` を一度だけ開始し、経路が終了するまで `UO.FollowState()` で状態を確認します。

```csharp
if (UO.Follow(1430, 1660, "all", 1, false) == 0)
{
    UO.Print("Follow を開始できませんでした。");
    return;
}

int previous = 0;
for (int state = UO.FollowState(); state != 0; state = UO.FollowState())
{
    if (state == 2 && previous != 2)
        UO.Print("見えない障害物を迂回しています。");

    previous = state;
    UO.Wait(100);
}

UO.Print("Follow が終了しました。");
```

### 3. Follow を停止する

`UO.Follow(0)` を呼び出すと経路を停止できます。

```csharp
if (UO.FollowState() != 0)
    UO.Follow(0);
```

## 関連コマンド

- [UO.Follow](JA-UO-Topic-movement#uo-follow)

<!-- SOURCE-HELPER-DOCUMENTATION -->
## コマンドの実装

ソースコードの抜粋 `InjectionApiUO.cs`.

```csharp INTERNALIMPLEMENTATION
            metadata.Add(new NativeSubrutineDefinition("UO.FollowState", 0,
                _ => new InjectionValue(bridge is IApiFollowStateBridge follow ? follow.FollowState() : 0),
                Array.Empty<string>(),
                new[] { "BRIDGE CONTRACT -> IApiFollowStateBridge.FollowState",
                    "RESULT -> 0 if no owned follow is active, 1 while active, 2 during hidden obstacle recovery" },
                InjectionValueKind.Integer));
```

- **呼び出し先または参照先** · [`ClassicUOInjectionApiBridge.FollowState`](JA-Runtime-Movement-Internals#follow-bridge) → [`BadNewbieInjectionManager.GetFollowState`](JA-Runtime-Movement-Internals#follow-manager) → [`NativeFollowController.GetState`](JA-Runtime-Movement-Internals#follow-state)

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
