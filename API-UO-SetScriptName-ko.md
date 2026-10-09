# UO.SetScriptName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

활성 실행의 표시 이름을 변경하여 목록과 GetScriptName에서 작업을 구분합니다.

## 정확한 구문

```text
UO.SetScriptName(ScriptIndex:Any, Value:Any) -> Unit
```

## 매개변수

- `ScriptIndex` — ScriptIndex는 필수이며 GetScriptsList에서 얻는 현재 인덱스입니다. 0부터 시작하여 1, 2…로 이어집니다. serial, 파일 경로, StartScript 반환값이 아닙니다. 음수나 존재하지 않는 인덱스는 아무것도 변경하지 않습니다.
- `Value` — 필수 Value는 String으로 변환됩니다. 공백과 빈 문자열도 허용됩니다. 현재 실행의 표시 이름만 바꾸며 파일이나 소스의 프로시저 이름은 바꾸지 않습니다.

## 반환값

Unit: 반환값이 없습니다. TRUE/1과 비교하지 마세요. GetScriptState는 별도로 읽습니다. 0은 없음, 1은 실행 중, 2는 일시 정지입니다.

## 동작

- 이 세션의 실행에만 적용됩니다. 실행하지 않은 편집기 탭은 활성 실행이 아닙니다. 중지해도 소스 파일을 삭제하거나 서버 연결을 끊지 않습니다.
- 다른 실행이 끝나면 인덱스가 바뀝니다. 여러 API 호출은 하나의 원자적 작업이 아닙니다. 예제는 선택 중 목록이 바뀌지 않는 것을 전제로 합니다. 동작 직전에 대상을 다시 찾고 Wait 전후에 인덱스를 계속 사용하지 마세요.
- 현재 실행만 이름이 바뀌며 새 실행은 다시 프로시저 이름을 사용합니다. 파일, Sub 소스, 경로, 키는 변하지 않습니다. 빈 이름과 중복 이름을 허용하므로 필요하면 경로로 구분하세요. 이름에 paused를 붙여도 실제로 정지되지 않습니다.

### 내부 함수: 호출부터 결과까지

아래는 실제 C# 메서드입니다. FindNamedRun/FindFileRun은 일반 Basic 보조 함수이며 예제에 전체 정의가 포함되어 있습니다.

#### 1. ExecuteClientApiCompatibility

디스패처는 인덱스를 Integer, 이름을 String으로 변환한 뒤 브리지를 호출하고 Unit을 반환합니다.

Unit: 반환값이 없습니다. TRUE/1과 비교하지 마세요. GetScriptState는 별도로 읽습니다. 0은 없음, 1은 실행 중, 2는 일시 정지입니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 함수 `ExecuteClientApiCompatibility`.

#### 2. SetScriptName

브리지는 현재 세션의 실행 관리자에 동작을 전달합니다.

이 세션의 실행에만 적용됩니다. 실행하지 않은 편집기 탭은 활성 실행이 아닙니다. 중지해도 소스 파일을 삭제하거나 서버 연결을 끊지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 함수 `SetScriptName`.

#### 3. SetScriptName

현재 실행만 이름이 바뀌며 새 실행은 다시 프로시저 이름을 사용합니다. 파일, Sub 소스, 경로, 키는 변하지 않습니다. 빈 이름과 중복 이름을 허용하므로 필요하면 경로로 구분하세요. 이름에 paused를 붙여도 실제로 정지되지 않습니다.

다른 실행이 끝나면 인덱스가 바뀝니다. 여러 API 호출은 하나의 원자적 작업이 아닙니다. 예제는 선택 중 목록이 바뀌지 않는 것을 전제로 합니다. 동작 직전에 대상을 다시 찾고 Wait 전후에 인덱스를 계속 사용하지 마세요.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; 함수 `SetScriptName`.

#### 4. MarkRuntimeStateChanged

MarkRuntimeStateChanged는 이름 변경 후 상태 리비전을 갱신하여 인터페이스가 표시 이름을 새로 읽게 합니다.

현재 실행만 이름이 바뀌며 새 실행은 다시 프로시저 이름을 사용합니다. 파일, Sub 소스, 경로, 키는 변하지 않습니다. 빈 이름과 중복 이름을 허용하므로 필요하면 경로로 구분하세요. 이름에 paused를 붙여도 실제로 정지되지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; 함수 `MarkRuntimeStateChanged`.

이 세션의 실행에만 적용됩니다. 실행하지 않은 편집기 탭은 활성 실행이 아닙니다. 중지해도 소스 파일을 삭제하거나 서버 연결을 끊지 않습니다.


## 예제

### 작업 이름 지정

```vb
# 작업 이름 지정
#
# 활성 실행의 표시 이름을 변경하여 목록과 GetScriptName에서 작업을 구분합니다.
#
# Unit: 반환값이 없습니다. TRUE/1과 비교하지 마세요. GetScriptState는 별도로 읽습니다. 0은 없음, 1은 실행 중, 2는 일시 정지입니다.

SUB Main()
    # 활성 실행에서 MineOre를 찾아 Mining으로 바꿉니다. 따옴표 안의 예제 이름은 자유롭게 바꿀 수 있습니다.
    # 다른 실행이 끝나면 인덱스가 바뀝니다. 여러 API 호출은 하나의 원자적 작업이 아닙니다. 예제는 선택 중 목록이 바뀌지 않는 것을 전제로 합니다. 동작 직전에 대상을
    # 다시 찾고 Wait 전후에 인덱스를 계속 사용하지 마세요.

    Dim index = FindNamedRun("MineOre")
    If index >= 0 Then
        UO.SetScriptName(index, "Mining")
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

- 활성 실행에서 MineOre를 찾아 Mining으로 바꿉니다. 따옴표 안의 예제 이름은 자유롭게 바꿀 수 있습니다.
- 다른 실행이 끝나면 인덱스가 바뀝니다. 여러 API 호출은 하나의 원자적 작업이 아닙니다. 예제는 선택 중 목록이 바뀌지 않는 것을 전제로 합니다. 동작 직전에 대상을 다시 찾고 Wait 전후에 인덱스를 계속 사용하지 마세요.

### 파일로 구분

```vb
# 파일로 구분
#
# 활성 실행의 표시 이름을 변경하여 목록과 GetScriptName에서 작업을 구분합니다.
#
# Unit: 반환값이 없습니다. TRUE/1과 비교하지 마세요. GetScriptState는 별도로 읽습니다. 0은 없음, 1은 실행 중, 2는 일시 정지입니다.

SUB Main()
    # wantedPath를 자신의 절대 경로로 바꾸세요. 첫 실행의 이름만 바뀌며 디스크 파일은 이동하지 않습니다.
    # 다른 실행이 끝나면 인덱스가 바뀝니다. 여러 API 호출은 하나의 원자적 작업이 아닙니다. 예제는 선택 중 목록이 바뀌지 않는 것을 전제로 합니다. 동작 직전에 대상을
    # 다시 찾고 Wait 전후에 인덱스를 계속 사용하지 마세요.

    Dim wantedPath = "D:/Game/AutoLoad/Scripts/Worker.bas"
    Dim index = FindFileRun(wantedPath)
    If index >= 0 Then
        UO.SetScriptName(index, "Worker A")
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

- wantedPath를 자신의 절대 경로로 바꾸세요. 첫 실행의 이름만 바뀌며 디스크 파일은 이동하지 않습니다.
- 다른 실행이 끝나면 인덱스가 바뀝니다. 여러 API 호출은 하나의 원자적 작업이 아닙니다. 예제는 선택 중 목록이 바뀌지 않는 것을 전제로 합니다. 동작 직전에 대상을 다시 찾고 Wait 전후에 인덱스를 계속 사용하지 마세요.

### 표시 이름에 상태 추가

```vb
# 표시 이름에 상태 추가
#
# 활성 실행의 표시 이름을 변경하여 목록과 GetScriptName에서 작업을 구분합니다.
#
# Unit: 반환값이 없습니다. TRUE/1과 비교하지 마세요. GetScriptState는 별도로 읽습니다. 0은 없음, 1은 실행 중, 2는 일시 정지입니다.

SUB Main()
    # 상태 2이면 이름에 paused를 추가합니다. 한 번만 변경하는 표시이므로 재개 시 자동으로 갱신되지 않으며 실제 정지를 제어하지도 않습니다.
    # 다른 실행이 끝나면 인덱스가 바뀝니다. 여러 API 호출은 하나의 원자적 작업이 아닙니다. 예제는 선택 중 목록이 바뀌지 않는 것을 전제로 합니다. 동작 직전에 대상을
    # 다시 찾고 Wait 전후에 인덱스를 계속 사용하지 마세요.

    Dim index = FindNamedRun("Mining")
    If index >= 0 Then
        Dim newName = "Mining"
        If UO.GetScriptState(index) = 2 Then
            newName = "Mining (paused)"
        End If
        UO.SetScriptName(index, newName)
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

- 상태 2이면 이름에 paused를 추가합니다. 한 번만 변경하는 표시이므로 재개 시 자동으로 갱신되지 않으며 실제 정지를 제어하지도 않습니다.
- 다른 실행이 끝나면 인덱스가 바뀝니다. 여러 API 호출은 하나의 원자적 작업이 아닙니다. 예제는 선택 중 목록이 바뀌지 않는 것을 전제로 합니다. 동작 직전에 대상을 다시 찾고 Wait 전후에 인덱스를 계속 사용하지 마세요.

---

[ru](API-UO-SetScriptName) · [en](API-UO-SetScriptName-en) · [uk](API-UO-SetScriptName-uk) · [de](API-UO-SetScriptName-de) · [fr](API-UO-SetScriptName-fr) · [it](API-UO-SetScriptName-it) · [es](API-UO-SetScriptName-es) · [zh-tw](API-UO-SetScriptName-zh-tw) · [ja](API-UO-SetScriptName-ja) · [ko](API-UO-SetScriptName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
