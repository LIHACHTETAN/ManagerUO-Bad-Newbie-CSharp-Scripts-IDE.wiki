# UO.Dismount

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

현재 캐릭터가 탑승한 경우 해제를 요청합니다.

## 정확한 구문

```text
UO.Dismount() -> Unit
```

## 매개변수

매개변수가 없습니다.

## 반환값

Unit - 반환 값이 없습니다. 별도의 회선으로 호출하고 결과를 1/TRUE와 비교하지 마십시오. 서버가 응답한 후 25 레이어를 확인하세요.

## 동작

- 이 명령은 마우스 에뮬레이션 없이 UO(0x06) 프로토콜 개체를 사용하라는 요청을 보냅니다. 이는 공통 인터페이스 핸들러 double-click를 우회합니다. war mode에서는 요청이 공격으로 대체되지 않습니다.
- 마운트 상태는 25 레이어에서 읽습니다. 서버 데이터 이후에 변경됩니다. 명령에서 복귀해도 착륙/하차 완료가 확인되지 않습니다.
- 반복되는 mount/dismount 요청은 일시적으로 병합됩니다. 레이어가 변경되거나 문자가 변경되거나 5 초가 만료될 때까지 새 요청이 전송되지 않습니다. 이는 스크립트 간의 중복을 방지합니다.
- 캐릭터가 없거나, 게임이 종료되었거나, 죽은 캐릭터인 경우 요청이 전송되지 않습니다. 소유권, 가용성 및 좌석에 대한 최종 규칙은 서버에 의해 결정됩니다.
- 레이어 25가 비어 있으면 쿼리가 없으며 paperdoll가 열리지 않습니다. 유틸리티 boat item와 graphic 0x3E96는 이 팀의 일반 탈것으로 간주되지 않습니다.
- UO.Exec("dismount")는 동일한 처리기를 호출하고 동일한 재생 보호를 사용합니다. dismount 라인에서는 매개변수를 전달할 수 없습니다. 추가 인수로 인해 오류가 발생하고 요청을 보내지 않습니다.

### 내부 기능: 실행 순서

이 엔진의 구현은 아래에 설명되어 있습니다. 내부 메소드 이름은 추가 BASIC 명령이 아닙니다.

#### 1. ExecuteLegacyManualAlias

Dismount 분기는 전용 메서드 bridge.Dismount를 호출합니다.

공통 UseObject/GameActions.DoubleClick는 사용되지 않습니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. Dismount

게임 스트림 요청을 일반 BasicMountController로 전송합니다.

컨트롤러는 플레이어, 레이어, 대상 및 보류 중인 이전 요청을 확인합니다.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Dismount`.

#### 3. Request

유효한 요청의 경우 캐릭터/현재 레이어 및 시간을 기억합니다.

serial를 Send_DoubleClick(0x06 패키지 함수의 이름)에 전달합니다. 레이어 자체는 변경되지 않습니다.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/BasicMountController.cs`; функция `Request`.

아래 대기 예제는 시간이 제한되어 있으며 관찰 가능한 상태를 테스트합니다. 서버가 실패할 수 있습니다.


## 예제

### 분리 요청

```vb
# 분리 요청
#
# 현재 캐릭터가 탑승한 경우 해제를 요청합니다.
#
# Unit - 반환 값이 없습니다. 별도의 회선으로 호출하고 결과를 1/TRUE와 비교하지 마십시오. 서버가 응답한 후 25 레이어를 확인하세요.

SUB Main()
    # 매개변수가 없습니다. 반환 값도 없습니다.

    # 25 레이어가 비어 있으면 명령은 아무 것도 보내지 않습니다.
    UO.Dismount()
END SUB
```

**매개변수 및 실행 설명:**

- 매개변수가 없습니다. 반환 값도 없습니다.

### 요청하기 전에 마운트 항목의 가용성을 확인하십시오.

```vb
# 요청하기 전에 마운트 항목의 가용성을 확인하십시오.
#
# 현재 캐릭터가 탑승한 경우 해제를 요청합니다.
#
# Unit - 반환 값이 없습니다. 별도의 회선으로 호출하고 결과를 1/TRUE와 비교하지 마십시오. 서버가 응답한 후 25 레이어를 확인하세요.

SUB Main()
    # ridden - 레이어 항목의 ID이며 Mount를 다시 호출하는 대상이 아닙니다. Dismount는 인수를 0개 사용합니다.

    # ridden - 레이어 항목의 ID이며 Mount를 다시 호출하는 대상이 아닙니다. Dismount는 인수를 0개 사용합니다.
    VAR ridden = UO.ObjAtLayer(25)
    IF ridden = 0 THEN
        UO.Print("No loaded mount layer")
        RETURN
    END IF
    UO.Print("Mounted item ID: " + CStr(ridden))
    UO.Dismount()
END SUB
```

**매개변수 및 실행 설명:**

- ridden - 레이어 항목의 ID이며 Mount를 다시 호출하는 대상이 아닙니다. Dismount는 인수를 0개 사용합니다.

### 빈 레이어 대기 기능 완료

```vb
# 빈 레이어 대기 기능 완료
#
# 현재 캐릭터가 탑승한 경우 해제를 요청합니다.
#
# Unit - 반환 값이 없습니다. 별도의 회선으로 호출하고 결과를 1/TRUE와 비교하지 마십시오. 서버가 응답한 후 25 레이어를 확인하세요.

SUB Main()
    # Helper는 레이어가 이미 비어 있거나 예상 범위 내에서 비어 있는 경우 TRUE를 반환합니다. 요청은 하나만 보냅니다.
    # 이는 UO.Dismount의 반환 값이 아닌 서버 응답 후 클라이언트 상태를 확인하는 것입니다.

    # Helper는 레이어가 이미 비어 있거나 예상 범위 내에서 비어 있는 경우 TRUE를 반환합니다. 요청은 하나만 보냅니다.
    VAR dismounted = TryDismount()
    UO.Print("Mount layer empty: " + CStr(dismounted))
END SUB

FUNCTION TryDismount()
    IF UO.ObjAtLayer(25) = 0 THEN
        RETURN TRUE
    END IF
    UO.Dismount()
    VAR attempts = 0
    WHILE attempts < 20
        IF UO.ObjAtLayer(25) = 0 THEN
            RETURN TRUE
        END IF
        WAIT(50)
        attempts = attempts + 1
    WEND
    RETURN FALSE
END FUNCTION
```

**매개변수 및 실행 설명:**

- Helper는 레이어가 이미 비어 있거나 예상 범위 내에서 비어 있는 경우 TRUE를 반환합니다. 요청은 하나만 보냅니다.
- 이는 UO.Dismount의 반환 값이 아닌 서버 응답 후 클라이언트 상태를 확인하는 것입니다.

---

[ru](API-UO-Dismount) · [en](API-UO-Dismount-en) · [uk](API-UO-Dismount-uk) · [de](API-UO-Dismount-de) · [fr](API-UO-Dismount-fr) · [it](API-UO-Dismount-it) · [es](API-UO-Dismount-es) · [zh-tw](API-UO-Dismount-zh-tw) · [ja](API-UO-Dismount-ja) · [ko](API-UO-Dismount-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
