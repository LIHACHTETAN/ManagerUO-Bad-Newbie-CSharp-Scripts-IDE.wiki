# UO.StopAllScripts

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

호출한 스크립트까지 포함하여 현재 세션의 모든 Basic 실행을 중지합니다.

## 정확한 구문

```text
UO.StopAllScripts() -> Unit
```

## 매개변수

매개변수가 없습니다.

## 반환값

Unit: 반환값이 없습니다. TRUE/1과 비교하지 마세요. GetScriptState는 별도로 읽습니다. 0은 없음, 1은 실행 중, 2는 일시 정지입니다.

## 동작

- 이 세션의 실행에만 적용됩니다. 실행하지 않은 편집기 탭은 활성 실행이 아닙니다. 중지해도 소스 파일을 삭제하거나 서버 연결을 끊지 않습니다.
- 다른 실행이 끝나면 인덱스가 바뀝니다. 여러 API 호출은 하나의 원자적 작업이 아닙니다. 예제는 선택 중 목록이 바뀌지 않는 것을 전제로 합니다. 동작 직전에 대상을 다시 찾고 Wait 전후에 인덱스를 계속 사용하지 마세요.
- 인수가 없습니다. 실행 중이거나 정지된 작업, 준비 중인 시작 요청, 대기 중인 재시작을 취소합니다. 호출자도 취소되므로 필요한 저장과 보고는 호출 전에 처리하세요. 다른 프로필과 프로세스에는 영향을 주지 않습니다.

### 내부 함수: 호출부터 결과까지

아래는 실제 C# 메서드입니다. FindNamedRun/FindFileRun은 일반 Basic 보조 함수이며 예제에 전체 정의가 포함되어 있습니다.

#### 1. ExecuteClientApiCompatibility

디스패처는 인덱스를 Integer, 이름을 String으로 변환한 뒤 브리지를 호출하고 Unit을 반환합니다.

Unit: 반환값이 없습니다. TRUE/1과 비교하지 마세요. GetScriptState는 별도로 읽습니다. 0은 없음, 1은 실행 중, 2는 일시 정지입니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 함수 `ExecuteClientApiCompatibility`.

#### 2. StopAllScripts

브리지는 현재 세션의 실행 관리자에 동작을 전달합니다.

이 세션의 실행에만 적용됩니다. 실행하지 않은 편집기 탭은 활성 실행이 아닙니다. 중지해도 소스 파일을 삭제하거나 서버 연결을 끊지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 함수 `StopAllScripts`.

#### 3. StopAll

인수가 없습니다. 실행 중이거나 정지된 작업, 준비 중인 시작 요청, 대기 중인 재시작을 취소합니다. 호출자도 취소되므로 필요한 저장과 보고는 호출 전에 처리하세요. 다른 프로필과 프로세스에는 영향을 주지 않습니다.

다른 실행이 끝나면 인덱스가 바뀝니다. 여러 API 호출은 하나의 원자적 작업이 아닙니다. 예제는 선택 중 목록이 바뀌지 않는 것을 전제로 합니다. 동작 직전에 대상을 다시 찾고 Wait 전후에 인덱스를 계속 사용하지 마세요.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; 함수 `StopAll`.

#### 4. TerminateProcedures

TerminateProcedures("all")은 실행과 준비된 시작을 취소하며 네트워크 Disconnect를 요청하지 않습니다.

인수가 없습니다. 실행 중이거나 정지된 작업, 준비 중인 시작 요청, 대기 중인 재시작을 취소합니다. 호출자도 취소되므로 필요한 저장과 보고는 호출 전에 처리하세요. 다른 프로필과 프로세스에는 영향을 주지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; 함수 `TerminateProcedures`.

이 세션의 실행에만 적용됩니다. 실행하지 않은 편집기 탭은 활성 실행이 아닙니다. 중지해도 소스 파일을 삭제하거나 서버 연결을 끊지 않습니다.


## 예제

### 즉시 전체 중지

```vb
# 즉시 전체 중지
#
# 호출한 스크립트까지 포함하여 현재 세션의 모든 Basic 실행을 중지합니다.
#
# Unit: 반환값이 없습니다. TRUE/1과 비교하지 마세요. GetScriptState는 별도로 읽습니다. 0은 없음, 1은 실행 중, 2는 일시 정지입니다.

SUB Main()
    # 괄호 안은 비어 있습니다. 제어 스크립트도 중지되므로 필요한 데이터를 먼저 저장하세요.
    # 다른 실행이 끝나면 인덱스가 바뀝니다. 여러 API 호출은 하나의 원자적 작업이 아닙니다. 예제는 선택 중 목록이 바뀌지 않는 것을 전제로 합니다. 동작 직전에 대상을
    # 다시 찾고 Wait 전후에 인덱스를 계속 사용하지 마세요.

    UO.StopAllScripts()
END SUB
```

**매개변수 및 실행 설명:**

- 괄호 안은 비어 있습니다. 제어 스크립트도 중지되므로 필요한 데이터를 먼저 저장하세요.
- 다른 실행이 끝나면 인덱스가 바뀝니다. 여러 API 호출은 하나의 원자적 작업이 아닙니다. 예제는 선택 중 목록이 바뀌지 않는 것을 전제로 합니다. 동작 직전에 대상을 다시 찾고 Wait 전후에 인덱스를 계속 사용하지 마세요.

### 캐릭터 사망 시 중지

```vb
# 캐릭터 사망 시 중지
#
# 호출한 스크립트까지 포함하여 현재 세션의 모든 Basic 실행을 중지합니다.
#
# Unit: 반환값이 없습니다. TRUE/1과 비교하지 마세요. GetScriptState는 별도로 읽습니다. 0은 없음, 1은 실행 중, 2는 일시 정지입니다.

SUB Main()
    # Connected는 월드 접속, Dead는 사망을 확인합니다. 두 조건을 한 번만 검사하는 예입니다.
    # 다른 실행이 끝나면 인덱스가 바뀝니다. 여러 API 호출은 하나의 원자적 작업이 아닙니다. 예제는 선택 중 목록이 바뀌지 않는 것을 전제로 합니다. 동작 직전에 대상을
    # 다시 찾고 Wait 전후에 인덱스를 계속 사용하지 마세요.

    If UO.Connected() Then
        If UO.Dead() Then
            UO.StopAllScripts()
        End If
    End If
END SUB
```

**매개변수 및 실행 설명:**

- Connected는 월드 접속, Dead는 사망을 확인합니다. 두 조건을 한 번만 검사하는 예입니다.
- 다른 실행이 끝나면 인덱스가 바뀝니다. 여러 API 호출은 하나의 원자적 작업이 아닙니다. 예제는 선택 중 목록이 바뀌지 않는 것을 전제로 합니다. 동작 직전에 대상을 다시 찾고 Wait 전후에 인덱스를 계속 사용하지 마세요.

### 5초 후 전체 중지

```vb
# 5초 후 전체 중지
#
# 호출한 스크립트까지 포함하여 현재 세션의 모든 Basic 실행을 중지합니다.
#
# Unit: 반환값이 없습니다. TRUE/1과 비교하지 마세요. GetScriptState는 별도로 읽습니다. 0은 없음, 1은 실행 중, 2는 일시 정지입니다.

SUB Main()
    # 5000은 Wait의 밀리초이며 StopAllScripts의 인수가 아닙니다. 제어 스크립트의 정지 때문에 실행이 늦어질 수 있으므로 독립 타이머가 아닙니다.
    # 다른 실행이 끝나면 인덱스가 바뀝니다. 여러 API 호출은 하나의 원자적 작업이 아닙니다. 예제는 선택 중 목록이 바뀌지 않는 것을 전제로 합니다. 동작 직전에 대상을
    # 다시 찾고 Wait 전후에 인덱스를 계속 사용하지 마세요.

    Dim delayMs = 5000
    UO.Wait(delayMs)
    UO.StopAllScripts()
END SUB
```

**매개변수 및 실행 설명:**

- 5000은 Wait의 밀리초이며 StopAllScripts의 인수가 아닙니다. 제어 스크립트의 정지 때문에 실행이 늦어질 수 있으므로 독립 타이머가 아닙니다.
- 다른 실행이 끝나면 인덱스가 바뀝니다. 여러 API 호출은 하나의 원자적 작업이 아닙니다. 예제는 선택 중 목록이 바뀌지 않는 것을 전제로 합니다. 동작 직전에 대상을 다시 찾고 Wait 전후에 인덱스를 계속 사용하지 마세요.

---

[ru](API-UO-StopAllScripts) · [en](API-UO-StopAllScripts-en) · [uk](API-UO-StopAllScripts-uk) · [de](API-UO-StopAllScripts-de) · [fr](API-UO-StopAllScripts-fr) · [it](API-UO-StopAllScripts-it) · [es](API-UO-StopAllScripts-es) · [zh-tw](API-UO-StopAllScripts-zh-tw) · [ja](API-UO-StopAllScripts-ja) · [ko](API-UO-StopAllScripts-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
