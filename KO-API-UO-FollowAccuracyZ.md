# UO.FollowAccuracyZ

[진입점 구현](KO-Runtime-Entry-Points#entry-uo-followaccuracyz)

[Українська](API-UO-FollowAccuracyZ) · [English](EN-API-UO-FollowAccuracyZ) · [Русский](RU-API-UO-FollowAccuracyZ) · [Deutsch](DE-API-UO-FollowAccuracyZ) · [Français](FR-API-UO-FollowAccuracyZ) · [Italiano](IT-API-UO-FollowAccuracyZ) · [Español](ES-API-UO-FollowAccuracyZ) · [繁體中文](ZH-TW-API-UO-FollowAccuracyZ) · [日本語](JA-API-UO-FollowAccuracyZ) · [한국어](KO-API-UO-FollowAccuracyZ)

캐릭터나 NPC의 ID로 `Follow`할 때 허용할 최대 Z 높이 차이를 읽거나 설정합니다.

```csharp
int UO.FollowAccuracyZ();
int UO.FollowAccuracyZ(int accuracyZ);
```

## 매개변수

- `accuracyZ` — `0`부터 `255`까지의 정수입니다. `0`이면 높이가 같아야 합니다. 기본값은 `16`입니다.

## 반환값

인수가 없으면 현재 허용값을 읽습니다. 인수를 주면 허용값을 설정하고 새 값을 반환합니다.

## 동작

같은 스크립트 실행에서 이후에 ID로 시작하는 `Follow` 경로에 이 값이 적용됩니다. 이미 시작한 경로는 시작할 때의 값을 유지합니다. 좌표를 지정하는 `Follow`의 경우 숫자 Z는 정확한 높이를 요구하며 `"all"`은 도달 가능한 높이를 허용합니다. `distance`는 계속 X/Y 허용 범위를 설정합니다.

새 허용 오차를 현재 대상에 적용하려면 값을 설정하고 같은 ID로 `UO.Follow(serial, distance, running)`을 한 번 호출합니다. `0`부터 `255`까지의 범위를 벗어난 값은 스크립트 오류를 발생시키며 이전 허용 오차가 유지됩니다.

## 예제

```csharp
// Read and temporarily set the maximum Z difference for Follow by ID.
int savedAccuracyZ = UO.FollowAccuracyZ();
try
{
    UO.Print($"FollowAccuracyZ = {UO.FollowAccuracyZ(5)}");
}
finally
{
    UO.FollowAccuracyZ(savedAccuracyZ);
}
```

Z 허용값을 5로 설정한 `Follow`를 시작하려면 먼저 따라갈 캐릭터나 NPC를 선택합니다.

```csharp
int serial = UO.LastTarget();
if (serial != 0)
{
    UO.FollowAccuracyZ(5);
    UO.Print($"Follow = {UO.Follow(serial, 1, true)}");
}
```

[UO.Follow](KO-API-UO-Follow) · [UO.FollowState](KO-API-UO-FollowState)

<!-- SOURCE-HELPER-DOCUMENTATION -->
## 명령 구현

소스 코드 발췌 `InjectionApiUO.cs`.

```csharp INTERNALIMPLEMENTATION
            metadata.Add(new NativeSubrutineDefinition("UO.FollowAccuracyZ", 0,
                _ => new InjectionValue(state.FollowAccuracyZ), Array.Empty<string>(),
                new[] { "STATE -> InjectionRuntimeState.FollowAccuracyZ; default 16" },
                InjectionValueKind.Integer));
            metadata.Add(new NativeSubrutineDefinition("UO.FollowAccuracyZ", 1,
                values =>
                {
                    if (values[0].Kind != InjectionValueKind.Integer || values[0].Integer is < 0 or > 255)
                        throw new NativeSubrutineException("UO.FollowAccuracyZ requires an integer from 0 to 255.");
                    state.FollowAccuracyZ = values[0].Integer;
                    return new InjectionValue(state.FollowAccuracyZ);
                }, new[] { "accuracyZ" },
                new[] { "STATE -> InjectionRuntimeState.FollowAccuracyZ; applies to the next Follow by target ID" },
                InjectionValueKind.Integer));
```

- **호출하거나 사용함** · `InjectionRuntimeState.FollowAccuracyZ` → `NativeFollowController.Start`

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
