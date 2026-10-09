# UO.RemoveUserStatic

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

ID로 사용자 static 레코드를 삭제합니다.

## 정확한 구문

```text
UO.RemoveUserStatic(ID:Any) -> Any
```

## 매개변수

- `ID` — Integer ID, AddUserStatic를 반환했습니다. graphic/type가 아닙니다.

## 반환값

Integer Boolean: 1 - 항목이 삭제되었습니다. 0 - ID가 누락되었습니다.

## 동작

- 첫 번째 state.UserStatics.Remove; 삭제가 성공한 경우에만 bridge.RemoveUserStatic(id)가 호출됩니다. 표준 정적 지도 파일에는 삭제가 적용되지 않습니다.
- 로컬 사용자 정의 형상이 현재 상태에서 제거됩니다. 서버 항목 및 기타 ID는 변경되지 않습니다.
- 일반 클라이언트 host에서 이 상태 데이터는 manager.GetPersistentState에서 오며 같은 세계·프로필의 스크립트, 채팅, 매크로가 공유합니다. 한 스크립트의 전용 데이터가 아닙니다. 별도 프로세스나 명시적으로 독립된 InjectionRuntimeState는 다른 상태를 씁니다. 프로필 로드·정리로 상태가 바뀔 수 있으며 저장한 serial은 현재 세계에서 검증해야 합니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteClientApiCompatibility

ID로 사용자 static 레코드를 삭제합니다.

첫 번째 state.UserStatics.Remove; 삭제가 성공한 경우에만 bridge.RemoveUserStatic(id)가 호출됩니다. 표준 정적 지도 파일에는 삭제가 적용되지 않습니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. RemoveUserStatic

첫 번째 state.UserStatics.Remove; 삭제가 성공한 경우에만 bridge.RemoveUserStatic(id)가 호출됩니다. 표준 정적 지도 파일에는 삭제가 적용되지 않습니다.

Integer Boolean: 1 - 항목이 삭제되었습니다. 0 - ID가 누락되었습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `RemoveUserStatic`.

로컬 사용자 정의 형상이 현재 상태에서 제거됩니다. 서버 항목 및 기타 ID는 변경되지 않습니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# ID로 사용자 static 레코드를 삭제합니다.
#
# Integer Boolean: 1 - 항목이 삭제되었습니다. 0 - ID가 누락되었습니다.

Sub Main()
    # ID로 사용자 static 레코드를 삭제합니다.

    # ID로 사용자 static 레코드를 삭제합니다.
    UO.Print(UO.RemoveUserStatic(1))
End Sub
```

**매개변수 및 실행 설명:**

- ID로 사용자 static 레코드를 삭제합니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# ID로 사용자 static 레코드를 삭제합니다.
#
# Integer Boolean: 1 - 항목이 삭제되었습니다. 0 - ID가 누락되었습니다.

Sub Main()
    # 첫 번째 state.UserStatics.Remove; 삭제가 성공한 경우에만 호출됩니다.
    # bridge.RemoveUserStatic(id). 표준 정적 지도 파일에는 삭제가 적용되지 않습니다.

    # 첫 번째 state.UserStatics.Remove; 삭제가 성공한 경우에만 bridge.RemoveUserStatic(id)가 호출됩니다. 표준 정적 지도 파일에는 삭제가 적용되지 않습니다.
    If UO.UserStaticExists(1) Then
        UO.Print(UO.RemoveUserStatic(1))
    End If
End Sub
```

**매개변수 및 실행 설명:**

- 첫 번째 state.UserStatics.Remove; 삭제가 성공한 경우에만 bridge.RemoveUserStatic(id)가 호출됩니다. 표준 정적 지도 파일에는 삭제가 적용되지 않습니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# ID로 사용자 static 레코드를 삭제합니다.
#
# Integer Boolean: 1 - 항목이 삭제되었습니다. 0 - ID가 누락되었습니다.

Sub Main()
    # 로컬 사용자 정의 형상이 현재 상태에서 제거됩니다. 서버 아이템과
    # 다른 ID는 변경되지 않습니다.

    # 로컬 사용자 정의 형상이 현재 상태에서 제거됩니다. 서버 항목 및 기타 ID는 변경되지 않습니다.
    Dim records = UO.GetUserStatics()
    If UO.GetArrayLength(records) > 0 Then
        Dim id = records[0][0]
        UO.Print(UO.RemoveUserStatic(id))
        UO.Print(UO.UserStaticExists(id))
    End If
End Sub
```

**매개변수 및 실행 설명:**

- 로컬 사용자 정의 형상이 현재 상태에서 제거됩니다. 서버 항목 및 기타 ID는 변경되지 않습니다.

---

[ru](API-UO-RemoveUserStatic) · [en](API-UO-RemoveUserStatic-en) · [uk](API-UO-RemoveUserStatic-uk) · [de](API-UO-RemoveUserStatic-de) · [fr](API-UO-RemoveUserStatic-fr) · [it](API-UO-RemoveUserStatic-it) · [es](API-UO-RemoveUserStatic-es) · [zh-tw](API-UO-RemoveUserStatic-zh-tw) · [ja](API-UO-RemoveUserStatic-ja) · [ko](API-UO-RemoveUserStatic-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
