# UO.SetBadObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

다음 경로에서 제외하고 graphic 및 hue에 의해 선택된 로드된 월드 개체 주변의 셀 경로를 쿼리합니다.

## 정확한 구문

```text
UO.SetBadObject(ObjType:Any, Color:Any, Radius:Any) -> Unit
```

## 매개변수

- `ObjType` — Graphic/type 항목, 0..65535. 0xFFFF 또는 -1는 모든 유형을 허용합니다. 이는 특정 인스턴스의 serial가 아닙니다.
- `Color` — Hue 항목, 0..65535. 0xFFFF 또는 -1는 모든 색상을 허용합니다. 0는 정확히 hue 0를 의미합니다.
- `Radius` — 셀의 반경(0..255 포함) 0는 항목 셀을 제외합니다. R는 대각선 정사각형을 포함하여 주변의 정사각형 max(abs(dx),abs(dy)) <= R를 제외합니다.

## 반환값

Unit - 반환 값이 없습니다. 별도의 회선으로 전화하세요. 이것은 true/false도 아니고 단계 수도 아닙니다.

## 동작

- 매개변수는 필수입니다. 범위가 적절하지 않으면 숫자가 자동으로 잘리지 않고 스크립트 오류가 발생합니다.
- 규칙은 현재 runtime에 누적됩니다. 일치 규칙이 결합됩니다. 가장 큰 반경이 하나의 항목에 적용됩니다. ClearBadObjectList는 이러한 모든 규칙을 제거합니다.
- 클라이언트가 사용할 수 있는 문을 포함하여 Container=0로 로드된 동적 항목이 고려됩니다. 컨테이너 내부의 항목, NPC 및 맵 정적은 이 필터에 의해 선택되지 않습니다. 문자의 경우 avoidMobiles를 사용하고 개별 셀의 경우 SetBadLocation를 사용합니다.
- MoveXY/NewMoveXY/MoveXYZ/PMove 또는 GetPathArray/GetPathArray3D를 시작하면 규칙 및 항목 위치의 스냅샷이 생성됩니다. 세계와 목록을 추가로 변경해도 이 스냅샷은 변경되지 않습니다. 새로운 출시는 새로운 데이터를 받습니다.
- 필터는 서버에 아무 것도 보내지 않고 닫힌 컨테이너에 콘텐츠를 강제로 로드하지 않으며 수동 이동을 변경하지 않습니다. X/Y 규칙에는 Z에 대한 별도의 제한이 없습니다.
- 일반 클라이언트 host에서 이 상태 데이터는 manager.GetPersistentState에서 오며 같은 세계·프로필의 스크립트, 채팅, 매크로가 공유합니다. 한 스크립트의 전용 데이터가 아닙니다. 별도 프로세스나 명시적으로 독립된 InjectionRuntimeState는 다른 상태를 씁니다. 프로필 로드·정리로 상태가 바뀔 수 있으며 저장한 serial은 현재 세계에서 검증해야 합니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteClientApiCompatibility

다음 경로에서 제외하고 graphic 및 hue에 의해 선택된 로드된 세계 개체 주변의 셀 경로를 쿼리합니다.

등록된 양식:
```text
UO.SetBadObject(ObjType:Any, Color:Any, Radius:Any) -> Unit
```

매개변수는 필수입니다. 범위가 적절하지 않으면 숫자가 자동으로 잘리지 않고 스크립트 오류가 발생합니다.

테스트된 조각 C#:
```csharp
case "setbadobject":
                {
                    int type = ResolveType(arguments[0]), hue = Arg(1), radius = Arg(2);
                    if (type < -1 || type > ushort.MaxValue || hue < -1 || hue > ushort.MaxValue || radius < 0 || radius > byte.MaxValue)
                        throw new NativeSubrutineException("UO.SetBadObject requires type/color 0..65535 (or -1) and radius 0..255.");
                    state.BadObjects.Add(type + "," + hue + "," + radius);
                    return InjectionValue.Unit;
                }
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. ResolveType

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

규칙은 현재 runtime에 누적됩니다. 일치 규칙이 결합됩니다. 가장 큰 반경이 하나의 항목에 적용됩니다. ClearBadObjectList는 이러한 모든 규칙을 제거합니다.

테스트된 조각 C#:
```csharp
private int ResolveType(string type) => ResolveType(new InjectionValue(type));
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ResolveType`.

#### 3. ResolveType

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

클라이언트가 접근할 수 있는 문을 포함하여 Container=0로 로드된 동적 항목이 고려됩니다. 컨테이너 내부의 항목, NPC 및 맵 정적은 이 필터에 의해 선택되지 않습니다. 문자의 경우 avoidMobiles를 사용하고 개별 셀의 경우 SetBadLocation를 사용합니다.

테스트된 조각 C#:
```csharp
private int ResolveType(InjectionValue type)
        {
            if (type.Kind == InjectionValueKind.String && state.Types.TryGet(type.String, out int graphic))
                return graphic;
            return NumberConversions.ToInt(type);
        }
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ResolveType`.

#### 4. ResolveType

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

MoveXY/NewMoveXY/MoveXYZ/PMove 또는 GetPathArray/GetPathArray3D를 시작하면 규칙 및 항목 위치의 스냅샷이 생성됩니다. 세계와 목록을 추가로 변경해도 이 스냅샷은 변경되지 않습니다. 새로운 출시는 새로운 데이터를 받습니다.

테스트된 조각 C#:
```csharp
targetTypeValue,
                ResolveType(type),
                NumberConversions.ToInt(x),
                NumberConversions.ToInt(y),
                NumberConversions.ToInt(z)
            );
        }

        public int IsTargeting() => bridge.IsTargeting();

        public void CancelTarget()
        {
            var waitTargetQueue = bridge.GetWaitTargetQueue();
            if (waitTargetQueue.Length > 0 || bridge.IsTargeting() != 0)
            {
                bridge.CancelTarget();
                SystemMessage("Targeting cancelled");
            }
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ResolveType`.

#### 5. IsTargeting

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

필터는 서버에 아무 것도 보내지 않고 닫힌 컨테이너에 콘텐츠를 강제로 로드하지 않으며 수동 이동을 변경하지 않습니다. X/Y 규칙에는 Z에 대한 별도의 제한이 없습니다.

테스트된 조각 C#:
```csharp
public int IsTargeting() => Invoke(() => _world.TargetManager.IsTargeting ? 1 : 0);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `IsTargeting`.

#### 6. GetWaitTargetQueue

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

필터는 서버에 아무 것도 보내지 않고 닫힌 컨테이너에 콘텐츠를 강제로 로드하지 않으며 수동 이동을 변경하지 않습니다. X/Y 규칙에는 Z에 대한 별도의 제한이 없습니다.

테스트된 조각 C#:
```csharp
public int[] GetWaitTargetQueue() => _manager.GetPendingTargetSerials();
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetWaitTargetQueue`.

#### 7. CancelTarget

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

필터는 서버에 아무 것도 보내지 않고 닫힌 컨테이너에 콘텐츠를 강제로 로드하지 않으며 수동 이동을 변경하지 않습니다. X/Y 규칙에는 Z에 대한 별도의 제한이 없습니다.

테스트된 조각 C#:
```csharp
public void CancelTarget() => Invoke(() =>
        {
            _manager.ClearPendingTargets();
            _world.TargetManager.CancelTarget();
        });
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `CancelTarget`.

Unit - 반환 값이 없습니다. 별도의 회선으로 전화하세요. 이것은 true/false도 아니고 단계 수도 아닙니다.


## 예제

### 특정 유형의 객체 우회

```vb
# 특정 유형의 객체 우회
#
# 다음 경로에서 제외하고 로드된 세계 개체 주변의 셀 경로를 쿼리합니다.
# graphic 및 hue에 의해 선택되었습니다.
#
# Unit - 반환 값이 없습니다. 별도의 회선으로 전화하세요. 이것은 true/false도 아니고 숫자도 아닙니다.
# 단계.

SUB Main()
    # ObjType=0x398C - 예 graphic: 서버의 장애물 유형으로 교체합니다. Color=0xFFFF
    # 색상을 선택합니다. Radius=1는 일치하는 각 항목 주위의 정사각형 3×3를 제거합니다.
    # NewMoveXY는 callback 없이 timeout=5000를 사용하여 도보로 정확한 X/Y를 사용하여 동쪽으로 5개 셀로 이동합니다.
    # ms. ok=1는 목표 달성을 의미합니다. 0는 바이패스를 확인하지 않습니다.

    UO.SetBadObject(0x398C, 0xFFFF, 1)
    VAR ok = UO.NewMoveXY(UO.GetX() + 5, UO.GetY(), TRUE, 0, FALSE, 0, 5000)
    UO.Print(STR(ok))
END SUB
```

**매개변수 및 실행 설명:**

- ObjType=0x398C - 예 graphic: 서버의 장애물 유형으로 교체합니다. Color=0xFFFF는 모든 색상을 선택합니다. Radius=1는 일치하는 각 항목 주위의 정사각형 3×3를 제거합니다.
- NewMoveXY는 callback 없이 timeout=5000 ms를 사용하여 도보로 정확한 X/Y를 사용하여 동쪽으로 5개의 셀로 이동합니다. ok=1는 ​​목표 달성을 의미합니다. 0는 우회를 확인하지 않습니다.

### 움직임 없이 정확한 색상으로 경로 확인

```vb
# 움직임 없이 정확한 색상으로 경로 확인
#
# 다음 경로에서 제외하고 로드된 세계 개체 주변의 셀 경로를 쿼리합니다.
# graphic 및 hue에 의해 선택되었습니다.
#
# Unit - 반환 값이 없습니다. 별도의 회선으로 전화하세요. 이것은 true/false도 아니고 숫자도 아닙니다.
# 단계.

SUB Main()
    # Color=0x0044는 이 hue만 선택하고, Radius=0는 항목이 차지하는 셀만 제외합니다.
    # ClearBadObjectList는 이전 유형 및 색상 규칙을 제거합니다.
    # GetPathArray는 원점을 포함하여 [x,y,z] 레코드를 반환합니다. 빈 배열은 다음을 의미합니다.
    # 현재 제한 사항에 따라 전체 경로가 부족합니다. 캐릭터는 그대로 유지됩니다.

    UO.ClearBadObjectList()
    UO.SetBadObject(0x398C, 0x0044, 0)
    VAR path = UO.GetPathArray(UO.GetX() + 4, UO.GetY(), TRUE, 0)
    UO.Print("Path records: " + STR(GetArrayLength(path)))
END SUB
```

**매개변수 및 실행 설명:**

- Color=0x0044는 이 hue만 선택하고, Radius=0는 항목이 차지하는 셀만 제외합니다. ClearBadObjectList는 이전 유형 및 색상 규칙을 제거합니다.
- GetPathArray는 원점을 포함하여 [x,y,z] 레코드를 반환합니다. 빈 배열은 현재 제약 조건에 따라 전체 경로가 없음을 의미합니다. 캐릭터는 그대로 유지됩니다.

### 전 세계 모든 개체의 셀을 일시적으로 제외합니다.

```vb
# 전 세계 모든 개체의 셀을 일시적으로 제외합니다.
#
# 다음 경로에서 제외하고 로드된 세계 개체 주변의 셀 경로를 쿼리합니다.
# graphic 및 hue에 의해 선택되었습니다.
#
# Unit - 반환 값이 없습니다. 별도의 회선으로 전화하세요. 이것은 true/false도 아니고 숫자도 아닙니다.
# 단계.

SUB Main()
    # ObjType=-1 및 Color=-1 - 둘 다 wildcard입니다. Radius=0는 로드된 모든 항목의 셀을 제외합니다.
    # 하지만 NPC는 아니고 가방의 내용물도 아닙니다.
    # 정리는 향후 요청에 적용됩니다. 이미 수신된 path가 저장됩니다. 이것은 좌표 배열이고,
    # 활성 경로가 아닙니다.

    UO.SetBadObject(-1, -1, 0)
    VAR path = UO.GetPathArray(UO.GetX() + 2, UO.GetY(), TRUE, 0)
    UO.ClearBadObjectList()
    UO.Print(STR(GetArrayLength(path)))
END SUB
```

**매개변수 및 실행 설명:**

- ObjType=-1 및 Color=-1 - 둘 다 wildcard입니다. Radius=0는 ​​로드된 모든 월드 아이템의 셀을 제외하지만 NPC 및 가방의 내용물은 제외합니다.
- 정리는 향후 요청에 적용됩니다. 이미 수신된 path가 저장됩니다. 이는 활성 경로가 아닌 좌표 배열입니다.

---

[ru](API-UO-SetBadObject) · [en](API-UO-SetBadObject-en) · [uk](API-UO-SetBadObject-uk) · [de](API-UO-SetBadObject-de) · [fr](API-UO-SetBadObject-fr) · [it](API-UO-SetBadObject-it) · [es](API-UO-SetBadObject-es) · [zh-tw](API-UO-SetBadObject-zh-tw) · [ja](API-UO-SetBadObject-ja) · [ko](API-UO-SetBadObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
