# UO.StopScript

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

일시 정지된 실행을 포함하여 활성 실행 하나의 취소를 요청합니다. 나중에 재개하기 위한 정지가 아니라 해당 실행을 끝내는 동작입니다.

## 정확한 구문

```text
UO.StopScript(ScriptIndex:Any) -> Unit
```

## 매개변수

- `ScriptIndex` — ScriptIndex는 필수이며 GetScriptsList에서 얻는 현재 인덱스입니다. 0부터 시작하여 1, 2…로 이어집니다. serial, 파일 경로, StartScript 반환값이 아닙니다. 음수나 존재하지 않는 인덱스는 아무것도 변경하지 않습니다.

## 반환값

Unit: 반환값이 없습니다. TRUE/1과 비교하지 마세요. GetScriptState는 별도로 읽습니다. 0은 없음, 1은 실행 중, 2는 일시 정지입니다.

## 동작

- 이 세션의 실행에만 적용됩니다. 실행하지 않은 편집기 탭은 활성 실행이 아닙니다. 중지해도 소스 파일을 삭제하거나 서버 연결을 끊지 않습니다.
- 다른 실행이 끝나면 인덱스가 바뀝니다. 여러 API 호출은 하나의 원자적 작업이 아닙니다. 예제는 선택 중 목록이 바뀌지 않는 것을 전제로 합니다. 동작 직전에 대상을 다시 찾고 Wait 전후에 인덱스를 계속 사용하지 마세요.
- 취소는 협력적으로 처리되며 정지 대기를 깨우고 엔진이 확인합니다. 이미 서버로 보낸 동작은 되돌리지 않습니다. 정리 작업이 남아 있어도 활성 목록에서는 즉시 제외됩니다. 이전 인덱스가 다른 실행을 가리킬 수 있으므로 그 인덱스로 종료 여부를 확인하지 마세요.

### 내부 함수: 호출부터 결과까지

아래는 실제 C# 메서드입니다. FindNamedRun/FindFileRun은 일반 Basic 보조 함수이며 예제에 전체 정의가 포함되어 있습니다.

#### 1. ExecuteClientApiCompatibility

디스패처는 인덱스를 Integer, 이름을 String으로 변환한 뒤 브리지를 호출하고 Unit을 반환합니다.

Unit: 반환값이 없습니다. TRUE/1과 비교하지 마세요. GetScriptState는 별도로 읽습니다. 0은 없음, 1은 실행 중, 2는 일시 정지입니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 함수 `ExecuteClientApiCompatibility`.

#### 2. StopScript

브리지는 현재 세션의 실행 관리자에 동작을 전달합니다.

이 세션의 실행에만 적용됩니다. 실행하지 않은 편집기 탭은 활성 실행이 아닙니다. 중지해도 소스 파일을 삭제하거나 서버 연결을 끊지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 함수 `StopScript`.

#### 3. StopScript

취소는 협력적으로 처리되며 정지 대기를 깨우고 엔진이 확인합니다. 이미 서버로 보낸 동작은 되돌리지 않습니다. 정리 작업이 남아 있어도 활성 목록에서는 즉시 제외됩니다. 이전 인덱스가 다른 실행을 가리킬 수 있으므로 그 인덱스로 종료 여부를 확인하지 마세요.

다른 실행이 끝나면 인덱스가 바뀝니다. 여러 API 호출은 하나의 원자적 작업이 아닙니다. 예제는 선택 중 목록이 바뀌지 않는 것을 전제로 합니다. 동작 직전에 대상을 다시 찾고 Wait 전후에 인덱스를 계속 사용하지 마세요.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; 함수 `StopScript`.

#### 4. TryStop

TryStop은 취소를 요청하고 PauseGate를 열어 정지된 작업이 종료되도록 합니다.

취소는 협력적으로 처리되며 정지 대기를 깨우고 엔진이 확인합니다. 이미 서버로 보낸 동작은 되돌리지 않습니다. 정리 작업이 남아 있어도 활성 목록에서는 즉시 제외됩니다. 이전 인덱스가 다른 실행을 가리킬 수 있으므로 그 인덱스로 종료 여부를 확인하지 마세요.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; 함수 `TryStop`.

이 세션의 실행에만 적용됩니다. 실행하지 않은 편집기 탭은 활성 실행이 아닙니다. 중지해도 소스 파일을 삭제하거나 서버 연결을 끊지 않습니다.


## 예제

### 프로시저 하나 중지

```vb
# 프로시저 하나 중지
#
# 일시 정지된 실행을 포함하여 활성 실행 하나의 취소를 요청합니다. 나중에 재개하기 위한 정지가 아니라 해당 실행을 끝내는 동작입니다.
#
# Unit: 반환값이 없습니다. TRUE/1과 비교하지 마세요. GetScriptState는 별도로 읽습니다. 0은 없음, 1은 실행 중, 2는 일시 정지입니다.

SUB Main()
    # MineOre는 실행 이름입니다. -1을 전달하지 않으며 StopScript 이후에 이전 인덱스를 재사용하지 않습니다.
    # 다른 실행이 끝나면 인덱스가 바뀝니다. 여러 API 호출은 하나의 원자적 작업이 아닙니다. 예제는 선택 중 목록이 바뀌지 않는 것을 전제로 합니다. 동작 직전에 대상을
    # 다시 찾고 Wait 전후에 인덱스를 계속 사용하지 마세요.

    Dim index = FindNamedRun("MineOre")
    If index >= 0 Then
        UO.StopScript(index)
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

- MineOre는 실행 이름입니다. -1을 전달하지 않으며 StopScript 이후에 이전 인덱스를 재사용하지 않습니다.
- 다른 실행이 끝나면 인덱스가 바뀝니다. 여러 API 호출은 하나의 원자적 작업이 아닙니다. 예제는 선택 중 목록이 바뀌지 않는 것을 전제로 합니다. 동작 직전에 대상을 다시 찾고 Wait 전후에 인덱스를 계속 사용하지 마세요.

### 정지된 실행 취소

```vb
# 정지된 실행 취소
#
# 일시 정지된 실행을 포함하여 활성 실행 하나의 취소를 요청합니다. 나중에 재개하기 위한 정지가 아니라 해당 실행을 끝내는 동작입니다.
#
# Unit: 반환값이 없습니다. TRUE/1과 비교하지 마세요. GetScriptState는 별도로 읽습니다. 0은 없음, 1은 실행 중, 2는 일시 정지입니다.

SUB Main()
    # 상태 2는 일시 정지입니다. StopScript는 재개가 아닌 종료를 요청하며 다른 작업은 계속됩니다.
    # 다른 실행이 끝나면 인덱스가 바뀝니다. 여러 API 호출은 하나의 원자적 작업이 아닙니다. 예제는 선택 중 목록이 바뀌지 않는 것을 전제로 합니다. 동작 직전에 대상을
    # 다시 찾고 Wait 전후에 인덱스를 계속 사용하지 마세요.

    Dim index = FindNamedRun("MineOre")
    If index >= 0 Then
        If UO.GetScriptState(index) = 2 Then
            UO.StopScript(index)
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

- 상태 2는 일시 정지입니다. StopScript는 재개가 아닌 종료를 요청하며 다른 작업은 계속됩니다.
- 다른 실행이 끝나면 인덱스가 바뀝니다. 여러 API 호출은 하나의 원자적 작업이 아닙니다. 예제는 선택 중 목록이 바뀌지 않는 것을 전제로 합니다. 동작 직전에 대상을 다시 찾고 Wait 전후에 인덱스를 계속 사용하지 마세요.

### 파일 기준으로 실행 중지

```vb
# 파일 기준으로 실행 중지
#
# 일시 정지된 실행을 포함하여 활성 실행 하나의 취소를 요청합니다. 나중에 재개하기 위한 정지가 아니라 해당 실행을 끝내는 동작입니다.
#
# Unit: 반환값이 없습니다. TRUE/1과 비교하지 마세요. GetScriptState는 별도로 읽습니다. 0은 없음, 1은 실행 중, 2는 일시 정지입니다.

SUB Main()
    # 절대 경로에 해당하는 첫 활성 실행을 선택합니다. 파일을 삭제하거나 그 파일의 모든 프로시저를 중지하지 않습니다.
    # 다른 실행이 끝나면 인덱스가 바뀝니다. 여러 API 호출은 하나의 원자적 작업이 아닙니다. 예제는 선택 중 목록이 바뀌지 않는 것을 전제로 합니다. 동작 직전에 대상을
    # 다시 찾고 Wait 전후에 인덱스를 계속 사용하지 마세요.

    Dim wantedPath = "D:/Game/AutoLoad/Scripts/Worker.bas"
    Dim index = FindFileRun(wantedPath)
    If index >= 0 Then
        UO.StopScript(index)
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

- 절대 경로에 해당하는 첫 활성 실행을 선택합니다. 파일을 삭제하거나 그 파일의 모든 프로시저를 중지하지 않습니다.
- 다른 실행이 끝나면 인덱스가 바뀝니다. 여러 API 호출은 하나의 원자적 작업이 아닙니다. 예제는 선택 중 목록이 바뀌지 않는 것을 전제로 합니다. 동작 직전에 대상을 다시 찾고 Wait 전후에 인덱스를 계속 사용하지 마세요.

---

[ru](API-UO-StopScript) · [en](API-UO-StopScript-en) · [uk](API-UO-StopScript-uk) · [de](API-UO-StopScript-de) · [fr](API-UO-StopScript-fr) · [it](API-UO-StopScript-it) · [es](API-UO-StopScript-es) · [zh-tw](API-UO-StopScript-zh-tw) · [ja](API-UO-StopScript-ja) · [ko](API-UO-StopScript-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
