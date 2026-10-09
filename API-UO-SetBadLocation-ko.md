# UO.SetBadLocation

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

MoveXY, NewMoveXY, MoveXYZ, PMove 경로에 대해 금지된 셀 목록에 X/Y를 추가하고 GetPathArray/GetPathArray3D를 요청합니다.

## 정확한 구문

```text
UO.SetBadLocation(X:Any, Y:Any) -> Unit
```

## 매개변수

- `X` — 월드 X 제외 셀.
- `Y` — 월드 Y 제외 셀.

## 반환값

Unit - 반환 값이 없습니다. 별도의 회선으로 전화하세요. 이것은 true/false도 아니고 단계 수도 아닙니다.

## 동작

- 키는 카드가 없는 X/Y와 Z로 구성됩니다. 좌표는 0..65535 내의 정수여야 합니다. 범위를 벗어나면 스크립트 오류가 발생합니다.
- 호출 스크립트의 runtime에는 금지 사항이 적용됩니다. 새 경로나 요청은 이에 대한 스냅샷을 받습니다. 이미 실행 중인 경로는 내부 재계산을 포함하여 스냅샷을 저장합니다. 목록을 변경한 후 새로운 경로를 시작하세요.
- 이는 지도 변경이 아닙니다. 일반적인 수동 이동 및 기타 runtime 경로는 이 금지를 받지 않습니다. 금지로 표시되어 있어도 원래 사각형을 떠날 수 있습니다.
- 일반 클라이언트 host에서 이 상태 데이터는 manager.GetPersistentState에서 오며 같은 세계·프로필의 스크립트, 채팅, 매크로가 공유합니다. 한 스크립트의 전용 데이터가 아닙니다. 별도 프로세스나 명시적으로 독립된 InjectionRuntimeState는 다른 상태를 씁니다. 프로필 로드·정리로 상태가 바뀔 수 있으며 저장한 serial은 현재 세계에서 검증해야 합니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteClientApiCompatibility

MoveXY, NewMoveXY, MoveXYZ, PMove 경로에 대해 금지된 셀 목록에 X/Y를 추가하고 GetPathArray/GetPathArray3D를 요청합니다.

등록된 양식:
```text
UO.SetBadLocation(X:Any, Y:Any) -> Unit
```

키는 카드가 없는 X/Y와 Z로 구성됩니다. 좌표는 0..65535 내의 정수여야 합니다. 범위를 벗어나면 스크립트 오류가 발생합니다.

테스트된 조각 C#:
```csharp
case "setbadlocation":
                {
                    int x = Arg(0), y = Arg(1);
                    if (x < 0 || x > ushort.MaxValue || y < 0 || y > ushort.MaxValue)
                        throw new NativeSubrutineException("UO.SetBadLocation requires world X/Y in 0..65535.");
                    state.BadLocations.Add(x + "," + y);
                    return InjectionValue.Unit;
                }
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

Unit - 반환 값이 없습니다. 별도의 회선으로 전화하세요. 이것은 true/false도 아니고 단계 수도 아닙니다.


## 예제

### 계산에서 인접한 셀 제외

```vb
# 계산에서 인접한 셀 제외
#
# 다음 경로 MoveXY, NewMoveXY, MoveXYZ에 대해 금지된 셀 목록에 X/Y를 추가합니다.
# PMove 및 GetPathArray/GetPathArray3D를 요청합니다.
#
# Unit - 반환 값이 없습니다. 별도의 회선으로 전화하세요. 이것은 true/false도 아니고 숫자도 아닙니다.
# 단계.

SUB Main()
    # X/Y - 문자 동쪽 셀.
    # 순회가 가능하면 다른 전체 경로가 반환됩니다. 캐릭터가 움직이지 않습니다.

    UO.SetBadLocation(UO.GetX() + 1, UO.GetY())
    VAR path = UO.GetPathArray(UO.GetX() + 3, UO.GetY(), TRUE, 0)
    UO.Print(STR(GetArrayLength(path)))
END SUB
```

**매개변수 및 실행 설명:**

- X/Y - 문자 동쪽 셀.
- 순회가 가능하면 다른 전체 경로가 반환됩니다. 캐릭터가 움직이지 않습니다.

### 두 개의 셀 추가

```vb
# 두 개의 셀 추가
#
# 다음 경로 MoveXY, NewMoveXY, MoveXYZ에 대해 금지된 셀 목록에 X/Y를 추가합니다.
# PMove 및 GetPathArray/GetPathArray3D를 요청합니다.
#
# Unit - 반환 값이 없습니다. 별도의 회선으로 전화하세요. 이것은 true/false도 아니고 숫자도 아닙니다.
# 단계.

SUB Main()
    # 호출할 때마다 X/Y 쌍이 하나씩 추가됩니다.
    # 한 쌍을 반복한다고 해서 별도의 두 번째 금지 사항이 생성되지는 않습니다. Z는 매개변수가 아닙니다.

    UO.SetBadLocation(1445, 1690)
    UO.SetBadLocation(1445, 1691)
END SUB
```

**매개변수 및 실행 설명:**

- 호출할 때마다 X/Y 쌍이 하나씩 추가됩니다.
- 한 쌍을 반복한다고 해서 별도의 두 번째 금지 사항이 생성되지는 않습니다. Z는 매개변수가 아닙니다.

### 새로운 경로 이전에 애플리케이션 금지 해제

```vb
# 새로운 경로 이전에 애플리케이션 금지 해제
#
# 다음 경로 MoveXY, NewMoveXY, MoveXYZ에 대해 금지된 셀 목록에 X/Y를 추가합니다.
# PMove 및 GetPathArray/GetPathArray3D를 요청합니다.
#
# Unit - 반환 값이 없습니다. 별도의 회선으로 전화하세요. 이것은 true/false도 아니고 숫자도 아닙니다.
# 단계.

SUB Main()
    # ClearBadLocationList는 저장된 모든 쌍을 삭제합니다.
    # 자연 지도 장애물은 여전히 고려됩니다.

    UO.ClearBadLocationList()
    VAR path = UO.GetPathArray(UO.GetX() + 2, UO.GetY(), TRUE, 0)
    UO.Print(STR(GetArrayLength(path)))
END SUB
```

**매개변수 및 실행 설명:**

- ClearBadLocationList는 저장된 모든 쌍을 삭제합니다.
- 자연 지도 장애물은 여전히 고려됩니다.

---

[ru](API-UO-SetBadLocation) · [en](API-UO-SetBadLocation-en) · [uk](API-UO-SetBadLocation-uk) · [de](API-UO-SetBadLocation-de) · [fr](API-UO-SetBadLocation-fr) · [it](API-UO-SetBadLocation-it) · [es](API-UO-SetBadLocation-es) · [zh-tw](API-UO-SetBadLocation-zh-tw) · [ja](API-UO-SetBadLocation-ja) · [ko](API-UO-SetBadLocation-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
