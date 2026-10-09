# UO.SetReceivingContainer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

향후 Grab에 대한 수신 컨테이너를 지정합니다.

## 정확한 구문

```text
UO.SetReceivingContainer() -> Unit
UO.SetReceivingContainer(id:Integer) -> Unit
UO.SetReceivingContainer(id:String) -> Unit
```

## 매개변수

- `id` — 선택적 serial/별칭. "my"/"backpack" - 현재 배낭. 양수 ID는 존재 여부를 확인하지 않고 저장됩니다. 0/음수/인수 없음은 설정을 지웁니다.

## 반환값

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- 문자열은 특수 my/backpack를 제외하고 GetObject가 허용됩니다. Bridge.SetReceivingContainer는 State.ReceivingContainer를 할당합니다. 이 호출로는 항목이 전송되지 않습니다.
- 클리어 후, Grab는 명시적인 목적 없이 배낭을 사용합니다. 긍정적인 ID 자체는 컨테이너가 로드되었거나 서버에 액세스할 수 있는지 확인하지 않습니다.
- 일반 클라이언트 host에서 이 상태 데이터는 manager.GetPersistentState에서 오며 같은 세계·프로필의 스크립트, 채팅, 매크로가 공유합니다. 한 스크립트의 전용 데이터가 아닙니다. 별도 프로세스나 명시적으로 독립된 InjectionRuntimeState는 다른 상태를 씁니다. 프로필 로드·정리로 상태가 바뀔 수 있으며 저장한 serial은 현재 세계에서 검증해야 합니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. SetReceivingContainer

향후 Grab에 대한 수신 컨테이너를 지정합니다.

문자열은 특수 my/backpack를 제외하고 GetObject가 허용됩니다. Bridge.SetReceivingContainer는 State.ReceivingContainer를 할당합니다. 이 호출로는 항목이 전송되지 않습니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `SetReceivingContainer`.

#### 2. SetReceivingContainer

문자열은 특수 my/backpack를 제외하고 GetObject가 허용됩니다. Bridge.SetReceivingContainer는 State.ReceivingContainer를 할당합니다. 이 호출로는 항목이 전송되지 않습니다.

클리어 후, Grab는 명시적인 목적 없이 배낭을 사용합니다. 긍정적인 ID 자체는 컨테이너가 로드되었거나 서버에 액세스할 수 있는지 확인하지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `SetReceivingContainer`.

#### 3. UnsetReceivingContainer

클리어 후, Grab는 명시적인 목적 없이 배낭을 사용합니다. 긍정적인 ID 자체는 컨테이너가 로드되었거나 서버에 액세스할 수 있는지 확인하지 않습니다.

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `UnsetReceivingContainer`.

클리어 후, Grab는 명시적인 목적 없이 배낭을 사용합니다. 긍정적인 ID 자체는 컨테이너가 로드되었거나 서버에 액세스할 수 있는지 확인하지 않습니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 향후 Grab에 대한 수신 컨테이너를 지정합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 향후 Grab에 대한 수신 컨테이너를 지정합니다.

    # 향후 Grab에 대한 수신 컨테이너를 지정합니다.
    UO.SetReceivingContainer("backpack")
End Sub
```

**매개변수 및 실행 설명:**

- 향후 Grab에 대한 수신 컨테이너를 지정합니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 향후 Grab에 대한 수신 컨테이너를 지정합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 문자열은 특수 my/backpack를 제외하고 GetObject가 허용됩니다. Bridge.SetReceivingContainer
    # State.ReceivingContainer를 할당합니다. 이 호출로는 항목이 전송되지 않습니다.

    # 문자열은 특수 my/backpack를 제외하고 GetObject가 허용됩니다. Bridge.SetReceivingContainer는 State.ReceivingContainer를 할당합니다. 이 호출로는 항목이 전송되지 않습니다.
    UO.SetReceivingContainer()
End Sub
```

**매개변수 및 실행 설명:**

- 문자열은 특수 my/backpack를 제외하고 GetObject가 허용됩니다. Bridge.SetReceivingContainer는 State.ReceivingContainer를 할당합니다. 이 호출로는 항목이 전송되지 않습니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 향후 Grab에 대한 수신 컨테이너를 지정합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 클리어 후, Grab는 명시적인 목적 없이 배낭을 사용합니다. 긍정적인 ID 자체는 그렇지 않습니다.
    # 컨테이너가 서버에 로드되었거나 액세스할 수 있는지 확인합니다.

    # 클리어 후, Grab는 명시적인 목적 없이 배낭을 사용합니다. 긍정적인 ID 자체는 컨테이너가 로드되었거나 서버에 액세스할 수 있는지 확인하지 않습니다.
    Dim bag = UO.GetSerial("lastcontainer")
    If UO.IsContainer(bag) Then
        UO.SetReceivingContainer(bag)
    End If
End Sub
```

**매개변수 및 실행 설명:**

- 클리어 후, Grab는 명시적인 목적 없이 배낭을 사용합니다. 긍정적인 ID 자체는 컨테이너가 로드되었거나 서버에 액세스할 수 있는지 확인하지 않습니다.

---

[ru](API-UO-SetReceivingContainer) · [en](API-UO-SetReceivingContainer-en) · [uk](API-UO-SetReceivingContainer-uk) · [de](API-UO-SetReceivingContainer-de) · [fr](API-UO-SetReceivingContainer-fr) · [it](API-UO-SetReceivingContainer-it) · [es](API-UO-SetReceivingContainer-es) · [zh-tw](API-UO-SetReceivingContainer-zh-tw) · [ja](API-UO-SetReceivingContainer-ja) · [ko](API-UO-SetReceivingContainer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
