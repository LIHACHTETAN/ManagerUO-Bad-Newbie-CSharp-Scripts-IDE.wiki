# UO.GetSurfaceZ

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

셀 내 지표면의 평균 높이를 읽습니다.

## 정확한 구문

```text
UO.GetSurfaceZ(X:Any, Y:Any, WorldNum:Any) -> Any
```

## 매개변수

- `X` — 검프의 위치가 아닌 현재 지도 셀의 세계 좌표 X입니다.
- `Y` — 현재 지도 셀의 세계 좌표 Y입니다.
- `WorldNum` — 카드/패싯 번호 UO.WorldNum()를 사용하세요. 현재 로드된 카드만 읽습니다.

## 반환값

Integer - Land.AverageZ(음수 높이 및 0 포함) 지도/지면 또는 지도 불일치가 없으면 0가 반환되므로 이 값은 누락된 데이터를 0의 실제 높이와 구별하지 않습니다. 이것은 Boolean, 바닥 또는 가장 가까운 정적의 높이가 아닙니다.

## 동작

- 이 명령은 로컬 지도를 읽고 이동이나 target를 트리거하지 않습니다. 맵 크기를 벗어난 셀은 인접한 열의 셀로 대체되지 않습니다.
- Z, graphic/type의 높이, hue의 색상, 깃발 및 장비 레이어는 서로 다른 의미를 갖습니다. Null graphic 또는 Z=0는 유효한 데이터일 수 있습니다. 결과 양식을 확인하세요.

### 내부 기능: 호출부터 결과까지

이것은 실제 C# 클라이언트 메소드의 체인입니다. 내부 메소드의 이름은 추가 UO 명령이 아닙니다. 실행할 코드와 모든 지원 절차는 다음과 같습니다.

#### 1. ExecuteClientApiCompatibility

GetSurfaceZ 분기는 X/Y/WorldNum를 허용합니다.

동일한 이름의 bridge 메서드에서 Integer를 반환합니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. GetSurfaceZ

읽기를 게임 스트림으로 전송하고 현재 카드를 확인하고 Map.GetTile를 통해 Land를 찾습니다.

첫 번째 랜드의 AverageZ를 반환합니다. 0 데이터를 사용할 수 없는 경우. 여기서는 Item/Multi/Static 높이를 선택하지 않았습니다.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetSurfaceZ`.

#### 3. GetChunk2

맵 블록의 X/Y 및 load 플래그를 가져옵니다. 선형 인덱스를 계산하기 전에 두 축을 모두 확인합니다. 음수이고 너무 큰 좌표는 null를 제공합니다.

로드/재사용된 Chunk 또는 null를 반환합니다. load=true가 리소스에서 블록을 읽을 수 있는 경우; 콜드 리딩에는 엄격한 시간 보장이 없습니다.

Исходник проекта: `src/ClassicUO.Client/Game/Map/Map.cs`; функция `GetChunk2`.

읽기는 캐릭터를 이동시키거나 서버에 명령을 보내지 않습니다. 요청 간에 기하학이 변경됩니다. 결과 배열은 이 읽기의 결과이며 변경 사항에 대한 구독이 아닙니다.


## 예제

### 캐릭터 아래 평균 키

```vb
# 캐릭터 아래 평균 키
#
# 셀 내 지표면의 평균 높이를 읽습니다.
#
# Integer - Land.AverageZ(음수 높이 및 0 포함) 지도/지면 또는 지도 불일치가 없으면 0가 반환되므로 이 값은 누락된 데이터를 0의 실제 높이와
# 구별하지 않습니다. 이것은 Boolean, 바닥 또는 가장 가까운 정적의 높이가 아닙니다.

SUB Main()
    # 세 매개변수는 모두 지도의 현재 셀과 관련됩니다. z는 이동의 결과가 아닌 수치적 높이입니다.

    # 세 매개변수는 모두 지도의 현재 셀과 관련됩니다. z는 이동의 결과가 아닌 수치적 높이입니다.
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR map = UO.WorldNum()
    VAR z = UO.GetSurfaceZ(x, y, map)
    UO.Print('Average land Z: ' + CStr(z))
END SUB
```

**매개변수 및 실행 설명:**

- 세 매개변수는 모두 지도의 현재 셀과 관련됩니다. z는 이동의 결과가 아닌 수치적 높이입니다.

### 읽기 전에 토지 가용성을 확인하십시오

```vb
# 읽기 전에 토지 가용성을 확인하십시오
#
# 셀 내 지표면의 평균 높이를 읽습니다.
#
# Integer - Land.AverageZ(음수 높이 및 0 포함) 지도/지면 또는 지도 불일치가 없으면 0가 반환되므로 이 값은 누락된 데이터를 0의 실제 높이와
# 구별하지 않습니다. 이것은 Boolean, 바닥 또는 가장 가까운 정적의 높이가 아닙니다.

SUB Main()
    # 누락된 데이터를 0의 높이와 구별하려면 GetMapCell가 필요합니다. 지도는 두 번의 호출 사이에 계속 변경될 수 있습니다.

    # 누락된 데이터를 0의 높이와 구별하려면 GetMapCell가 필요합니다. 지도는 두 번의 호출 사이에 계속 변경될 수 있습니다.
    VAR x = UO.GetX() + 1
    VAR y = UO.GetY()
    VAR map = UO.WorldNum()
    VAR cell = UO.GetMapCell(x, y, map)
    IF GetArrayLength(cell) = 3 THEN
        UO.Print('Average: ' + CStr(UO.GetSurfaceZ(x, y, map)))
    ELSE
        UO.Print('No land data')
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 누락된 데이터를 0의 높이와 구별하려면 GetMapCell가 필요합니다. 지도는 두 번의 호출 사이에 계속 변경될 수 있습니다.

### 동쪽의 평균 높이 변화 표시

```vb
# 동쪽의 평균 높이 변화 표시
#
# 셀 내 지표면의 평균 높이를 읽습니다.
#
# Integer - Land.AverageZ(음수 높이 및 0 포함) 지도/지면 또는 지도 불일치가 없으면 0가 반환되므로 이 값은 누락된 데이터를 0의 실제 높이와
# 구별하지 않습니다. 이것은 Boolean, 바닥 또는 가장 가까운 정적의 높이가 아닙니다.

SUB Main()
    # 차이는 지구의 경사를 나타냅니다. 이 예에서는 아무것도 이동하지 않으며 경로를 계산하지도 않습니다.

    # 차이는 지구의 경사를 나타냅니다. 이 예에서는 아무것도 이동하지 않으며 경로를 계산하지도 않습니다.
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR map = UO.WorldNum()
    VAR a = UO.GetMapCell(x, y, map)
    VAR b = UO.GetMapCell(x + 1, y, map)
    IF GetArrayLength(a) = 3 AND GetArrayLength(b) = 3 THEN
        VAR difference = UO.GetSurfaceZ(x + 1, y, map) - UO.GetSurfaceZ(x, y, map)
        UO.Print('Average difference: ' + CStr(difference))
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 차이는 지구의 경사를 나타냅니다. 이 예에서는 아무것도 이동하지 않으며 경로를 계산하지도 않습니다.

---

[ru](API-UO-GetSurfaceZ) · [en](API-UO-GetSurfaceZ-en) · [uk](API-UO-GetSurfaceZ-uk) · [de](API-UO-GetSurfaceZ-de) · [fr](API-UO-GetSurfaceZ-fr) · [it](API-UO-GetSurfaceZ-it) · [es](API-UO-GetSurfaceZ-es) · [zh-tw](API-UO-GetSurfaceZ-zh-tw) · [ja](API-UO-GetSurfaceZ-ja) · [ko](API-UO-GetSurfaceZ-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
