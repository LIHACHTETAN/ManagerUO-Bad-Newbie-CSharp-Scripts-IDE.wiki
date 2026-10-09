# UO.WaitTargetObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

서버 시야에 대한 하나 또는 두 개의 연속 serial 응답을 준비합니다.

## 정확한 구문

```text
UO.WaitTargetObject(ObjID:Any) -> Unit
UO.WaitTargetObject(id1:String, id2:String) -> Unit
UO.WaitTargetObject(id:String) -> Unit
```

## 매개변수

- `id` — 항목이나 문자의 Serial/ID, 숫자 또는 hex/십진수 문자열, self/backpack/lasttarget/lastobject 또는 저장된 이름 AddObject. 이것은 type가 아닙니다. 명명된 개체에 작업을 수행하기 전에 Exists를 확인하십시오. 해결되지 않은 별칭은 serial 0를 제공합니다. 단일 인수는 하나의 목표를 지정합니다. 숫자 및 문자열 형식은 동일한 방식으로 TicksTarget를 업데이트합니다.
- `ObjID` — 항목이나 문자의 Serial/ID, 숫자 또는 hex/십진수 문자열, self/backpack/lasttarget/lastobject 또는 저장된 이름 AddObject. 이것은 type가 아닙니다. 명명된 개체에 작업을 수행하기 전에 Exists를 확인하십시오. 해결되지 않은 별칭은 serial 0를 제공합니다. 단일 인수는 하나의 목표를 지정합니다. 숫자 및 문자열 형식은 동일한 방식으로 TicksTarget를 업데이트합니다.
- `id1` — 항목이나 문자의 Serial/ID, 숫자 또는 hex/십진수 문자열, self/backpack/lasttarget/lastobject 또는 저장된 이름 AddObject. 이것은 type가 아닙니다. 명명된 개체에 작업을 수행하기 전에 Exists를 확인하십시오. 해결되지 않은 별칭은 serial 0를 제공합니다. 양식의 첫 번째 목표는 두 줄을 사용하는 것입니다.
- `id2` — 항목이나 문자의 Serial/ID, 숫자 또는 hex/십진수 문자열, self/backpack/lasttarget/lastobject 또는 저장된 이름 AddObject. 이것은 type가 아닙니다. 명명된 개체에 작업을 수행하기 전에 Exists를 확인하십시오. 해결되지 않은 별칭은 serial 0를 제공합니다. 양식의 두 번째 목적은 두 줄을 사용하는 것입니다. 다음 개별 범위에 적용됩니다.

## 반환값

Unit - 반환 값이 없습니다. 별도의 회선으로 전화하세요. true/false, serial 또는 type로 사용하지 마십시오. 호환 가능한 형식의 메타데이터 Any는 실제 결과 Unit를 변경하지 않습니다.

## 동작

- 팀은 대응만 준비합니다. 아이템, 스킬, 주문 자체를 사용하지 않습니다. 다음 서버 대상은 클라이언트 프레임을 처리할 때 준비된 대상을 받습니다.
- 연속 호출은 공통 클라이언트 대기열을 형성합니다. 객체와 좌표 대상은 한 번에 하나씩 처리됩니다. 로컬 선택 창 ClientRequest*/Info/container는 이를 소비하지 않습니다.
- CancelWaitTarget는 대기열을 지웁니다. TerminateAll는 완전히 청소합니다. 아직 실행 중인 프로시저를 중지하면 자체 보류 중인 응답도 무효화됩니다. 짧은 절차를 완료해도 일반적으로 준비된 대상이 취소되지 않습니다.
- 응답을 보내도 서버에서의 작업이 보장되지는 않습니다. 응답은 범위, 개체의 접근성, 가시성 및 작업 규칙을 확인합니다. 제어하려면 게임 결과와 로그를 사용하세요.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. WaitTargetObject

서버 시야에 대한 하나 또는 두 개의 연속 serial 응답을 준비합니다.

등록된 양식:
```text
UO.WaitTargetObject(id:String) -> Unit
UO.WaitTargetObject(ObjID:Any) -> Unit
UO.WaitTargetObject(id1:String, id2:String) -> Unit
```

팀은 대응만 준비합니다. 아이템, 스킬, 주문 자체를 사용하지 않습니다. 다음 서버 대상은 클라이언트 프레임을 처리할 때 준비된 대상을 받습니다.

테스트된 조각 C#:
```csharp
public void WaitTargetObject(string id) => WaitTargetObject(GetObject(id));
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `WaitTargetObject`.

#### 2. WaitTargetObject

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

연속 호출은 공통 클라이언트 대기열을 형성합니다. 객체와 좌표 대상은 한 번에 하나씩 처리됩니다. 로컬 선택 창 ClientRequest*/Info/container는 이를 소비하지 않습니다.

테스트된 조각 C#:
```csharp
public void WaitTargetObject(int id)
        {
            bridge.WaitTargetObject(id);
            ticksTarget = Timer();
        }
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `WaitTargetObject`.

#### 3. WaitTargetObject

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

CancelWaitTarget는 대기열을 지웁니다. TerminateAll는 완전히 청소합니다. 아직 실행 중인 프로시저를 중지하면 자체 보류 중인 응답도 무효화됩니다. 짧은 절차를 완료해도 일반적으로 준비된 대상이 취소되지 않습니다.

테스트된 조각 C#:
```csharp
public void WaitTargetObject(string id1, string id2) => WaitTargetObject(GetObject(id1), GetObject(id2));
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `WaitTargetObject`.

#### 4. WaitTargetObject

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

응답을 보내도 서버에서의 작업이 보장되지는 않습니다. 응답은 범위, 개체의 접근성, 가시성 및 작업 규칙을 확인합니다. 제어하려면 게임 결과와 로그를 사용하세요.

테스트된 조각 C#:
```csharp
public void WaitTargetObject(int id1, int id2)
        {
            bridge.WaitTargetObject(id1, id2);
            ticksTarget = Timer();
        }
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `WaitTargetObject`.

#### 5. ExecuteClientApiCompatibility

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

응답을 보내도 서버에서의 작업이 보장되지는 않습니다. 응답은 범위, 개체의 접근성, 가시성 및 작업 규칙을 확인합니다. 제어하려면 게임 결과와 로그를 사용하세요.

테스트된 조각 C#:
```csharp
case "waittargetobject": WaitTargetObject(Arg(0)); return InjectionValue.Unit;
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 6. WaitTargetObject

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

응답을 보내도 서버에서의 작업이 보장되지는 않습니다. 응답은 범위, 개체의 접근성, 가시성 및 작업 규칙을 확인합니다. 제어하려면 게임 결과와 로그를 사용하세요.

테스트된 조각 C#:
```csharp
public void WaitTargetObject(int id) => _manager.QueueTarget((uint)id, _cancellationToken);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `WaitTargetObject`.

#### 7. WaitTargetObject

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

응답을 보내도 서버에서의 작업이 보장되지는 않습니다. 응답은 범위, 개체의 접근성, 가시성 및 작업 규칙을 확인합니다. 제어하려면 게임 결과와 로그를 사용하세요.

테스트된 조각 C#:
```csharp
public void WaitTargetObject(int id1, int id2)
        {
            _manager.QueueTarget((uint)id1, _cancellationToken);
            _manager.QueueTarget((uint)id2, _cancellationToken);
        }
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `WaitTargetObject`.

Unit - 반환 값이 없습니다. 별도의 회선으로 전화하세요. true/false, serial 또는 type로 사용하지 마십시오. 호환 가능한 형식의 메타데이터 Any는 실제 결과 Unit를 변경하지 않습니다.


## 예제

### 기술을 미리 선택하세요

```vb
# 기술을 미리 선택하세요
#
# 서버 시야에 대한 하나 또는 두 개의 연속 serial 응답을 준비합니다.
#
# Unit - 반환 값이 없습니다. 별도의 회선으로 전화하세요. true/false로 사용하지 마십시오.
# serial 또는 type. 호환 가능한 형식의 메타데이터 Any는 실제 결과 Unit를 변경하지 않습니다.

SUB Main()
    # id="self" - 캐릭터의 serial. CancelWaitTarget는 이전에 준비된 답변을 제거합니다.
    # UseSkill는 스킬을 요청합니다. 그의 서버 시야는 준비된 목표를 받습니다.

    UO.CancelWaitTarget()
    UO.WaitTargetObject('self')
    UO.UseSkill('Anatomy')
END SUB
```

**매개변수 및 실행 설명:**

- id="self" - 캐릭터의 serial. CancelWaitTarget는 이전에 준비된 답변을 제거합니다.
- UseSkill는 스킬을 요청합니다. 그의 서버 시야는 준비된 목표를 받습니다.

### 숫자 serial로 알려진 개체를 선택합니다.

```vb
# 숫자 serial로 알려진 개체를 선택합니다.
#
# 서버 시야에 대한 하나 또는 두 개의 연속 serial 응답을 준비합니다.
#
# Unit - 반환 값이 없습니다. 별도의 회선으로 전화하세요. true/false로 사용하지 마십시오.
# serial 또는 type. 호환 가능한 형식의 메타데이터 Any는 실제 결과 Unit를 변경하지 않습니다.

SUB Main()
    # objectId - 예 serial: 귀하의 것으로 교체하세요. 이것은 graphic/type가 아닙니다.
    # 여기서 목표가 방금 준비되었습니다. 스크립트의 다음 단계에서는 다음 작업을 호출해야 합니다.
    # 정말 target를 기대하고 있습니다.

    VAR objectId = 0x40001234
    IF UO.Exists(objectId) THEN
        UO.WaitTargetObject(objectId)
        UO.Print('Object target prepared')
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- objectId - 예 serial: 귀하의 것으로 교체하세요. 이것은 graphic/type가 아닙니다.
- 여기서 목표가 방금 준비되었습니다. 스크립트의 다음 단계에서는 실제로 target를 예상하는 작업을 호출해야 합니다.

### 두 개의 시야: 첫 번째 물체와 두 번째 물체

```vb
# 두 개의 시야: 첫 번째 물체와 두 번째 물체
#
# 서버 시야에 대한 하나 또는 두 개의 연속 serial 응답을 준비합니다.
#
# Unit - 반환 값이 없습니다. 별도의 회선으로 전화하세요. true/false로 사용하지 마십시오.
# serial 또는 type. 호환 가능한 형식의 메타데이터 Any는 실제 결과 Unit를 변경하지 않습니다.

SUB Main()
    # source 및 destination는 AddObject의 사전 정의된 이름입니다. GetSerial는 행을 반환합니다.
    # id1/id2 모양에 적합합니다.
    # 첫 번째 서버 시력은 first를 사용하고 두 번째 서버 시력은 second를 사용합니다. 두 사람이 함께하는 행동에만 적합
    # 순차 광경; 다른 조치를 취하기 전에 불필요한 두 번째 대상을 제거하세요.

    VAR first = UO.GetSerial('source')
    VAR second = UO.GetSerial('destination')
    IF UO.Exists(first) AND UO.Exists(second) THEN
        UO.CancelWaitTarget()
        UO.WaitTargetObject(first, second)
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- source 및 destination는 AddObject의 사전 정의된 이름입니다. GetSerial는 id1/id2 형식에 적합한 행을 반환합니다.
- 첫 번째 서버 시력은 first를 사용하고 두 번째 서버 시력은 second를 사용합니다. 두 개의 연속 조준경을 사용하는 작업에만 적합합니다. 다른 조치를 취하기 전에 불필요한 두 번째 대상을 제거하세요.

---

[ru](API-UO-WaitTargetObject) · [en](API-UO-WaitTargetObject-en) · [uk](API-UO-WaitTargetObject-uk) · [de](API-UO-WaitTargetObject-de) · [fr](API-UO-WaitTargetObject-fr) · [it](API-UO-WaitTargetObject-it) · [es](API-UO-WaitTargetObject-es) · [zh-tw](API-UO-WaitTargetObject-zh-tw) · [ja](API-UO-WaitTargetObject-ja) · [ko](API-UO-WaitTargetObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
