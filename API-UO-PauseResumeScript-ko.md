# UO.PauseResumeScript

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

활성 실행 하나의 수동 일시 정지를 전환하며 현재 실행 상태를 유지합니다.

## 정확한 구문

```text
UO.PauseResumeScript(ScriptIndex:Any) -> Unit
```

## 매개변수

- `ScriptIndex` — ScriptIndex는 필수이며 GetScriptsList에서 얻는 현재 인덱스입니다. 0부터 시작하여 1, 2…로 이어집니다. serial, 파일 경로, StartScript 반환값이 아닙니다. 음수나 존재하지 않는 인덱스는 아무것도 변경하지 않습니다.

## 반환값

Unit: 반환값이 없습니다. TRUE/1과 비교하지 마세요. GetScriptState는 별도로 읽습니다. 0은 없음, 1은 실행 중, 2는 일시 정지입니다.

## 동작

- 이 세션의 실행에만 적용됩니다. 실행하지 않은 편집기 탭은 활성 실행이 아닙니다. 중지해도 소스 파일을 삭제하거나 서버 연결을 끊지 않습니다.
- 다른 실행이 끝나면 인덱스가 바뀝니다. 여러 API 호출은 하나의 원자적 작업이 아닙니다. 예제는 선택 중 목록이 바뀌지 않는 것을 전제로 합니다. 동작 직전에 대상을 다시 찾고 Wait 전후에 인덱스를 계속 사용하지 마세요.
- 수동 플래그를 전환하며 항상 재개하는 명령이 아닙니다. 수동 정지와 연결 끊김 정지는 독립적입니다. 수동 정지를 바꿔도 연결 정지가 해제되지 않으며 상태 2만으로 원인을 알 수 없습니다. 자신을 정지한 스크립트는 재개 명령에 도달할 수 없으므로 IDE, 관리자 또는 다른 스크립트를 사용하세요.

### 내부 함수: 호출부터 결과까지

아래는 실제 C# 메서드입니다. FindNamedRun/FindFileRun은 일반 Basic 보조 함수이며 예제에 전체 정의가 포함되어 있습니다.

#### 1. ExecuteClientApiCompatibility

디스패처는 인덱스를 Integer, 이름을 String으로 변환한 뒤 브리지를 호출하고 Unit을 반환합니다.

Unit: 반환값이 없습니다. TRUE/1과 비교하지 마세요. GetScriptState는 별도로 읽습니다. 0은 없음, 1은 실행 중, 2는 일시 정지입니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 함수 `ExecuteClientApiCompatibility`.

#### 2. PauseResumeScript

브리지는 현재 세션의 실행 관리자에 동작을 전달합니다.

이 세션의 실행에만 적용됩니다. 실행하지 않은 편집기 탭은 활성 실행이 아닙니다. 중지해도 소스 파일을 삭제하거나 서버 연결을 끊지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 함수 `PauseResumeScript`.

#### 3. PauseResumeScript

수동 플래그를 전환하며 항상 재개하는 명령이 아닙니다. 수동 정지와 연결 끊김 정지는 독립적입니다. 수동 정지를 바꿔도 연결 정지가 해제되지 않으며 상태 2만으로 원인을 알 수 없습니다. 자신을 정지한 스크립트는 재개 명령에 도달할 수 없으므로 IDE, 관리자 또는 다른 스크립트를 사용하세요.

다른 실행이 끝나면 인덱스가 바뀝니다. 여러 API 호출은 하나의 원자적 작업이 아닙니다. 예제는 선택 중 목록이 바뀌지 않는 것을 전제로 합니다. 동작 직전에 대상을 다시 찾고 Wait 전후에 인덱스를 계속 사용하지 마세요.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; 함수 `PauseResumeScript`.

#### 4. ToggleManualPause

ToggleManualPause는 잠금 안에서 ManualPaused를 바꿉니다. UpdateGate는 두 정지 이유가 모두 없을 때만 실행을 허용합니다.

수동 플래그를 전환하며 항상 재개하는 명령이 아닙니다. 수동 정지와 연결 끊김 정지는 독립적입니다. 수동 정지를 바꿔도 연결 정지가 해제되지 않으며 상태 2만으로 원인을 알 수 없습니다. 자신을 정지한 스크립트는 재개 명령에 도달할 수 없으므로 IDE, 관리자 또는 다른 스크립트를 사용하세요.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; 함수 `ToggleManualPause`.

이 세션의 실행에만 적용됩니다. 실행하지 않은 편집기 탭은 활성 실행이 아닙니다. 중지해도 소스 파일을 삭제하거나 서버 연결을 끊지 않습니다.


## 예제

### 이름으로 전환

```vb
# 이름으로 전환
#
# 활성 실행 하나의 수동 일시 정지를 전환하며 현재 실행 상태를 유지합니다.
#
# Unit: 반환값이 없습니다. TRUE/1과 비교하지 마세요. GetScriptState는 별도로 읽습니다. 0은 없음, 1은 실행 중, 2는 일시 정지입니다.

SUB Main()
    # MineOre는 실행 이름의 예입니다. FindNamedRun은 첫 번째 일치 인덱스 또는 -1을 반환합니다. 다른 제어 스크립트에서 호출하세요. 다시 호출하면 수동
    # 정지가 반대로 전환됩니다.
    # 다른 실행이 끝나면 인덱스가 바뀝니다. 여러 API 호출은 하나의 원자적 작업이 아닙니다. 예제는 선택 중 목록이 바뀌지 않는 것을 전제로 합니다. 동작 직전에 대상을
    # 다시 찾고 Wait 전후에 인덱스를 계속 사용하지 마세요.

    Dim index = FindNamedRun("MineOre")
    If index >= 0 Then
        UO.PauseResumeScript(index)
    End If
END SUB

Function FindNamedRun(wanted) As Integer
    Dim indices = UO.GetScriptsList()
    For Each index In indices
        If UO.GetScriptName(index) = wanted Then
            Return index
        End If
    Next
    Return -1
End Function
```

**매개변수 및 실행 설명:**

- MineOre는 실행 이름의 예입니다. FindNamedRun은 첫 번째 일치 인덱스 또는 -1을 반환합니다. 다른 제어 스크립트에서 호출하세요. 다시 호출하면 수동 정지가 반대로 전환됩니다.
- 다른 실행이 끝나면 인덱스가 바뀝니다. 여러 API 호출은 하나의 원자적 작업이 아닙니다. 예제는 선택 중 목록이 바뀌지 않는 것을 전제로 합니다. 동작 직전에 대상을 다시 찾고 Wait 전후에 인덱스를 계속 사용하지 마세요.

### 실행 중일 때만 정지

```vb
# 실행 중일 때만 정지
#
# 활성 실행 하나의 수동 일시 정지를 전환하며 현재 실행 상태를 유지합니다.
#
# Unit: 반환값이 없습니다. TRUE/1과 비교하지 마세요. GetScriptState는 별도로 읽습니다. 0은 없음, 1은 실행 중, 2는 일시 정지입니다.

SUB Main()
    # = 1 조건으로 실행 중인 작업만 선택합니다. 상태 2는 연결 끊김 때문일 수도 있으므로 수동 재개 지시로 사용하지 않습니다.
    # 다른 실행이 끝나면 인덱스가 바뀝니다. 여러 API 호출은 하나의 원자적 작업이 아닙니다. 예제는 선택 중 목록이 바뀌지 않는 것을 전제로 합니다. 동작 직전에 대상을
    # 다시 찾고 Wait 전후에 인덱스를 계속 사용하지 마세요.

    Dim index = FindNamedRun("MineOre")
    If index >= 0 Then
        If UO.GetScriptState(index) = 1 Then
            UO.PauseResumeScript(index)
        End If
    End If
END SUB

Function FindNamedRun(wanted) As Integer
    Dim indices = UO.GetScriptsList()
    For Each index In indices
        If UO.GetScriptName(index) = wanted Then
            Return index
        End If
    Next
    Return -1
End Function
```

**매개변수 및 실행 설명:**

- = 1 조건으로 실행 중인 작업만 선택합니다. 상태 2는 연결 끊김 때문일 수도 있으므로 수동 재개 지시로 사용하지 않습니다.
- 다른 실행이 끝나면 인덱스가 바뀝니다. 여러 API 호출은 하나의 원자적 작업이 아닙니다. 예제는 선택 중 목록이 바뀌지 않는 것을 전제로 합니다. 동작 직전에 대상을 다시 찾고 Wait 전후에 인덱스를 계속 사용하지 마세요.

### 소스 파일로 선택

```vb
# 소스 파일로 선택
#
# 활성 실행 하나의 수동 일시 정지를 전환하며 현재 실행 상태를 유지합니다.
#
# Unit: 반환값이 없습니다. TRUE/1과 비교하지 마세요. GetScriptState는 별도로 읽습니다. 0은 없음, 1은 실행 중, 2는 일시 정지입니다.

SUB Main()
    # 절대 경로를 자신의 경로로 바꾸세요. FindFileRun은 대소문자를 무시하고 해당 파일의 첫 실행을 선택합니다. 같은 파일에서 여러 프로시저가 실행될 수 있습니다.
    # 다른 실행이 끝나면 인덱스가 바뀝니다. 여러 API 호출은 하나의 원자적 작업이 아닙니다. 예제는 선택 중 목록이 바뀌지 않는 것을 전제로 합니다. 동작 직전에 대상을
    # 다시 찾고 Wait 전후에 인덱스를 계속 사용하지 마세요.

    Dim wantedPath = "D:/Game/AutoLoad/Scripts/Worker.bas"
    Dim index = FindFileRun(wantedPath)
    If index >= 0 Then
        UO.PauseResumeScript(index)
    End If
END SUB

Function FindFileRun(wantedPath) As Integer
    Dim indices = UO.GetScriptsList()
    For Each index In indices
        If LCase(Replace(UO.GetScriptPath(index), Chr(92), "/")) = LCase(Replace(wantedPath, Chr(92), "/")) Then
            Return index
        End If
    Next
    Return -1
End Function
```

**매개변수 및 실행 설명:**

- 절대 경로를 자신의 경로로 바꾸세요. FindFileRun은 대소문자를 무시하고 해당 파일의 첫 실행을 선택합니다. 같은 파일에서 여러 프로시저가 실행될 수 있습니다.
- 다른 실행이 끝나면 인덱스가 바뀝니다. 여러 API 호출은 하나의 원자적 작업이 아닙니다. 예제는 선택 중 목록이 바뀌지 않는 것을 전제로 합니다. 동작 직전에 대상을 다시 찾고 Wait 전후에 인덱스를 계속 사용하지 마세요.

---

[ru](API-UO-PauseResumeScript) · [en](API-UO-PauseResumeScript-en) · [uk](API-UO-PauseResumeScript-uk) · [de](API-UO-PauseResumeScript-de) · [fr](API-UO-PauseResumeScript-fr) · [it](API-UO-PauseResumeScript-it) · [es](API-UO-PauseResumeScript-es) · [zh-tw](API-UO-PauseResumeScript-zh-tw) · [ja](API-UO-PauseResumeScript-ja) · [ko](API-UO-PauseResumeScript-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
