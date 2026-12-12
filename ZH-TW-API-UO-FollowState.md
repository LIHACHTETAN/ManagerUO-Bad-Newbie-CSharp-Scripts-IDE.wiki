[Українська](API-UO-FollowState) · [Русский](RU-API-UO-FollowState) · [English](EN-API-UO-FollowState) · [Deutsch](DE-API-UO-FollowState) · [Français](FR-API-UO-FollowState) · [Italiano](IT-API-UO-FollowState) · [Español](ES-API-UO-FollowState) · [繁體中文](ZH-TW-API-UO-FollowState) · [日本語](JA-API-UO-FollowState) · [한국어](KO-API-UO-FollowState)

# UO.FollowState

[內部函式與原始程式碼](ZH-TW-Runtime-Movement-Internals#follow-state)

[UO API](ZH-TW-Runtime-API-Alphabetical-Index) · [UO.Follow](ZH-TW-UO-Topic-movement#uo-follow)

讀取目前這次腳本執行所擁有的 Follow 路線狀態。這是唯讀查詢。

## C# 簽章

```csharp
int UO.FollowState();
```

## 參數

無參數。

## 傳回值

- `0` — 目前這次腳本執行沒有啟用中的 Follow 路線。
- `1` — Follow 仍在執行。客戶端可能正在移動、規劃路線或等待繼續移動。
- `2` — 目前的路線正在繞過看不見的障礙物。

可送出下一步但有 2 秒無法將任何步伐加入傳送佇列時，重新規劃路線仍維持狀態 `1`。狀態 `2` 表示正在繞過看不見的障礙物。

傳回 `0` 時，請另外檢查角色的位置，以確認是否已抵達目的地。

## C# 範例

`UO.Follow` 會在背景啟動移動。腳本可用 `UO.FollowState()` 查詢移動狀態。

### 1. 輸出狀態

```csharp
UO.Print("FollowState = " + UO.FollowState());
```

### 2. 監看前往指定地點的路線

只需啟動一次前往目的地的 Follow。路線仍在執行時，用 `UO.FollowState()` 查詢狀態。

```csharp
if (UO.Follow(1430, 1660, "all", 1, false) == 0)
{
    UO.Print("Follow 啟動遭拒。");
    return;
}

int previous = 0;
for (int state = UO.FollowState(); state != 0; state = UO.FollowState())
{
    if (state == 2 && previous != 2)
        UO.Print("Follow 正在繞過看不見的障礙物。");

    previous = state;
    UO.Wait(100);
}

UO.Print("Follow 移動已結束。");
```

### 3. 停止 Follow

`UO.Follow(0)` 會停止 Follow 移動。

```csharp
if (UO.FollowState() != 0)
    UO.Follow(0);
```

## 相關指令

- [UO.Follow](ZH-TW-UO-Topic-movement#uo-follow)

<!-- SOURCE-HELPER-DOCUMENTATION -->
## 命令實作

原始碼片段 `InjectionApiUO.cs`.

```csharp INTERNALIMPLEMENTATION
            metadata.Add(new NativeSubrutineDefinition("UO.FollowState", 0,
                _ => new InjectionValue(bridge is IApiFollowStateBridge follow ? follow.FollowState() : 0),
                Array.Empty<string>(),
                new[] { "BRIDGE CONTRACT -> IApiFollowStateBridge.FollowState",
                    "RESULT -> 0 if no owned follow is active, 1 while active, 2 during hidden obstacle recovery" },
                InjectionValueKind.Integer));
```

- **呼叫或使用** · [`ClassicUOInjectionApiBridge.FollowState`](ZH-TW-Runtime-Movement-Internals#follow-bridge) → [`BadNewbieInjectionManager.GetFollowState`](ZH-TW-Runtime-Movement-Internals#follow-manager) → [`NativeFollowController.GetState`](ZH-TW-Runtime-Movement-Internals#follow-state)

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
