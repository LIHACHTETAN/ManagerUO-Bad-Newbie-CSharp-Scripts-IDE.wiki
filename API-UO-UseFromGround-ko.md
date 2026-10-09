# UO.UseFromGround

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

지상/세계에서 주어진 graphic의 객체를 검색하여 즉시 적용시킵니다. 일반적으로 배낭을 여는 등 가까운 물체에 사용됩니다. 이 runtime의 중요한 기능: 검색은 FindType를 기반으로 하며 이러한 body를 사용하여 mobile를 찾을 수도 있습니다. 이것은 엄밀히 말하면 item-only 샘플이 아닙니다. 명시적인 반경과 가장 가까운 선택 항목이 있는 항목의 경우 UseType(..., ground, ...)를 사용합니다.

## 정확한 구문

```text
UO.UseFromGround(type:Any) -> Integer
UO.UseFromGround(type:Any, color:Any) -> Integer
```

## 매개변수

- `type` — 필수 graphic. 예를 들어 0x0E75는 배낭입니다. 숫자 또는 숫자 hex-문자열; 음수/0xFFFF - 모든 graphic. 0x0190(남성), 0x0191(여성)과 같은 신체 값은 mobile를 선택할 수 있습니다. type 품목으로 대체하지 마십시오. 이 양식에서는 두 가지 유형이 동시에 전송되지 않습니다.
- `color` — 선택 사항 hue, 기본값 -1(모든 것). 음수/0xFFFF - 모두, 0 - hue 0만. 다른 매개변수는 없습니다. container, distance, nearest 및 maxZ는 이 명령에 추가되지 않습니다.

## 반환값

Integer - 발견된 첫 번째 객체의 serial는 UseObject 또는 0에 전달됩니다. 이것은 graphic도 아니고 TRUE/FALSE도 아닌 객체의 개수가 아닙니다. 개체를 찾을 수 있지만 서버에서 해당 개체의 사용을 허용하지 않을 수 있습니다. id <> 0를 확인하고 예상되는 게임 효과를 별도로 확인하세요.

## 동작

- 현재 FindDistance 및 FindVertical를 사용하고 Ignore를 고려합니다. 검색 컨테이너는 ground로 고정되며 중첩된 콘텐츠는 탐색되지 않습니다. Mobiles는 self를 제외합니다. 생명/가시성/notoriety에는 별도의 제한이 없습니다.
- 모든 검색 일치 항목으로 FindItem/FindCount/GetFoundItems를 업데이트하지만 첫 번째 결과만 적용합니다. 가장 가까운 것이 보장되지는 않습니다. 월드 아이템은 mobiles 이전에 확인됩니다.
- 배낭에 있는 아이템을 집지 않고, 캐릭터를 움직이지 않으며, 서버 응답이나 target의 종료를 기다리지 않습니다. 일치하는 항목이 없으면 메시지를 인쇄합니다. 조치 없이 검색하려면 [UO.FindType](API-UO-FindType-ko)를 사용하세요.

### 내부 기능: 실행 순서

이 엔진의 구현은 아래에 설명되어 있습니다. 내부 메소드 이름은 추가 BASIC 명령이 아닙니다.

#### 1. UseFromGround

type, color, ground=1, default range 및 recursive=false를 bridge.FindType로 전송합니다.

0이 아닌 경우 serial는 UseObject를 호출하고 이 serial를 반환합니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `UseFromGround`.

#### 2. FindType

Find*를 재설정하고 월드 객체를 순회한 다음 동일한 필터를 사용하여 mobiles를 순회합니다.

모든 일치 항목을 기록하고 첫 번째 ID를 반환합니다.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `FindType`.

다음 도우미는 검색 설정을 일시적으로 변경하고 Finally로 복원합니다.


## 예제

### 누워있는 표준형 백팩을 엽니다.

```vb
# 누워있는 표준형 백팩을 엽니다.
#
# 지상/세계에서 주어진 graphic의 객체를 검색하여 즉시 적용시킵니다. 보통
# 예를 들어 배낭을 여는 등 근처에 있는 물체에 사용됩니다. 중요한 기능
# this runtime: 검색은 FindType를 기반으로 하며 이 body를 사용하여 mobile를 찾을 수도 있습니다. 그렇지 않다
# 엄격하게 item-only 샘플입니다. 명시적인 반경과 가장 가까운 선택 항목이 있는 항목의 경우 다음을 사용하세요.
# UseType(..., ground, ...).
#
# Integer - 발견된 첫 번째 객체의 serial는 UseObject 또는 0에 전달됩니다. 이것은 숫자가 아닙니다
# graphic 및 TRUE/FALSE가 아닌 개체입니다. 개체를 찾을 수 있지만 서버에서 이를 거부할 수 있습니다.
# 신청. id <> 0를 확인하고 예상되는 게임 효과를 별도로 확인하세요.

SUB Main()
    # type만 해당; 모든 hue. 현재 FindDistance/FindVertical가 사용됩니다. bag - ID 먼저
    # 결과이며 반드시 가장 가까운 것은 아닙니다. 콘텐츠는 서버에서 허용하는 경우에만 열립니다.

    VAR bag = UO.UseFromGround(0x0E75)
    IF bag <> 0 THEN
        UO.AddObject("ground_bag", bag)
    ELSE
        UO.Print("No loaded ground backpack matches the search settings")
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- type만 해당; 모든 hue. 현재 FindDistance/FindVertical가 사용됩니다. bag - 첫 번째 결과의 ID이며 반드시 가장 가까운 것은 아닙니다. 콘텐츠는 서버에서 허용하는 경우에만 열립니다.

### 원하는 색상의 배낭을 같은 높이로 옆에 놓으십시오.

```vb
SUB Main()
    VAR oldDistance = UO.FindDistance()
    VAR oldZ = UO.FindVertical()
    TRY
        UO.FindDistance(2)
        UO.FindVertical(0)
        # 0x0044는 수량이나 거리가 아닌 특정 hue입니다.
        VAR bag = UO.UseFromGround(0x0E75, 0x0044)
        IF bag <> 0 THEN
            UO.AddObject("colored_ground_bag", bag)
        END IF
    FINALLY
        UO.FindDistance(oldDistance)
        UO.FindVertical(oldZ)
    END TRY
END SUB
```

**매개변수 및 실행 설명:**

- 검색은 두 개의 셀과 동일한 Z로 제한됩니다. 색상 0x0044가 예시로 제공됩니다. 해당 색상을 아이템의 hue로 교체하세요. 오류가 있어도 설정이 복원됩니다.

### 명시적인 검색 반경을 갖춘 완전한 기능

```vb
FUNCTION OpenGroundBagWithin(radius)
    VAR previous = UO.FindDistance()
    TRY
        UO.FindDistance(radius)
        RETURN UO.UseFromGround(0x0E75, -1)
    FINALLY
        UO.FindDistance(previous)
    END TRY
END FUNCTION

SUB Main()
    VAR selected = OpenGroundBagWithin(2)
    IF selected <> 0 THEN
        # 다른 용기가 아닌 이 배낭의 창문을 본 후 제거하세요.
        WAIT(3000)
        UO.CloseClientUIWindow(3, selected)
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- radius는 세 번째 인수 UseFromGround가 아닌 FindDistance를 지정합니다. 3000 ms - 열기 확인이 아닌 예제를 볼 시간입니다. 창 유형 3 - 컨테이너. 이 검색 결과는 Find*에 남아 있습니다.

---

[ru](API-UO-UseFromGround) · [en](API-UO-UseFromGround-en) · [uk](API-UO-UseFromGround-uk) · [de](API-UO-UseFromGround-de) · [fr](API-UO-UseFromGround-fr) · [it](API-UO-UseFromGround-it) · [es](API-UO-UseFromGround-es) · [zh-tw](API-UO-UseFromGround-zh-tw) · [ja](API-UO-UseFromGround-ja) · [ko](API-UO-UseFromGround-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
