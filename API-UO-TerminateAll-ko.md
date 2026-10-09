# UO.TerminateAll

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

이 클라이언트에 대한 모든 활성 Basic 스크립트(개별 프로시저, 일반 스크립트, Autoload 및 내장 예제)의 비상 중지를 요청합니다. 파일 준비 및 디버거 재시작을 위해 대기 중인 프로시저를 포함하여 보류 중인 프로시저를 취소하여 중지된 후에는 실행되지 않도록 합니다.

## 정확한 구문

```text
UO.TerminateAll() -> Unit
```

## 매개변수

매개변수가 없습니다.

## 반환값

Unit: 결과가 없습니다. 이 명령은 모든 현재 실행 취소를 요청하고 자체적으로 취소되지 않은 경우 호출 코드에 제어를 반환합니다. 작업자 스레드는 취소 확인이 트리거된 후 정리됩니다.

## 동작

- 정확한 구문은 UO.TerminateAll()이며 이름 안에 공백이 없고 인수도 없습니다. UO.Terminate("all")는 호환 가능한 대체 항목으로 지원됩니다.
- 실행 중인 프로시저, 수동으로 일시 중지되고 중단점이 지정된 프로시저, 기본 제공 대기 및 등록된 지연 실행을 중지합니다. 일이 없을 때 다시 전화하는 것이 안전합니다.
- 지역 명소 및 자동 경로를 제거하면 해당 소유자가 고려됩니다. 중지된 스크립트의 나머지 경로는 게임 스레드에서 취소됩니다. 이를 대체한 사용자의 새 경로가 저장됩니다. 이미 전송된 모션 패키지는 취소되지 않습니다.
- 실행 중인 SUB에서 명령을 호출하면 이 SUB도 취소됩니다. TerminateAll() 이후의 줄은 실행되어서는 안 됩니다. 공유 클라이언트와 해당 네트워크 연결은 계속 작동합니다.
- 동시 실행 확인란은 명령을 차단하지 않습니다. 비상 키가 다른 SUB 실행에 의존하지 않도록 하려면 매크로 작업 Basic Command를 UO.TerminateAll() 텍스트와 함께 사용하세요.
- 명령은 이 클라이언트의 Basic 스크립트에 적용됩니다. Bad Newbie의 개별 AutoLoot/AutoBuy/AutoSell 서비스를 끄지 않으며 실행 중인 다른 클라이언트에 영향을 주지 않습니다.
- 취소는 이미 서버에 전송된 작업을 롤백하지 않습니다. 취소 지원이 없는 타사 네이티브 플러그인 코드는 스트림과 함께 안전하게 제거될 수 없습니다. 명령 실행 후 새로운 명시적 시작이 허용됩니다. 확인란을 활성화하면 정리가 완료될 때까지 대기하는 대신 시도를 건너뛰기 때문에 공간이 확보될 때까지 기다립니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. TerminateAll

이 클라이언트에 대한 모든 활성 Basic 스크립트(개별 프로시저, 일반 스크립트, Autoload 및 내장 예제)의 비상 중지를 요청합니다. 파일 준비 및 디버거 재시작을 위해 대기 중인 프로시저를 포함하여 보류 중인 프로시저를 취소하여 중지된 후에는 실행되지 않도록 합니다.

등록된 양식:
```text
UO.TerminateAll() -> Unit
```

정확한 구문은 UO.TerminateAll()이며 이름 안에 공백이 없고 인수도 없습니다. UO.Terminate("all")는 호환 가능한 대체 항목으로 지원됩니다.

테스트된 조각 C#:
```csharp
public void TerminateAll() => bridge.Terminate("all");
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `TerminateAll`.

#### 2. Terminate

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

실행 중인 프로시저, 수동으로 일시 중지되고 중단점이 지정된 프로시저, 기본 제공 대기 및 등록된 지연 실행을 중지합니다. 일이 없을 때 다시 전화하는 것이 안전합니다.

테스트된 조각 C#:
```csharp
public void Terminate(string subrutineName)
        {
            // Control operations must not wait on the game thread or a paused worker.
            _manager.TerminateProcedures(subrutineName);
            _cancellationToken.ThrowIfCancellationRequested();
        }
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `Terminate`.

Unit: 결과가 없습니다. 이 명령은 모든 현재 실행 취소를 요청하고 자체적으로 취소되지 않은 경우 호출 코드에 제어를 반환합니다. 작업자 스레드는 취소 확인이 트리거된 후 정리됩니다.


## 예제

### 일반 비상 키 할당

```text
UO.TerminateAll()
```

**매개변수 및 실행 설명:**

- 매개변수가 없습니다. Basic Command 작업을 사용하여 매크로에 행을 붙여넣고 편리한 키보드 단축키를 할당한 후 저장합니다.
- 이를 클릭하면 취소가 모든 스크립트에 직접 전송됩니다. 추가 SUB가 생성되지 않으므로 동시 프로시저를 비활성화해도 중지가 방해되지 않습니다.
- 표준 접두사 쉼표가 포함된 ,terminateall와 같은 명령을 채팅에서도 사용할 수 있습니다.

### 모든 스크립트가 작업 스크립트 내부를 확인하는 것을 중지합니다.

```vb
# 모든 스크립트가 작업 스크립트 내부를 확인하는 것을 중지합니다.
#
# 이 클라이언트의 모든 활성 Basic 스크립트의 비상 중지를 요청합니다.
# 절차, 일반 스크립트, Autoload 및 내장 예제. 보류 중인 출시 취소
# 파일을 준비하고 디버거를 다시 시작하기 위해 기다리는 루틴을 포함한 루틴
# 중지 후 시작되었습니다.
#
# Unit: 결과가 없습니다. 이 명령은 모든 현재 실행 취소를 요청하고 제어권을 반환합니다.
# 자체가 취소되지 않은 한 호출 코드에. 작업자 스레드는 다음 이후에 정리됩니다.
# 취소 확인을 시작합니다.

SUB Main()
    # TerminateAll에는 매개변수가 없습니다. 조건 UO.Dead()는 다음 캐릭터가 죽기 전에 캐릭터의 죽음을 확인합니다.
    # 반복.
    # 조건이 충족되면 현재 Main와 Basic의 나머지 실행이 모두 취소됩니다. 메시지 Print
    # 이 절차에 대한 코드는 중지 후에 중지되기 때문입니다.
    # WAIT(250)는 이 예에서 검사 사이의 일시 중지 250 밀리초를 지정합니다. 중지 명령이 아닙니다.
    # 일반 스크립트 일시 중지 기간을 변경합니다.

    VAR cycle
    FOR cycle = 1 TO 10
        IF UO.Dead() THEN
            UO.Print('Character is dead: stopping all Basic scripts')
            UO.TerminateAll()
        END IF
        # 여기에서 작업의 안전한 반복이 수행됩니다.
        WAIT(250)
    NEXT
END SUB
```

**매개변수 및 실행 설명:**

- TerminateAll에는 매개변수가 없습니다. UO.Dead() 조건은 다음 반복 전에 캐릭터의 죽음을 확인합니다.
- 조건이 충족되면 현재 Main와 Basic의 나머지 실행이 모두 취소됩니다. Print 메시지는 중지 앞에 위치합니다. 왜냐하면 그 이후에 이 프로시저에 대한 코드가 중지되기 때문입니다.
- WAIT(250)는 이 예에서 검사 사이의 일시 중지 250 밀리초를 지정합니다. stop 명령은 일반 스크립트 일시 중지 길이를 변경하지 않습니다.

### all와 호환되는 형상

```vb
# all와 호환되는 형상
#
# 이 클라이언트의 모든 활성 Basic 스크립트의 비상 중지를 요청합니다.
# 절차, 일반 스크립트, Autoload 및 내장 예제. 보류 중인 출시 취소
# 파일을 준비하고 디버거를 다시 시작하기 위해 기다리는 루틴을 포함한 루틴
# 중지 후 시작되었습니다.
#
# Unit: 결과가 없습니다. 이 명령은 모든 현재 실행 취소를 요청하고 제어권을 반환합니다.
# 자체가 취소되지 않은 한 호출 코드에. 작업자 스레드는 다음 이후에 정리됩니다.
# 취소 확인을 시작합니다.

# 이 대체 표기법은 하나의 매개변수 subrutineName="all"와 함께 UO.Terminate를 사용합니다.
# 이는 UO.TerminateAll()와 동일합니다.
# all 문자열은 선언해야 하는 프로시저의 이름이 아니라 특수 값입니다. 취소됨
# 그리고 EmergencyStop.
# 긴급 게임 키의 경우 첫 번째 예의 한 줄 명령을 사용합니다.
# 프로시저 EmergencyStop 자체에는 병렬 실행이 금지됩니다.

SUB EmergencyStop()
    UO.Print('Stopping all Basic scripts')
    UO.Terminate('all')
END SUB
```

**매개변수 및 실행 설명:**

- 이 대체 표기법은 하나의 매개변수 subrutineName="all"와 함께 UO.Terminate를 사용합니다. 이는 UO.TerminateAll()와 동일합니다.
- all 문자열은 선언해야 하는 프로시저의 이름이 아니라 특수 값입니다. EmergencyStop도 취소됩니다.
- 긴급 게임 키의 경우 첫 번째 예의 한 줄 명령을 사용합니다. 별도의 절차 EmergencyStop 자체에는 병렬 실행이 금지됩니다.

### 필요한 개체를 사용할 수 없게 되면 일반 작업을 중지합니다.

```vb
# 필요한 개체를 사용할 수 없게 되면 일반 작업을 중지합니다.
#
# 이 클라이언트의 모든 활성 Basic 스크립트의 비상 중지를 요청합니다.
# 절차, 일반 스크립트, Autoload 및 내장 예제. 보류 중인 출시 취소
# 파일을 준비하고 디버거를 다시 시작하기 위해 기다리는 루틴을 포함한 루틴
# 중지 후 시작되었습니다.
#
# Unit: 결과가 없습니다. 이 명령은 모든 현재 실행 취소를 요청하고 제어권을 반환합니다.
# 자체가 취소되지 않은 한 호출 코드에. 작업자 스레드는 다음 이후에 정리됩니다.
# 취소 확인을 시작합니다.

# GetSerial는 필요한 개체의 serial를 여기에 자체 배낭으로 저장합니다. Exists=0
# 이는 이 개체가 현재 클라이언트에 알려지지 않았음을 의미합니다.
# TerminateAll는 선택한 조건이 위반되는 경우에만 인수 없이 호출됩니다. 이 정책
# 이 백팩으로 작업하는 것뿐만 아니라 모든 절차를 중지합니다.
# 먼저 정지 이유가 표시됩니다. 취소 요청이 접수되면 현재 진행 중인 절차도 종료됩니다.
# 다음 행동은 믿을 수 없습니다.

SUB GuardBackpack()
    VAR bag = UO.GetSerial('backpack')
    IF UO.Exists(bag) = 0 THEN
        UO.Print('Required backpack is unavailable: stopping all scripts')
        UO.TerminateAll()
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- GetSerial는 필요한 개체의 serial를 여기에 자체 배낭으로 저장합니다. Exists=0는 이 개체가 현재 클라이언트에 알려지지 않았음을 의미합니다.
- TerminateAll는 선택한 조건이 위반되는 경우에만 인수 없이 호출됩니다. 이 정책은 특정 배낭에 대한 작업뿐만 아니라 모든 절차를 중지합니다.
- 먼저 정지 이유가 표시됩니다. 취소 요청이 접수되면 현재 진행 중인 절차도 종료됩니다. 다음 행동은 믿을 수 없습니다.

---

[ru](API-UO-TerminateAll) · [en](API-UO-TerminateAll-en) · [uk](API-UO-TerminateAll-uk) · [de](API-UO-TerminateAll-de) · [fr](API-UO-TerminateAll-fr) · [it](API-UO-TerminateAll-it) · [es](API-UO-TerminateAll-es) · [zh-tw](API-UO-TerminateAll-zh-tw) · [ja](API-UO-TerminateAll-ja) · [ko](API-UO-TerminateAll-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
