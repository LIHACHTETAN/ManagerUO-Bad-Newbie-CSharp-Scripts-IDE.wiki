# UO.moveHiddenObstacleRadius

[내부 함수의 역할과 소스 코드](KO-Runtime-Movement-Internals#hidden-radius)

[Українська](API-UO-moveHiddenObstacleRadius) · [English](EN-API-UO-moveHiddenObstacleRadius) · [Русский](RU-API-UO-moveHiddenObstacleRadius) · [Deutsch](DE-API-UO-moveHiddenObstacleRadius) · [Français](FR-API-UO-moveHiddenObstacleRadius) · [Italiano](IT-API-UO-moveHiddenObstacleRadius) · [Español](ES-API-UO-moveHiddenObstacleRadius) · [繁體中文](ZH-TW-API-UO-moveHiddenObstacleRadius) · [日本語](JA-API-UO-moveHiddenObstacleRadius) · [한국어](KO-API-UO-moveHiddenObstacleRadius)

```csharp
int UO.moveHiddenObstacleRadius();
int UO.moveHiddenObstacleRadius(int cells);
```

## 매개변수

- `cells` — 칸 수를 나타내는 양의 정수입니다. 인수 없이 호출하면 반경을 읽습니다. 초기값은 10입니다.

## 반환값

int — 호출 후 현재 반경입니다.

## 동작

이동하기 전에 반경을 설정합니다. 거부된 발걸음의 출발 칸부터 계산하며 검색은 지도 경계 안에서 진행됩니다. 명령은 현재 실행의 설정을 변경합니다.

## 내부 호출

- `InjectionApiUO.Register` → `NumberConversions.ToInt` → `InjectionRuntimeState.MoveHiddenObstacleRadius`
- [`Pathfinder.GetHiddenRecoveryRadius(x, y)`](KO-Runtime-Movement-Internals#hidden-radius) ← `InjectionRuntimeState.MoveHiddenObstacleRadius`

[엔진 호출과 내부 함수](KO-Runtime-Call-Flow)

## 예제

### 반경을 읽고 임시로 변경하기

```csharp
int previousRadius = UO.moveHiddenObstacleRadius();
try
{
    int radius = UO.moveHiddenObstacleRadius(30);
    UO.Print(radius.ToString());
    UO.MoveXY(1200, 930, true, 1, true);
}
finally
{
    UO.moveHiddenObstacleRadius(previousRadius);
}
```

[UO.MoveXY](KO-UO-Topic-movement#uo-movexy) · [UO.MoveXYZ](KO-UO-Topic-movement#uo-movexyz) · [UO.FollowState](KO-API-UO-FollowState)
