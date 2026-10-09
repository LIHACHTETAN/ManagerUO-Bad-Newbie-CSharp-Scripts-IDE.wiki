# UO.GetLayerCount

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

하나의 셀에 있는 비지구 기하학 기록을 계산합니다.

## 정확한 구문

```text
UO.GetLayerCount(X:Any, Y:Any, WorldNum:Any) -> Any
```

## 매개변수

- `X` — 검프의 위치가 아닌 현재 지도 셀의 세계 좌표 X입니다.
- `Y` — 현재 지도 셀의 세계 좌표 Y입니다.
- `WorldNum` — 카드/패싯 번호 UO.WorldNum()를 사용하세요. 현재 로드된 카드만 읽습니다.

## 반환값

Integer — GetStaticTiles가 수신한 세 쌍의 graphic/Z/hue 수입니다. 현재 클라이언트에서는 Static, Multi 및 Item가 고려됩니다. 동일한 높이의 여러 레코드가 별도로 계산됩니다. 빈 사각형/다른 카드는 0를 제공합니다. 이는 장비 레이어의 개수도 아니고, 층의 개수도 아니고, 고유 높이의 개수도 아니고, Boolean도 아닙니다.

## 동작

- 이 명령은 로컬 지도를 읽고 이동이나 target를 트리거하지 않습니다. 맵 크기를 벗어난 셀은 인접한 열의 셀로 대체되지 않습니다.
- Z, graphic/type의 높이, hue의 색상, 깃발 및 장비 레이어는 서로 다른 의미를 갖습니다. Null graphic 또는 Z=0는 유효한 데이터일 수 있습니다. 결과 양식을 확인하세요.
- 구성은 GetLayer 또는 ObjAtLayer가 아닌 ReadStaticsXY에 해당합니다. 이 클라이언트에는 동적 항목과 부품 Multi가 포함되어 있습니다. 원본 참고서인 Stealth에는 정적 카운터에 대한 설명이 나와 있습니다.

### 내부 기능: 호출부터 결과까지

이것은 실제 C# 클라이언트 메소드의 체인입니다. 내부 메소드의 이름은 추가 UO 명령이 아닙니다. 실행할 코드와 모든 지원 절차는 다음과 같습니다.

#### 1. ExecuteClientApiCompatibility

GetLayerCount 분기는 X/Y/WorldNum를 GetStaticTiles로 전달합니다.

플랫 int[]의 길이를 3로 나누고 Integer를 반환합니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. GetStaticTiles

게임 스레드에서 X/Y/map을 가져온 다음 Map.GetTile를 통해 셀 개체 목록을 반복합니다.

Static, Multi 및 Item에 대해 플랫 트리플 graphic/Z/hue를 반환합니다. 이는 현재 클라이언트의 확장입니다. 샘플에는 로드된 집 부분과 지상에 있는 항목이 포함되어 있지만 Land 및 Mobile는 ​​포함되지 않습니다. 맵 불일치로 인해 빈 배열이 생성됩니다.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetStaticTiles`.

#### 3. GetChunk2

맵 블록의 X/Y 및 load 플래그를 가져옵니다. 선형 인덱스를 계산하기 전에 두 축을 모두 확인합니다. 음수이고 너무 큰 좌표는 null를 제공합니다.

로드/재사용된 Chunk 또는 null를 반환합니다. load=true가 리소스에서 블록을 읽을 수 있는 경우; 콜드 리딩에는 엄격한 시간 보장이 없습니다.

Исходник проекта: `src/ClassicUO.Client/Game/Map/Map.cs`; функция `GetChunk2`.

읽기는 캐릭터를 이동시키거나 서버에 명령을 보내지 않습니다. 요청 간에 기하학이 변경됩니다. 결과 배열은 이 읽기의 결과이며 변경 사항에 대한 구독이 아닙니다.


## 예제

### 문자 아래의 레코드 수 계산

```vb
# 문자 아래의 레코드 수 계산
#
# 하나의 셀에 있는 비지구 기하학 기록을 계산합니다.
#
# Integer — GetStaticTiles가 수신한 세 쌍의 graphic/Z/hue 수입니다. 현재 클라이언트에서는 Static, Multi 및 Item가
# 고려됩니다. 동일한 높이의 여러 레코드가 별도로 계산됩니다. 빈 사각형/다른 카드는 0를 제공합니다. 이는 장비 레이어의 개수도 아니고, 층의 개수도 아니고, 고유
# 높이의 개수도 아니고, Boolean도 아닙니다.

SUB Main()
    # count — 셀 레코드 수; 1는 논리적 성공이 아닌 하나의 항목을 의미합니다.

    # count — 셀 레코드 수; 1는 논리적 성공이 아닌 하나의 항목을 의미합니다.
    VAR count = UO.GetLayerCount(UO.GetX(), UO.GetY(), UO.WorldNum())
    UO.Print('Tile records: ' + CStr(count))
END SUB
```

**매개변수 및 실행 설명:**

- count — 셀 레코드 수; 1는 논리적 성공이 아닌 하나의 항목을 의미합니다.

### 세 쌍둥이를 읽고 한 장의 그림으로 세기

```vb
# 세 쌍둥이를 읽고 한 장의 그림으로 세기
#
# 하나의 셀에 있는 비지구 기하학 기록을 계산합니다.
#
# Integer — GetStaticTiles가 수신한 세 쌍의 graphic/Z/hue 수입니다. 현재 클라이언트에서는 Static, Multi 및 Item가
# 고려됩니다. 동일한 높이의 여러 레코드가 별도로 계산됩니다. 빈 사각형/다른 카드는 0를 제공합니다. 이는 장비 레이어의 개수도 아니고, 층의 개수도 아니고, 고유
# 높이의 개수도 아니고, Boolean도 아닙니다.

SUB Main()
    # ReadStaticsXY는 플랫 Array(graphic, Z, hue)와 그 다음 세 개를 반환합니다.
    # 길이를 3로 나누면 하나의 스냅샷에 대한 기록이 카운트됩니다. 별도의 GetLayerCount는 나중에 세상이 바뀌면 다른 번호를 제공할 수 있습니다.

    # ReadStaticsXY는 플랫 Array(graphic, Z, hue)와 그 다음 세 개를 반환합니다.
    VAR tiles = UO.ReadStaticsXY(UO.GetX(), UO.GetY(), UO.WorldNum())
    VAR count = CInt(GetArrayLength(tiles) / 3)
    UO.Print('Records in this snapshot: ' + CStr(count))
END SUB
```

**매개변수 및 실행 설명:**

- ReadStaticsXY는 플랫 Array(graphic, Z, hue)와 그 다음 세 개를 반환합니다.
- 길이를 3로 나누면 하나의 스냅샷에 대한 기록이 카운트됩니다. 별도의 GetLayerCount는 나중에 세상이 바뀌면 다른 번호를 제공할 수 있습니다.

### 인접한 셀 확인

```vb
# 인접한 셀 확인
#
# 하나의 셀에 있는 비지구 기하학 기록을 계산합니다.
#
# Integer — GetStaticTiles가 수신한 세 쌍의 graphic/Z/hue 수입니다. 현재 클라이언트에서는 Static, Multi 및 Item가
# 고려됩니다. 동일한 높이의 여러 레코드가 별도로 계산됩니다. 빈 사각형/다른 카드는 0를 제공합니다. 이는 장비 레이어의 개수도 아니고, 층의 개수도 아니고, 고유
# 높이의 개수도 아니고, Boolean도 아닙니다.

SUB Main()
    # 기록이 없다고 해서 토지의 통행이 증명되는 것은 아닙니다. 녹음이 있다고 해서 그것이 벽이라는 것을 증명하는 것도 아니다.

    # 기록이 없다고 해서 토지의 통행이 증명되는 것은 아닙니다. 녹음이 있다고 해서 그것이 벽이라는 것을 증명하는 것도 아니다.
    VAR x = UO.GetX() + 1
    VAR y = UO.GetY()
    VAR count = UO.GetLayerCount(x, y, UO.WorldNum())
    IF count > 0 THEN
        UO.Print('Non-land geometry exists: ' + CStr(count))
    ELSE
        UO.Print('No loaded non-land records')
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 기록이 없다고 해서 토지의 통행이 증명되는 것은 아닙니다. 녹음이 있다고 해서 그것이 벽이라는 것을 증명하는 것도 아니다.

---

[ru](API-UO-GetLayerCount) · [en](API-UO-GetLayerCount-en) · [uk](API-UO-GetLayerCount-uk) · [de](API-UO-GetLayerCount-de) · [fr](API-UO-GetLayerCount-fr) · [it](API-UO-GetLayerCount-it) · [es](API-UO-GetLayerCount-es) · [zh-tw](API-UO-GetLayerCount-zh-tw) · [ja](API-UO-GetLayerCount-ja) · [ko](API-UO-GetLayerCount-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
