# UO.TargetToObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

이미 활성화된 서버 대상 serial에 즉시 응답합니다.

## 정확한 구문

```text
UO.TargetToObject(ObjID:Any) -> Unit
```

## 매개변수

- `ObjID` — 항목이나 문자의 Serial/ID, 숫자 또는 hex/십진수 문자열, self/backpack/lasttarget/lastobject 또는 저장된 이름 AddObject. 이것은 type가 아닙니다. 명명된 개체에 작업을 수행하기 전에 Exists를 확인하십시오. 해결되지 않은 별칭은 serial 0를 제공합니다.

## 반환값

Unit - 반환 값이 없습니다. 별도의 회선으로 전화하세요. true/false, serial 또는 type로 사용하지 마십시오. 호환 가능한 형식의 메타데이터 Any는 실제 결과 Unit를 변경하지 않습니다.

## 동작

- 활성 서버 커서가 없으면 아무 작업도 수행하지 않으며 지연된 응답을 생성하지 않습니다. 사전 준비에는 WaitTargetObject/WaitTargetTile/WaitTargetXYZ를 사용하세요.
- 로컬 ClientRequest* 및 기타 callback 조준경은 이 명령으로 처리되지 않습니다.
- 서버는 대상이 유효한지 여부를 확인합니다. 메모리에 없는 serial의 경우 ID는 그래픽/좌표 필드가 0인 상태로 전송됩니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteClientApiCompatibility

이미 활성화된 서버 대상 serial에 즉시 응답합니다.

등록된 양식:
```text
UO.TargetToObject(ObjID:Any) -> Unit
```

활성 서버 커서가 없으면 아무 작업도 수행하지 않으며 지연된 응답을 생성하지 않습니다. 사전 준비에는 WaitTargetObject/WaitTargetTile/WaitTargetXYZ를 사용하세요.

테스트된 조각 C#:
```csharp
case "targettoobject": bridge.TargetToObject(Arg(0)); return InjectionValue.Unit;
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. TargetToObject

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

로컬 ClientRequest* 및 기타 callback 조준경은 이 명령으로 처리되지 않습니다.

테스트된 조각 C#:
```csharp
public void TargetToObject(int id) => Invoke(() => _world.TargetManager.TargetServerObject(unchecked((uint)id)));
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `TargetToObject`.

Unit - 반환 값이 없습니다. 별도의 회선으로 전화하세요. true/false, serial 또는 type로 사용하지 마십시오. 호환 가능한 형식의 메타데이터 Any는 실제 결과 Unit를 변경하지 않습니다.


## 예제

### 답장하다 열린 시야

```vb
# 답장하다 열린 시야
#
# 이미 활성화된 서버 대상 serial에 즉시 응답합니다.
#
# Unit - 반환 값이 없습니다. 별도의 회선으로 전화하세요. true/false로 사용하지 마십시오.
# serial 또는 type. 호환 가능한 형식의 메타데이터 Any는 실제 결과 Unit를 변경하지 않습니다.

SUB Main()
    # 매개변수는 캐릭터 자체를 정의합니다.
    # 향후 범위 대기열에는 아무것도 추가되지 않습니다.

    IF UO.TargetPresent() THEN
        UO.TargetToObject('self')
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 매개변수는 캐릭터 자체를 정의합니다.
- 향후 범위 대기열에는 아무것도 추가되지 않습니다.

### 먼저 광경을 기다리세요

```vb
# 먼저 광경을 기다리세요
#
# 이미 활성화된 서버 대상 serial에 즉시 응답합니다.
#
# Unit - 반환 값이 없습니다. 별도의 회선으로 전화하세요. true/false로 사용하지 마십시오.
# serial 또는 type. 호환 가능한 형식의 메타데이터 Any는 실제 결과 Unit를 변경하지 않습니다.

SUB Main()
    # 3000 — 최대 대기 시간(밀리초); 시력이 요청한 작업을 수행해야 합니다.
    # 더 일찍.
    # 이 명령은 시야가 나타난 후에만 호출됩니다. 그런 다음 게임 작업이 종료될 수 있습니다.
    # 서버 장애.

    IF UO.WaitForTarget(3000) THEN
        UO.TargetToObject('self')
    ELSE
        UO.Print('Target timeout')
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 3000 — 최대 대기 시간(밀리초); 시야를 요청한 작업은 이전에 수행되어야 합니다.
- 이 명령은 시야가 나타난 후에만 호출됩니다. 게임 작업은 서버 오류로 끝날 수 있습니다.

### 지연된 응답이 있는지 확인

```vb
# 지연된 응답이 있는지 확인
#
# 이미 활성화된 서버 대상 serial에 즉시 응답합니다.
#
# Unit - 반환 값이 없습니다. 별도의 회선으로 전화하세요. true/false로 사용하지 마십시오.
# serial 또는 type. 호환 가능한 형식의 메타데이터 Any는 실제 결과 Unit를 변경하지 않습니다.

SUB Main()
    # CancelTarget는 이전 범위를 닫고 대기열을 지웁니다.
    # 새로운 범위가 없으면 도전은 기대를 불러일으키지 않습니다. 다른 경우 대기열 출력은 0로 유지됩니다.
    # 스크립트는 변경되지 않았습니다.

    UO.CancelTarget()
    UO.TargetToObject('self')
    UO.Print('Queued: ' + STR(UO.IsWaitTargetActive()))
END SUB
```

**매개변수 및 실행 설명:**

- CancelTarget는 이전 범위를 닫고 대기열을 지웁니다.
- 새로운 범위가 없으면 도전은 기대를 불러일으키지 않습니다. 다른 스크립트가 변경하지 않는 한 대기열 출력은 0로 유지됩니다.

---

[ru](API-UO-TargetToObject) · [en](API-UO-TargetToObject-en) · [uk](API-UO-TargetToObject-uk) · [de](API-UO-TargetToObject-de) · [fr](API-UO-TargetToObject-fr) · [it](API-UO-TargetToObject-it) · [es](API-UO-TargetToObject-es) · [zh-tw](API-UO-TargetToObject-zh-tw) · [ja](API-UO-TargetToObject-ja) · [ko](API-UO-TargetToObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
