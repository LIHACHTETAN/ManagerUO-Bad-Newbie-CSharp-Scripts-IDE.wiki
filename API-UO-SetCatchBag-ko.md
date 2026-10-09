# UO.SetCatchBag

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

전송 자체에 다른 컨테이너가 지정되지 않은 경우 Grab를 통한 후속 전송을 위한 대상 컨테이너를 지정합니다. 현재 Basic runtime의 설정입니다. 팀은 자체적으로 아무것도 수거하지 않으며 수령한 품목의 자동 전송에 등록하지 않습니다.

## 정확한 구문

```text
UO.SetCatchBag() -> Unit
UO.SetCatchBag(container:Any) -> Unit
```

## 매개변수

- `container` — Serial 컨테이너, 저장된 이름은 "backpack" 또는 "my"입니다. 0는 할당을 취소합니다. 인수가 없으면 lastobject가 사용됩니다(재설정되지 않고 마지막으로 적용된 개체). 이름이 양수 serial로 확인되지 않으면 할당이 제거됩니다. 설치 자체에서는 마이그레이션할 개체의 서버 가용성과 적합성을 확인하지 않습니다.

## 반환값

Unit: 반환 값이 없습니다. VAR result = UO.SetCatchBag(...), IF UO.SetCatchBag(...)를 사용하거나 숫자 1를 확인으로 기대할 수 없습니다. 실제 이동은 Grab와 같은 별도의 명령으로 수행됩니다.

## 동작

- UO.SetCatchBag() 및 UO.SetReceivingContainer()는 인수 없이 다른 형식 값을 갖습니다. 첫 번째는 lastobject를 취하고 두 번째는 컨테이너를 재설정합니다.
- 명시적 재설정: UO.UnsetCatchBag(), UO.UnsetReceivingContainer() 또는 UO.SetCatchBag(0). 초기화 후 Grab는 별도의 용도 없이 배낭을 사용합니다.
- serial를 설치했다고 해서 서버가 해당 항목을 해당 위치에 배치하는 것을 허용하는 것은 아닙니다. 실제 전송 중에 거리, 유무 및 가용성이 확인됩니다.
- 일반 클라이언트 host에서 이 상태 데이터는 manager.GetPersistentState에서 오며 같은 세계·프로필의 스크립트, 채팅, 매크로가 공유합니다. 한 스크립트의 전용 데이터가 아닙니다. 별도 프로세스나 명시적으로 독립된 InjectionRuntimeState는 다른 상태를 씁니다. 프로필 로드·정리로 상태가 바뀔 수 있으며 저장한 serial은 현재 세계에서 검증해야 합니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteLegacyManualAlias

전송 자체에 다른 컨테이너가 지정되지 않은 경우 Grab를 통한 후속 전송을 위한 대상 컨테이너를 지정합니다. 현재 Basic runtime의 설정입니다. 팀은 자체적으로 아무것도 수거하지 않으며 수령한 품목의 자동 전송에 등록하지 않습니다.

등록된 양식:
```text
UO.SetCatchBag() -> Unit
UO.SetCatchBag(container:Any) -> Unit
```

UO.SetCatchBag() 및 UO.SetReceivingContainer()는 인수 없이 다른 형식 값을 갖습니다. 첫 번째는 lastobject를 취하고 두 번째는 컨테이너를 재설정합니다.

테스트된 조각 C#:
```csharp
case "setcatchbag":
                    SetReceivingContainer(arguments.Length > 0 ? arguments[0].ToString() : "lastobject");
                    break;
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteLegacyManualAlias`.

Unit: 반환 값이 없습니다. VAR result = UO.SetCatchBag(...), IF UO.SetCatchBag(...)를 사용하거나 숫자 1를 확인으로 기대할 수 없습니다. 실제 이동은 Grab와 같은 별도의 명령으로 수행됩니다.


## 예제

### 배낭을 명시적으로 할당하세요

```vb
# 배낭을 명시적으로 할당하세요
#
# 전송 자체에 전송이 없을 때 Grab를 통해 후속 전송을 위한 대상 컨테이너를 할당합니다.
# 다른 컨테이너가 지정되었습니다. 현재 Basic runtime의 설정입니다. 팀 자체는 아무것도 올리지 않습니다
# 받은 항목의 자동 전송을 구독하지 않습니다.
#
# Unit: 반환 값이 없습니다. VAR result = UO.SetCatchBag(...), IF를 사용할 수 없습니다.
# UO.SetCatchBag(...) 또는 1 번호가 확인될 때까지 기다립니다. 실제 움직임
# 별도의 명령(예: Grab)으로 실행됩니다.

SUB Main()
    # 단일 매개변수 container는 문자열 "backpack"를 수신합니다. Runtime는 serial에서 해결합니다.
    # 당신의 배낭.
    # 호출은 Unit를 반환하므로 VAR result 없이 별도의 줄에 작성됩니다. 메시지 Print
    # 항목 전송을 확인하는 것이 아니라 설정을 설명합니다.

    VAR destination = 'backpack'
    UO.SetCatchBag(destination)
    UO.Print('Receiving container: own backpack')
    # 그런 다음 필요한 항목에 대해 Grab를 호출할 수 있습니다.
    # 이 설정 자체는 항목을 이동하지 않습니다.
END SUB
```

**매개변수 및 실행 설명:**

- 단일 매개변수 container는 문자열 "backpack"를 수신합니다. Runtime는 배낭의 serial에서 허용합니다.
- 호출은 Unit를 반환하므로 VAR result 없이 별도의 줄에 작성됩니다. 메시지 Print는 설정을 설명하고 항목 전송을 확인하지 않습니다.

### 마지막으로 사용한 컨테이너 선택

```vb
# 마지막으로 사용한 컨테이너 선택
#
# 전송 자체에 전송이 없을 때 Grab를 통해 후속 전송을 위한 대상 컨테이너를 할당합니다.
# 다른 컨테이너가 지정되었습니다. 현재 Basic runtime의 설정입니다. 팀 자체는 아무것도 올리지 않습니다
# 받은 항목의 자동 전송을 구독하지 않습니다.
#
# Unit: 반환 값이 없습니다. VAR result = UO.SetCatchBag(...), IF를 사용할 수 없습니다.
# UO.SetCatchBag(...) 또는 1 번호가 확인될 때까지 기다립니다. 실제 움직임
# 별도의 명령(예: Grab)으로 실행됩니다.

SUB Main()
    # 이 오버로드에는 매개변수가 없습니다. 내부적으로 이름은 lastobject입니다.
    # 빈 괄호는 재설정을 의미하지 않습니다. 일반 더블로 적합한 용기를 미리 선택하세요
    # 실제 휴대가 가능한 가방의 가용성은 현재 게임 상태에 따라 달라집니다.

    # 시작하기 전에 게임에서 원하는 가방을 더블클릭하세요.
    # 마지막으로 사용한 물건은 이 가방이어야 합니다.
    UO.SetCatchBag()
    UO.Print('Destination taken from lastobject')
    # 후속 Grab는 이 할당을 사용합니다.
END SUB
```

**매개변수 및 실행 설명:**

- 이 오버로드에는 매개변수가 없습니다. 내부적으로 이름은 lastobject입니다.
- 빈 괄호는 재설정을 의미하지 않습니다. 간단히 두 번 클릭하여 적절한 컨테이너를 미리 선택하세요. 실제 휴대 가능한 가방 가용성은 게임의 현재 상태에 따라 다릅니다.

### 특정 serial를 설정한 다음 표준 할당을 반환합니다.

```vb
# 특정 serial를 설정한 다음 표준 할당을 반환합니다.
#
# 전송 자체에 전송이 없을 때 Grab를 통해 후속 전송을 위한 대상 컨테이너를 할당합니다.
# 다른 컨테이너가 지정되었습니다. 현재 Basic runtime의 설정입니다. 팀 자체는 아무것도 올리지 않습니다
# 받은 항목의 자동 전송을 구독하지 않습니다.
#
# Unit: 반환 값이 없습니다. VAR result = UO.SetCatchBag(...), IF를 사용할 수 없습니다.
# UO.SetCatchBag(...) 또는 1 번호가 확인될 때까지 기다립니다. 실제 움직임
# 별도의 명령(예: Grab)으로 실행됩니다.

SUB Main()
    # 첫 번째 호출에서 container=bag에는 hex 문자열 serial가 포함됩니다. 0x40001234 - 예, 필수입니다.
    # 자신의 가치로 바꾸십시오.
    # 두 번째 호출에서는 container=0가 할당 해제됩니다. 명시적 컨테이너가 없는 다음 Grab
    # 배낭을 사용하세요.
    # 재설정은 의도한 캐리 블록 뒤에 위치합니다. 설치 및 재설정이 반환되지 않습니다.
    # 결과적으로 물체를 스스로 움직이지 않습니다.

    # 대략적인 serial를 사용 가능한 가방의 serial로 교체하세요.
    VAR bag = '0x40001234'
    UO.SetCatchBag(bag)
    UO.Print('Configured destination: ' + bag)
    # 여기에 전송 명령이 전달됩니다.
    UO.SetCatchBag(0)
    UO.Print('Destination reset to the normal backpack fallback')
END SUB
```

**매개변수 및 실행 설명:**

- 첫 번째 호출에서 container=bag에는 hex 문자열 serial가 포함됩니다. 0x40001234는 예입니다. 이를 자신의 값으로 바꿔야 합니다.
- 두 번째 호출에서는 container=0가 할당 해제됩니다. 명시적인 컨테이너가 없는 다음 Grab는 배낭을 사용합니다.
- 재설정은 의도한 캐리 블록 뒤에 위치합니다. 설정 및 재설정은 결과를 반환하지 않으며 항목을 자체적으로 이동하지 않습니다.

---

[ru](API-UO-SetCatchBag) · [en](API-UO-SetCatchBag-en) · [uk](API-UO-SetCatchBag-uk) · [de](API-UO-SetCatchBag-de) · [fr](API-UO-SetCatchBag-fr) · [it](API-UO-SetCatchBag-it) · [es](API-UO-SetCatchBag-es) · [zh-tw](API-UO-SetCatchBag-zh-tw) · [ja](API-UO-SetCatchBag-ja) · [ko](API-UO-SetCatchBag-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
