[Українська](API-UO-FollowState) · [Русский](RU-API-UO-FollowState) · [English](EN-API-UO-FollowState) · [Deutsch](DE-API-UO-FollowState) · [Français](FR-API-UO-FollowState) · [Italiano](IT-API-UO-FollowState) · [Español](ES-API-UO-FollowState) · [繁體中文](ZH-TW-API-UO-FollowState) · [日本語](JA-API-UO-FollowState) · [한국어](KO-API-UO-FollowState)

# UO.FollowState

[내부 함수의 역할과 소스 코드](KO-Runtime-Movement-Internals#follow-state)

[UO API](KO-Runtime-API-Alphabetical-Index) · [UO.Follow](KO-UO-Topic-movement#uo-follow)

현재 실행 중인 스크립트가 시작한 `UO.Follow`의 상태를 조회합니다.

## C# 시그니처

```csharp
int UO.FollowState();
```

## 매개변수

인수 없이 호출합니다.

## 반환값

- `0` — 현재 스크립트 실행에 속한 활성 `Follow` 경로가 없습니다.
- `1` — 경로가 활성 상태입니다. 경로를 계산하거나 이동 중일 수 있으며, 서버의 이동 확인을 기다리고 있을 수도 있습니다.
- `2` — 현재 경로에서 보이지 않는 장애물을 우회하고 있습니다.

걸음을 보낼 수 있는 상태에서 2초 동안 전송 대기열에 걸음을 넣지 못해 경로를 다시 계산할 때도 상태는 `1`입니다. 상태 `2`는 보이지 않는 장애물을 우회 중임을 뜻합니다.

`0`이 반환되면 캐릭터 좌표와 목적지까지의 허용 거리를 별도로 확인해 도착 여부를 판단하세요.

## 스크립트 예제

이동할 지점은 현재 지도상의 좌표로 지정하세요.

### 1. 현재 상태 출력

```csharp
UO.Print("FollowState = " + UO.FollowState());
```

### 2. 경로를 시작하고 상태 확인

지정한 지점에 대해 `UO.Follow`를 한 번만 호출한 후, 경로가 끝날 때까지 `UO.FollowState()`로 상태를 확인합니다.

```csharp
if (UO.Follow(1430, 1660, "all", 1, false) == 0)
{
    UO.Print("Follow를 시작하지 못했습니다.");
    return;
}

int previous = 0;
for (int state = UO.FollowState(); state != 0; state = UO.FollowState())
{
    if (state == 2 && previous != 2)
        UO.Print("보이지 않는 장애물을 우회하고 있습니다.");

    previous = state;
    UO.Wait(100);
}

UO.Print("Follow가 종료되었습니다.");
```

### 3. Follow 중지

`UO.Follow(0)`을 호출하여 경로를 중지합니다.

```csharp
if (UO.FollowState() != 0)
    UO.Follow(0);
```

## 관련 명령

- [UO.Follow](KO-UO-Topic-movement#uo-follow)

<!-- SOURCE-HELPER-DOCUMENTATION -->
## 명령 구현

소스 코드 발췌 `InjectionApiUO.cs`.

```csharp INTERNALIMPLEMENTATION
            metadata.Add(new NativeSubrutineDefinition("UO.FollowState", 0,
                _ => new InjectionValue(bridge is IApiFollowStateBridge follow ? follow.FollowState() : 0),
                Array.Empty<string>(),
                new[] { "BRIDGE CONTRACT -> IApiFollowStateBridge.FollowState",
                    "RESULT -> 0 if no owned follow is active, 1 while active, 2 during hidden obstacle recovery" },
                InjectionValueKind.Integer));
```

- **호출하거나 사용함** · [`ClassicUOInjectionApiBridge.FollowState`](KO-Runtime-Movement-Internals#follow-bridge) → [`BadNewbieInjectionManager.GetFollowState`](KO-Runtime-Movement-Internals#follow-manager) → [`NativeFollowController.GetState`](KO-Runtime-Movement-Internals#follow-state)

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
