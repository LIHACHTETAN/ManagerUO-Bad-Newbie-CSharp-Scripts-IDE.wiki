# UO.SetPauseScriptOnDisconnectStatus

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

연결이 끊어지면 스크립트가 일시 중지되는 규칙을 변경합니다.

## 정확한 구문

```text
UO.SetPauseScriptOnDisconnectStatus(Value:Any) -> Unit
```

## 매개변수

- `Value` — 0가 꺼집니다. 0이 아닌 모든 정수가 포함됩니다.

## 반환값

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- SetPauseScriptOnDisconnectStatus는 _manager.PauseScriptsOnDisconnect = enabled != 0를 설정합니다. 이미 실행 중인 스크립트는 여기에서 PauseResumeScript 명령을 수신하지 않습니다.
- 클라이언트 설정을 변경합니다. 이 값은 연결 테스트의 결과가 아니며 서버의 처리를 확인하지 않습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteClientApiCompatibility

연결이 끊어지면 스크립트가 일시 중지되는 규칙을 변경합니다.

SetPauseScriptOnDisconnectStatus는 _manager.PauseScriptsOnDisconnect = enabled != 0를 설정합니다. 이미 실행 중인 스크립트는 여기에서 PauseResumeScript 명령을 수신하지 않습니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. SetPauseScriptOnDisconnectStatus

SetPauseScriptOnDisconnectStatus는 _manager.PauseScriptsOnDisconnect = enabled != 0를 설정합니다. 이미 실행 중인 스크립트는 여기에서 PauseResumeScript 명령을 수신하지 않습니다.

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `SetPauseScriptOnDisconnectStatus`.

클라이언트 설정을 변경합니다. 이 값은 연결 테스트의 결과가 아니며 서버의 처리를 확인하지 않습니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 연결이 끊어지면 스크립트가 일시 중지되는 규칙을 변경합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 연결이 끊어지면 스크립트가 일시 중지되는 규칙을 변경합니다.

    # 연결이 끊어지면 스크립트가 일시 중지되는 규칙을 변경합니다.
    UO.SetPauseScriptOnDisconnectStatus(1)
End Sub
```

**매개변수 및 실행 설명:**

- 연결이 끊어지면 스크립트가 일시 중지되는 규칙을 변경합니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 연결이 끊어지면 스크립트가 일시 중지되는 규칙을 변경합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # SetPauseScriptOnDisconnectStatus는 _manager.PauseScriptsOnDisconnect = enabled != 0를 설정합니다. 이미
    # 실행 중인 스크립트는 여기서 PauseResumeScript 명령을 수신하지 않습니다.

    # SetPauseScriptOnDisconnectStatus는 _manager.PauseScriptsOnDisconnect = enabled != 0를 설정합니다. 이미 실행 중인 스크립트는 여기에서 PauseResumeScript 명령을 수신하지 않습니다.
    UO.SetPauseScriptOnDisconnectStatus(0)
End Sub
```

**매개변수 및 실행 설명:**

- SetPauseScriptOnDisconnectStatus는 _manager.PauseScriptsOnDisconnect = enabled != 0를 설정합니다. 이미 실행 중인 스크립트는 여기에서 PauseResumeScript 명령을 수신하지 않습니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 연결이 끊어지면 스크립트가 일시 중지되는 규칙을 변경합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 클라이언트 설정을 변경합니다. 값은 연결 테스트의 결과가 아니며
    # 서버의 처리를 확인합니다.

    # 클라이언트 설정을 변경합니다. 이 값은 연결 테스트의 결과가 아니며 서버의 처리를 확인하지 않습니다.
    ApplyMode(1)
End Sub

Sub ApplyMode(mode)
    # mode는 별도의 인수로 전달됩니다.
    UO.SetPauseScriptOnDisconnectStatus(mode)
End Sub
```

**매개변수 및 실행 설명:**

- 클라이언트 설정을 변경합니다. 이 값은 연결 테스트의 결과가 아니며 서버의 처리를 확인하지 않습니다.

---

[ru](API-UO-SetPauseScriptOnDisconnectStatus) · [en](API-UO-SetPauseScriptOnDisconnectStatus-en) · [uk](API-UO-SetPauseScriptOnDisconnectStatus-uk) · [de](API-UO-SetPauseScriptOnDisconnectStatus-de) · [fr](API-UO-SetPauseScriptOnDisconnectStatus-fr) · [it](API-UO-SetPauseScriptOnDisconnectStatus-it) · [es](API-UO-SetPauseScriptOnDisconnectStatus-es) · [zh-tw](API-UO-SetPauseScriptOnDisconnectStatus-zh-tw) · [ja](API-UO-SetPauseScriptOnDisconnectStatus-ja) · [ko](API-UO-SetPauseScriptOnDisconnectStatus-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
