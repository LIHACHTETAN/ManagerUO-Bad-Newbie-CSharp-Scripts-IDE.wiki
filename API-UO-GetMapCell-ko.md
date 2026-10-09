# UO.GetMapCell

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

하나의 지도 셀에서 graphic, 높이 및 토지 플래그를 읽습니다.

## 정확한 구문

```text
UO.GetMapCell(X:Any, Y:Any, WorldNum:Any) -> Any
```

## 매개변수

- `X` — 검프의 위치가 아닌 현재 지도 셀의 세계 좌표 X입니다.
- `Y` — 현재 지도 셀의 세계 좌표 Y입니다.
- `WorldNum` — 카드/패싯 번호 UO.WorldNum()를 사용하세요. 현재 로드된 카드만 읽습니다.

## 반환값

3개의 Integer 중 Array: [0] graphic/type 랜드, [1] 월드 Z 베이스 land, [2] 마이너 32 플래그 비트 tiledata. 접근할 수 없는 셀이나 다른 카드는 빈 Array를 제공합니다. 이것은 serial, Boolean 또는 Pascal record가 아닙니다. .Tile/.Z 필드를 사용하지 마세요. 필드 수는 GetArrayLength(cell)를 호출하세요.

## 동작

- 이 명령은 로컬 지도를 읽고 이동이나 target를 트리거하지 않습니다. 맵 크기를 벗어난 셀은 인접한 열의 셀로 대체되지 않습니다.
- Z, graphic/type의 높이, hue의 색상, 깃발 및 장비 레이어는 서로 다른 의미를 갖습니다. Null graphic 또는 Z=0는 유효한 데이터일 수 있습니다. 결과 양식을 확인하세요.

### 내부 기능: 호출부터 결과까지

이것은 실제 C# 클라이언트 메소드의 체인입니다. 내부 메소드의 이름은 추가 UO 명령이 아닙니다. 실행할 코드와 모든 지원 절차는 다음과 같습니다.

#### 1. ExecuteClientApiCompatibility

GetMapCell 분기는 세 개의 인수 X/Y/WorldNum를 가져와 이를 Integer로 변환합니다.

세 필드 모두의 순서를 유지하면서 int[]를 bridge.GetLandscapeTile에서 Array 스크립트 값으로 복사합니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. GetLandscapeTile

게임 스트림에서 Invoke를 통해 X/Y/카드를 받습니다. 지도가 일치하지 않으면 빈 int[]를 반환합니다. 그렇지 않으면 셀 목록에서 Land를 찾습니다.

[graphic, Z, flags32] 또는 빈 배열을 반환합니다. Z는 land의 베이스이고, flags32는 tiledata 비트의 하위 32입니다. GetSurfaceZ는 ​​AverageZ를 별도로 읽습니다.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetLandscapeTile`.

#### 3. GetChunk2

맵 블록의 X/Y 및 load 플래그를 가져옵니다. 선형 인덱스를 계산하기 전에 두 축을 모두 확인합니다. 음수이고 너무 큰 좌표는 null를 제공합니다.

로드/재사용된 Chunk 또는 null를 반환합니다. load=true가 리소스에서 블록을 읽을 수 있는 경우; 콜드 리딩에는 엄격한 시간 보장이 없습니다.

Исходник проекта: `src/ClassicUO.Client/Game/Map/Map.cs`; функция `GetChunk2`.

읽기는 캐릭터를 이동시키거나 서버에 명령을 보내지 않습니다. 요청 간에 기하학이 변경됩니다. 결과 배열은 이 읽기의 결과이며 변경 사항에 대한 구독이 아닙니다.


## 예제

### 캐릭터의 배경을 읽어보세요

```vb
# 캐릭터의 배경을 읽어보세요
#
# 하나의 지도 셀에서 graphic, 높이 및 토지 플래그를 읽습니다.
#
# 3개의 Integer 중 Array: [0] graphic/type 랜드, [1] 월드 Z 베이스 land, [2] 마이너 32 플래그 비트 tiledata. 접근할 수
# 없는 셀이나 다른 카드는 빈 Array를 제공합니다. 이것은 serial, Boolean 또는 Pascal record가 아닙니다. .Tile/.Z 필드를 사용하지
# 마세요. 필드 수는 GetArrayLength(cell)를 호출하세요.

SUB Main()
    # X/Y는 self에서 가져오고 WorldNum는 현재 카드입니다. cell는 한 통화의 모든 필드를 저장합니다.
    # 인덱스는 0로 시작합니다. cell[1]는 성공적인 검색을 나타내는 신호가 아니라 높이입니다. 인덱싱하기 전에 빈 배열을 확인합니다.

    # X/Y는 self에서 가져오고 WorldNum는 현재 카드입니다. cell는 한 통화의 모든 필드를 저장합니다.
    VAR cell = UO.GetMapCell(UO.GetX(), UO.GetY(), UO.WorldNum())
    IF GetArrayLength(cell) = 3 THEN
        UO.Print('Type: ' + CStr(cell[0]))
        UO.Print('Land Z: ' + CStr(cell[1]))
        UO.Print('Flags: ' + CStr(cell[2]))
    ELSE
        UO.Print('Map cell unavailable')
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- X/Y는 self에서 가져오고 WorldNum는 현재 카드입니다. cell는 한 통화의 모든 필드를 저장합니다.
- 인덱스는 0로 시작합니다. cell[1]는 성공적인 검색을 나타내는 신호가 아니라 높이입니다. 인덱싱하기 전에 빈 배열을 확인합니다.

### 인접한 두 셀 비교

```vb
# 인접한 두 셀 비교
#
# 하나의 지도 셀에서 graphic, 높이 및 토지 플래그를 읽습니다.
#
# 3개의 Integer 중 Array: [0] graphic/type 랜드, [1] 월드 Z 베이스 land, [2] 마이너 32 플래그 비트 tiledata. 접근할 수
# 없는 셀이나 다른 카드는 빈 Array를 제공합니다. 이것은 serial, Boolean 또는 Pascal record가 아닙니다. .Tile/.Z 필드를 사용하지
# 마세요. 필드 수는 GetArrayLength(cell)를 호출하세요.

SUB Main()
    # 두 번째 호출은 모두 동일한 카드를 사용하여 동쪽의 사각형을 읽습니다.
    # 지면 높이의 차이는 통행 가능성을 입증하지 못합니다. 벽, 정체 장치 및 기타 물체를 별도로 확인합니다.

    # 두 번째 호출은 모두 동일한 카드를 사용하여 동쪽의 사각형을 읽습니다.
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR map = UO.WorldNum()
    VAR here = UO.GetMapCell(x, y, map)
    VAR east = UO.GetMapCell(x + 1, y, map)
    IF GetArrayLength(here) = 3 AND GetArrayLength(east) = 3 THEN
        UO.Print('Land difference: ' + CStr(east[1] - here[1]))
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 두 번째 호출은 모두 동일한 카드를 사용하여 동쪽의 사각형을 읽습니다.
- 지면 높이의 차이는 통행 가능성을 입증하지 못합니다. 벽, 정체 장치 및 기타 물체를 별도로 확인합니다.

### 지구의 바닥과 평균 표면을 비교하세요

```vb
# 지구의 바닥과 평균 표면을 비교하세요
#
# 하나의 지도 셀에서 graphic, 높이 및 토지 플래그를 읽습니다.
#
# 3개의 Integer 중 Array: [0] graphic/type 랜드, [1] 월드 Z 베이스 land, [2] 마이너 32 플래그 비트 tiledata. 접근할 수
# 없는 셀이나 다른 카드는 빈 Array를 제공합니다. 이것은 serial, Boolean 또는 Pascal record가 아닙니다. .Tile/.Z 필드를 사용하지
# 마세요. 필드 수는 GetArrayLength(cell)를 호출하세요.

SUB Main()
    # GetMapCell는 Land.Z를 읽습니다. GetSurfaceZ는 Land.AverageZ를 읽습니다.
    # 두 값 모두 높이입니다. 경사진 곳에서는 다양할 수 있습니다. 이것은 집 바닥의 높이가 아닙니다.

    # GetMapCell는 Land.Z를 읽습니다. GetSurfaceZ는 Land.AverageZ를 읽습니다.
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR map = UO.WorldNum()
    VAR cell = UO.GetMapCell(x, y, map)
    IF GetArrayLength(cell) = 3 THEN
        VAR average = UO.GetSurfaceZ(x, y, map)
        UO.Print('Base: ' + CStr(cell[1]) + ', average: ' + CStr(average))
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- GetMapCell는 Land.Z를 읽습니다. GetSurfaceZ는 Land.AverageZ를 읽습니다.
- 두 값 모두 높이입니다. 경사진 곳에서는 다양할 수 있습니다. 이것은 집 바닥의 높이가 아닙니다.

---

[ru](API-UO-GetMapCell) · [en](API-UO-GetMapCell-en) · [uk](API-UO-GetMapCell-uk) · [de](API-UO-GetMapCell-de) · [fr](API-UO-GetMapCell-fr) · [it](API-UO-GetMapCell-it) · [es](API-UO-GetMapCell-es) · [zh-tw](API-UO-GetMapCell-zh-tw) · [ja](API-UO-GetMapCell-ja) · [ko](API-UO-GetMapCell-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
