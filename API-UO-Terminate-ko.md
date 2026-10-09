# UO.Terminate

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

Basic 절차에 대한 비상 정지를 요청합니다. 인수가 없으면 아직 중지되지 않은 마지막 실행 프로시저를 선택합니다. 이름을 사용하면 이 이름을 사용하는 모든 실행이 중지됩니다. harvest.sc::Main 형식의 정확한 키는 파일에서 특정 프로시저를 선택합니다. 일반적으로 모든 스크립트를 중지하기 위해 별도의 UO.TerminateAll()가 제공됩니다.

## 정확한 구문

```text
UO.Terminate() -> Unit
UO.Terminate(subrutineName:String) -> Unit
```

## 매개변수

- `subrutineName` — 선택적 문자열: 실행 중인 프로시저의 이름(예: Harvest) 또는 디렉토리의 정확한 키(예: harvest.sc::Main). 사례는 중요하지 않습니다. "all"는 모두 중지를 의미하며 UO.TerminateAll()와 동일합니다. 인수가 없는 것처럼 빈 문자열은 마지막으로 실행 중인 프로시저를 선택합니다. 알 수 없는 비어 있지 않은 이름은 아무것도 중지하지 않습니다.

## 반환값

Unit: 명령은 숫자를 반환하지 않으며 작업자 스레드가 완료될 때까지 기다리지 않습니다. 그녀는 즉시 취소를 요청합니다. 다음 취소 확인 시 실행이 중지됩니다. 일시정지, 중단점 및 내장된 대기가 중단됩니다. 취소 전에 이미 전달된 서버 작업은 롤백되지 않습니다.

## 동작

- UO.Terminate()는 이름, 편집기 줄, 마지막 작업 시간 또는 표시 순서가 아닌 실행 순서로 프로시저를 선택합니다. 일시 중지된 프로시저도 실행 중인 것으로 간주됩니다.
- 개별 실행이 선택됩니다. 중첩된 SUB/FUNCTION에 대한 일반 호출은 동일한 실행에서 작동합니다. 중지되면 전체 호출 체인이 종료됩니다. 이 명령은 Windows 클라이언트 또는 프로세스를 종료하지 않습니다.
- 이 런에 속한 로컬 목표가 지워지고 나머지 자동 경로가 취소됩니다. 모션 취소는 게임 스레드에서 수행됩니다. 경로가 이미 다른 실행이나 사용자로 대체된 경우 이전 소유자는 경로를 중지하지 않습니다. 서버로 전송된 단계는 회수되지 않습니다.
- 새로운 SUB StopLast()를 생성하고 여기에서 UO.Terminate()를 호출하면 StopLast 자체가 마지막 실행이 될 수 있습니다. 게임 단축키의 경우 UO.Terminate() 텍스트와 함께 매크로 작업 "Basic Command"를 사용합니다. 이러한 호출은 추가 절차를 실행하지 않고 직접 처리됩니다.
- 바인딩하려면 설정 → 매크로를 열고 매크로를 생성하고 Basic Command 작업을 선택하고 명령을 입력하고 키보드 단축키를 할당하고 저장합니다. 특정 절차의 경우 UO.Terminate("Harvest")를 입력합니다.
- 한 번의 동시 실행에 대한 설정이 활성화되면 명령을 계속 사용할 수 있습니다. 취소된 프로시저는 작업자 스레드가 지워진 후에만 공간을 확보합니다. 그 전에는 새로운 출시를 건너뜁니다.
- 이름으로 중지하면 해당 보류 중인 시작도 취소됩니다. 완료된 절차는 변경되지 않습니다. 클라이언트는 상태에 적합한 실행이 없다고 보고합니다. 취소를 지원하지 않는 타사 기본 플러그인에 대한 중단된 호출은 스레드를 강제로 종료해도 안전하게 중단될 수 없습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. Terminate

Basic 절차에 대한 비상 정지를 요청합니다. 인수가 없으면 아직 중지되지 않은 마지막 실행 프로시저를 선택합니다. 이름을 사용하면 이 이름을 사용하는 모든 실행이 중지됩니다. harvest.sc::Main 형식의 정확한 키는 파일에서 특정 프로시저를 선택합니다. 일반적으로 모든 스크립트를 중지하기 위해 별도의 UO.TerminateAll()가 제공됩니다.

등록된 양식:
```text
UO.Terminate() -> Unit
UO.Terminate(subrutineName:String) -> Unit
```

UO.Terminate()는 이름, 편집기 줄, 마지막 작업 시간 또는 표시 순서가 아닌 실행 순서로 프로시저를 선택합니다. 일시 중지된 프로시저도 실행 중인 것으로 간주됩니다.

테스트된 조각 C#:
```csharp
public void Terminate(string subrutineName) => bridge.Terminate(subrutineName);
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `Terminate`.

#### 2. Terminate

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

개별 실행이 선택됩니다. 중첩된 SUB/FUNCTION에 대한 일반 호출은 동일한 실행에서 작동합니다. 중지되면 전체 호출 체인이 종료됩니다. 이 명령은 Windows 클라이언트 또는 프로세스를 종료하지 않습니다.

테스트된 조각 C#:
```csharp
public void Terminate() => bridge.Terminate(string.Empty);
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `Terminate`.

#### 3. Terminate

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

이 런에 속한 로컬 목표가 지워지고 나머지 자동 경로가 취소됩니다. 모션 취소는 게임 스레드에서 수행됩니다. 경로가 이미 다른 실행이나 사용자로 대체된 경우 이전 소유자는 경로를 중지하지 않습니다. 서버로 전송된 단계는 회수되지 않습니다.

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

Unit: 명령은 숫자를 반환하지 않으며 작업자 스레드가 완료될 때까지 기다리지 않습니다. 그녀는 즉시 취소를 요청합니다. 다음 취소 확인 시 실행이 중지됩니다. 일시정지, 중단점 및 내장된 대기가 중단됩니다. 취소 전에 이미 전달된 서버 작업은 롤백되지 않습니다.


## 예제

### 마지막 실행 절차에 대한 단축키

```text
UO.Terminate()
```

**매개변수 및 실행 설명:**

- 인수가 없습니다. 빈 괄호가 사용됩니다. 이 줄을 매크로 작업 Basic Command에 붙여넣은 다음 키를 할당합니다.
- Harvest를 먼저 시작한 다음 Heal를 누르면 처음 누르면 Heal가 취소됩니다. 다음에 누르면 Harvest가 취소됩니다. 다시 누르면 중지된 실행이 재개되지 않습니다.
- 이 예는 매크로에 대한 명령 텍스트입니다. 이전에 실행 중인 스크립트를 중지해야 하는 경우 별도의 SUB StopLast()로 래핑하지 마십시오.

### 이름으로 수확을 중지하고 다른 절차는 그대로 둡니다.

```vb
# 이름으로 수확을 중지하고 다른 절차는 그대로 둡니다.
#
# Basic 절차에 대한 비상 정지를 요청합니다. 인수가 없으면 실행 중인 마지막 항목을 선택합니다.
# 아직 중단되지 않은 절차입니다. 이름을 사용하면 이 이름을 사용하는 모든 실행이 중지됩니다.
# harvest.sc::Main 형식의 정확한 키는 파일에서 특정 프로시저를 선택합니다. 아예 멈추려면
# 모든 스크립트에는 별도의 UO.TerminateAll()가 있습니다.
#
# Unit: 명령은 숫자를 반환하지 않으며 작업자 스레드가 완료될 때까지 기다리지 않습니다. 그녀는 즉시
# 취소를 요청합니다. 다음 취소 확인 시 실행이 중지됩니다. 일시중지, 점
# 중지 및 내장 대기가 중단됩니다. 취소 전에 이미 제출된 서버 작업은 취소되지 않습니다.
# 롤백.

# 유일한 매개변수 subrutineName는 procedureName 값, 즉 문자열 Harvest를 수신합니다.
# Harvest 이름으로 동시에 실행 중인 모든 프로시저는 다른 프로시저를 포함하여 취소를 수신합니다.
# 파일. Heal와 같은 다른 이름을 가진 프로시저는 계속 실행됩니다.
# Print는 모든 스레드가 완료되었는지 확인하는 대신 취소 요청이 전송되었음을 나타냅니다. 이
# SUB 서비스를 시작할 수 있어야 합니다. 병렬 금지가 활성화된 경우
# 절차를 수행하려면 명령 매크로에서 동일한 UO.Terminate("Harvest")를 직접 사용하십시오.

SUB StopHarvest()
    VAR procedureName = 'Harvest'
    UO.Terminate(procedureName)
    UO.Print('Cancellation requested for Harvest')
END SUB
```

**매개변수 및 실행 설명:**

- 유일한 매개변수 subrutineName는 procedureName 값, 즉 문자열 Harvest를 수신합니다.
- Harvest 이름으로 동시에 실행되는 모든 프로시저는 다른 파일을 포함하여 취소를 수신합니다. Heal와 같은 다른 이름을 가진 프로시저는 계속 실행됩니다.
- Print는 모든 스레드가 완료되었는지 확인하는 대신 취소 요청이 전송되었음을 나타냅니다. 이 유틸리티 SUB는 시작할 수 있어야 합니다. 병렬 프로시저 금지가 활성화되면 명령 매크로에서 동일한 UO.Terminate("Harvest")를 직접 사용하십시오.

### 특정 파일에서만 Main를 선택하세요.

```vb
# 특정 파일에서만 Main를 선택하세요.
#
# Basic 절차에 대한 비상 정지를 요청합니다. 인수가 없으면 실행 중인 마지막 항목을 선택합니다.
# 아직 중단되지 않은 절차입니다. 이름을 사용하면 이 이름을 사용하는 모든 실행이 중지됩니다.
# harvest.sc::Main 형식의 정확한 키는 파일에서 특정 프로시저를 선택합니다. 아예 멈추려면
# 모든 스크립트에는 별도의 UO.TerminateAll()가 있습니다.
#
# Unit: 명령은 숫자를 반환하지 않으며 작업자 스레드가 완료될 때까지 기다리지 않습니다. 그녀는 즉시
# 취소를 요청합니다. 다음 취소 확인 시 실행이 중지됩니다. 일시중지, 점
# 중지 및 내장 대기가 중단됩니다. 취소 전에 이미 제출된 서버 작업은 취소되지 않습니다.
# 롤백.

# 매개변수 subrutineName는 전체 키 harvest.sc::Main: Autoload에 상대적인 파일 이름을 가져옵니다.
# 콜론 두 개와 프로시저 이름.
# 예제 키를 프로시저의 정확한 키로 바꾸십시오. 같은 이름의 두 번째 광고
# 디렉토리에는 접미사 #2가 포함될 수 있습니다.
# 이 키는 heal.sc::Main와 일치하지 않습니다. 다른 파일은 계속 실행 중입니다. 열쇠를 찾지 못한 경우,
# 무작위 절차가 선택되지 않습니다.

SUB StopOneFile()
    VAR procedureKey = 'harvest.sc::Main'
    UO.Terminate(procedureKey)
    UO.Print('Cancellation requested: ' + procedureKey)
END SUB
```

**매개변수 및 실행 설명:**

- subrutineName 매개변수는 전체 키 harvest.sc::Main(Autoload에 상대적인 파일 이름, 두 개의 콜론 및 프로시저 이름)를 받습니다.
- 예제 키를 프로시저의 정확한 키로 바꾸십시오. 동일한 이름의 두 번째 광고의 경우 디렉터리에 접미사 #2가 포함될 수 있습니다.
- 이 키는 heal.sc::Main와 일치하지 않습니다. 다른 파일은 계속 실행 중입니다. 키를 찾을 수 없으면 무작위 절차가 선택되지 않습니다.

### Exec를 통해 호환 가능한 콘솔 형태

```vb
# Exec를 통해 호환 가능한 콘솔 형태
#
# Basic 절차에 대한 비상 정지를 요청합니다. 인수가 없으면 실행 중인 마지막 항목을 선택합니다.
# 아직 중단되지 않은 절차입니다. 이름을 사용하면 이 이름을 사용하는 모든 실행이 중지됩니다.
# harvest.sc::Main 형식의 정확한 키는 파일에서 특정 프로시저를 선택합니다. 아예 멈추려면
# 모든 스크립트에는 별도의 UO.TerminateAll()가 있습니다.
#
# Unit: 명령은 숫자를 반환하지 않으며 작업자 스레드가 완료될 때까지 기다리지 않습니다. 그녀는 즉시
# 취소를 요청합니다. 다음 취소 확인 시 실행이 중지됩니다. 일시중지, 점
# 중지 및 내장 대기가 중단됩니다. 취소 전에 이미 제출된 서버 작업은 취소되지 않습니다.
# 롤백.

# UO.Exec는 하나의 문자열 매개변수 command를 수신합니다. terminate 줄 안에는 명령이 있고 Harvest
# — 프로시저 이름이 포함된 유일한 인수입니다.
# 이는 UO.Terminate("Harvest")와 동일한 중지 요청입니다. 표준을 사용한 게임 내 채팅
# 접두사는 terminate Harvest입니다.
# ::; 없이 프로시저 이름 대신 파일 이름을 추가하지 마십시오. 분리 기호. 정확한 선택을 위해
# 이전 예의 형식을 사용합니다.

SUB StopGathering()
    VAR command = 'terminate Harvest'
    UO.Exec(command)
    UO.Print('Stop command sent')
END SUB
```

**매개변수 및 실행 설명:**

- UO.Exec는 하나의 문자열 매개변수 command를 수신합니다. terminate 줄 안에는 명령이 있고 Harvest는 프로시저 이름이 포함된 유일한 인수입니다.
- 이는 UO.Terminate("Harvest")와 동일한 중지 요청입니다. 게임 채팅에서 표준 접두사는 ​​,terminate Harvest입니다.
- ::; 없이 프로시저 이름 대신 파일 이름을 추가하지 마십시오. 분리 기호. 정확한 선택을 위해 이전 예의 형식을 사용합니다.

---

[ru](API-UO-Terminate) · [en](API-UO-Terminate-en) · [uk](API-UO-Terminate-uk) · [de](API-UO-Terminate-de) · [fr](API-UO-Terminate-fr) · [it](API-UO-Terminate-it) · [es](API-UO-Terminate-es) · [zh-tw](API-UO-Terminate-zh-tw) · [ja](API-UO-Terminate-ja) · [ko](API-UO-Terminate-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
