# UO.GetPrice

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

serial 항목에 대해 클라이언트의 알려진 Item.Price를 읽습니다.

## 정확한 구문

```text
UO.GetPrice(ObjID:Any) -> Any
```

## 매개변수

- `ObjID` — Serial 개체 또는 지원되는 이름 self/backpack/lasttarget/저장된 개체; 숫자 문자열과 0x 문자열은 runtime에서 허용됩니다.

## 반환값

Integer - uint Item.Price를 int로 unchecked 변환합니다. 누락된 항목은 0를 제공합니다. 2147483647보다 높은 가격은 음수 int로 표시됩니다.

## 동작

- 팀은 벤더 제안을 요청하지 않습니다. 값은 클라이언트가 이전에 수신한 데이터에 따라 달라집니다. 0은 가격을 알 수 없거나 가격이 0이거나 품목이 없음을 나타낼 수 있습니다. 객체를 확인하려면 Exists를 사용하세요.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ExecuteClientApiCompatibility

serial 항목에 대해 클라이언트의 알려진 Item.Price를 읽습니다. 이 단계에서는 `GetPrice`가 호출됩니다. 팀은 벤더 제안을 요청하지 않습니다. 값은 클라이언트가 이전에 수신한 데이터에 따라 달라집니다. 0은 가격을 알 수 없거나 가격이 0이거나 품목이 없음을 나타낼 수 있습니다. 객체를 확인하려면 Exists를 사용하세요.

```csharp
case "getprice":
                    return new InjectionValue(bridge.GetPrice(Arg(0)));
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. GetPrice

`GetPrice` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public int GetPrice(int objectId) => Invoke(() => unchecked((int)(_world.Items.Get(unchecked((uint)objectId))?.Price ?? 0u)));
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetPrice`.

외부 명령의 결과: Integer - unchecked-uint Item.Price를 int로 변환합니다. 누락된 항목은 0를 제공합니다. 2147483647보다 높은 가격은 음수 int로 표시됩니다.


## 예제

### 선택한 품목의 가격

```vb
# 선택한 품목의 가격
#
# serial 항목에 대해 클라이언트의 알려진 Item.Price를 읽습니다.
#
# Integer - uint Item.Price를 int로 unchecked 변환합니다. 누락된 항목은 0를 제공합니다. 2147483647보다 높은 가격은 음수 int로
# 표시됩니다.

SUB Main()
    # 결과는 캐시된 Item.Price입니다.

    # 결과는 캐시된 Item.Price입니다.
    VAR item = UO.LastTarget()
    IF UO.Exists(item) THEN
        VAR price = UO.GetPrice(item)
        UO.Print(STR(price))
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 결과는 캐시된 Item.Price입니다.

### 제로 serial

```vb
# 제로 serial
#
# serial 항목에 대해 클라이언트의 알려진 Item.Price를 읽습니다.
#
# Integer - uint Item.Price를 int로 unchecked 변환합니다. 누락된 항목은 0를 제공합니다. 2147483647보다 높은 가격은 음수 int로
# 표시됩니다.

SUB Main()
    # 누락된 항목은 0를 제공합니다.

    # 누락된 항목은 0를 제공합니다.
    VAR price = UO.GetPrice(0)
    UO.Print(STR(price))
END SUB
```

**매개변수 및 실행 설명:**

- 누락된 항목은 0를 제공합니다.

### 가격 스냅샷

```vb
# 가격 스냅샷
#
# serial 항목에 대해 클라이언트의 알려진 Item.Price를 읽습니다.
#
# Integer - uint Item.Price를 int로 unchecked 변환합니다. 누락된 항목은 0를 제공합니다. 2147483647보다 높은 가격은 음수 int로
# 표시됩니다.

SUB Main()
    # 새로운 호출만이 모델을 다시 읽습니다. 일시 중지 자체는 가격을 요구하지 않습니다.

    # 새로운 호출만이 모델을 다시 읽습니다. 일시 중지 자체는 가격을 요구하지 않습니다.
    VAR item = UO.LastTarget()
    VAR before = UO.GetPrice(item)
    WAIT(500)
    VAR after = UO.GetPrice(item)
    UO.Print(STR(before)+' '+STR(after))
END SUB
```

**매개변수 및 실행 설명:**

- 새로운 호출만이 모델을 다시 읽습니다. 일시 중지 자체는 가격을 요구하지 않습니다.

---

[ru](API-UO-GetPrice) · [en](API-UO-GetPrice-en) · [uk](API-UO-GetPrice-uk) · [de](API-UO-GetPrice-de) · [fr](API-UO-GetPrice-fr) · [it](API-UO-GetPrice-it) · [es](API-UO-GetPrice-es) · [zh-tw](API-UO-GetPrice-zh-tw) · [ja](API-UO-GetPrice-ja) · [ko](API-UO-GetPrice-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
