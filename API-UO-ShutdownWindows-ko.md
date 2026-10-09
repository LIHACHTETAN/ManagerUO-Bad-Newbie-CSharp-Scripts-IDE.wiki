# UO.ShutdownWindows

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

스크립트에서 Windows를 종료하려는 시도를 항상 거부합니다.

## 정확한 구문

```text
UO.ShutdownWindows(state:Any) -> Unit
```

## 매개변수

- `state` — Legacy 인수는 서명에 저장되지만 사용되지 않습니다. 모든 호출이 차단됩니다.

## 반환값

정상적인 결과 없음: "shutdownwindows is intentionally blocked: scripts may not shut down Windows." 메시지가 포함된 NativeSubrutineException

## 동작

- ExecuteLegacyManualAlias는 즉시 예외를 발생시킵니다. 종료, 재부팅 또는 외부 프로세스 실행이 수행되지 않습니다.
- 세 가지 예제 모두 의도적으로 금지된 호출을 표시하고 실행 시 실패합니다. 성공적인 종료를 위한 조건으로 사용할 수 없습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteLegacyManualAlias

스크립트에서 Windows를 종료하려는 시도를 항상 거부합니다.

정상적인 결과 없음: "shutdownwindows is intentionally blocked: scripts may not shut down Windows." 메시지가 포함된 NativeSubrutineException

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteLegacyManualAlias`.

세 가지 예제 모두 의도적으로 금지된 호출을 표시하고 실행 시 실패합니다. 성공적인 종료를 위한 조건으로 사용할 수 없습니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 스크립트에서 Windows를 종료하려는 시도를 항상 거부합니다.
#
# 정상적인 결과가 없습니다: "shutdownwindows is 메시지가 있는 NativeSubrutineException
# intentionally blocked: scripts may not shut down Windows."

Sub Main()
    # 스크립트에서 Windows를 종료하려는 시도를 항상 거부합니다.

    # 스크립트에서 Windows를 종료하려는 시도를 항상 거부합니다.
    UO.ShutdownWindows(0)
End Sub
```

**매개변수 및 실행 설명:**

- 스크립트에서 Windows를 종료하려는 시도를 항상 거부합니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 스크립트에서 Windows를 종료하려는 시도를 항상 거부합니다.
#
# 정상적인 결과가 없습니다: "shutdownwindows is 메시지가 있는 NativeSubrutineException
# intentionally blocked: scripts may not shut down Windows."

Sub Main()
    # ExecuteLegacyManualAlias는 즉시 예외를 발생시킵니다. 종료 없음, 재부팅 없음, 시작 없음
    # 외부 프로세스가 실행되고 있지 않습니다.

    # ExecuteLegacyManualAlias는 즉시 예외를 발생시킵니다. 종료, 재부팅 또는 외부 프로세스 실행이 수행되지 않습니다.
    UO.ShutdownWindows(1)
End Sub
```

**매개변수 및 실행 설명:**

- ExecuteLegacyManualAlias는 즉시 예외를 발생시킵니다. 종료, 재부팅 또는 외부 프로세스 실행이 수행되지 않습니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 스크립트에서 Windows를 종료하려는 시도를 항상 거부합니다.
#
# 정상적인 결과가 없습니다: "shutdownwindows is 메시지가 있는 NativeSubrutineException
# intentionally blocked: scripts may not shut down Windows."

Sub Main()
    # 세 가지 예제 모두 의도적으로 금지된 호출을 표시하고 실행 시 실패합니다. 그들의
    # 성공적인 종료를 위한 조건으로 사용할 수 없습니다.

    # 세 가지 예제 모두 의도적으로 금지된 호출을 표시하고 실행 시 실패합니다. 성공적인 종료를 위한 조건으로 사용할 수 없습니다.
    UO.Print("The next command is expected to fail")
    UO.ShutdownWindows(0)
End Sub
```

**매개변수 및 실행 설명:**

- 세 가지 예제 모두 의도적으로 금지된 호출을 표시하고 실행 시 실패합니다. 성공적인 종료를 위한 조건으로 사용할 수 없습니다.

---

[ru](API-UO-ShutdownWindows) · [en](API-UO-ShutdownWindows-en) · [uk](API-UO-ShutdownWindows-uk) · [de](API-UO-ShutdownWindows-de) · [fr](API-UO-ShutdownWindows-fr) · [it](API-UO-ShutdownWindows-it) · [es](API-UO-ShutdownWindows-es) · [zh-tw](API-UO-ShutdownWindows-zh-tw) · [ja](API-UO-ShutdownWindows-ja) · [ko](API-UO-ShutdownWindows-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
