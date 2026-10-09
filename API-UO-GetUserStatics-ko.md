# UO.GetUserStatics

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

state.UserStatics를 읽습니다.

## 정확한 구문

```text
UO.GetUserStatics() -> Any
```

## 매개변수

매개변수가 없습니다.

## 반환값

Array 행 [id, serializedText], id 기준으로 정렬. 각 id - Integer, serializedText - String; 빈 사전은 빈 배열을 제공합니다.

## 동작

- state.UserStatics를 읽습니다. 기하학적 표기법은 "graphic|x|y|z|hue|map"로 저장됩니다. 이전 AddUserStatic 텍스트 항목의 형식은 다를 수 있습니다. 이는 모든 정적 맵이 아닌 로컬 사용자 항목입니다.
- 현재 로컬 상태를 읽습니다. 패키지, target 및 자동 업데이트가 없습니다. 개별 읽기에서는 다른 상태가 나타날 수 있습니다.
- 일반 클라이언트 host에서 이 상태 데이터는 manager.GetPersistentState에서 오며 같은 세계·프로필의 스크립트, 채팅, 매크로가 공유합니다. 한 스크립트의 전용 데이터가 아닙니다. 별도 프로세스나 명시적으로 독립된 InjectionRuntimeState는 다른 상태를 씁니다. 프로필 로드·정리로 상태가 바뀔 수 있으며 저장한 serial은 현재 세계에서 검증해야 합니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. GetUserStatics

state.UserStatics를 읽습니다.

Array 행 [id, serializedText], id 기준으로 정렬. 각 id - Integer, serializedText - String; 빈 사전은 빈 배열을 제공합니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `GetUserStatics`.

현재 로컬 상태를 읽습니다. 패키지, target 및 자동 업데이트가 없습니다. 개별 읽기에서는 다른 상태가 나타날 수 있습니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# state.UserStatics를 읽습니다.
#
# Array 행 [id, serializedText], id 기준으로 정렬. 각 id - Integer, serializedText -
# String; 빈 사전은 빈 배열을 제공합니다.

Sub Main()
    # state.UserStatics를 읽습니다.

    # state.UserStatics를 읽습니다.
    Dim records = UO.GetUserStatics()
    UO.Print(UO.GetArrayLength(records))
End Sub
```

**매개변수 및 실행 설명:**

- state.UserStatics를 읽습니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# state.UserStatics를 읽습니다.
#
# Array 행 [id, serializedText], id 기준으로 정렬. 각 id - Integer, serializedText -
# String; 빈 사전은 빈 배열을 제공합니다.

Sub Main()
    # state.UserStatics를 읽습니다. 기하학적 표기법은 "graphic|x|y|z|hue|map"로 저장됩니다. 늙은
    # AddUserStatic 텍스트 항목의 형식은 다를 수 있습니다. 이들은 로컬 사용자입니다
    # 모든 정적 지도는 아니지만 기록합니다.

    # state.UserStatics를 읽습니다. 기하학적 표기법은 "graphic|x|y|z|hue|map"로 저장됩니다. 이전 AddUserStatic 텍스트 항목의 형식은 다를 수 있습니다. 이는 모든 정적 맵이 아닌 로컬 사용자 항목입니다.
    Dim records = UO.GetUserStatics()
    If UO.GetArrayLength(records) > 0 Then
        UO.Print(records[0][0])
        UO.Print(records[0][1])
    End If
End Sub
```

**매개변수 및 실행 설명:**

- state.UserStatics를 읽습니다. 기하학적 표기법은 "graphic|x|y|z|hue|map"로 저장됩니다. 이전 AddUserStatic 텍스트 항목의 형식은 다를 수 있습니다. 이는 모든 정적 맵이 아닌 로컬 사용자 항목입니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# state.UserStatics를 읽습니다.
#
# Array 행 [id, serializedText], id 기준으로 정렬. 각 id - Integer, serializedText -
# String; 빈 사전은 빈 배열을 제공합니다.

Sub Main()
    # 현재 로컬 상태를 읽습니다. 패키지, target 및 자동 업데이트가 없습니다. 별도의
    # 판독값은 다양한 상태를 볼 수 있습니다.

    # 현재 로컬 상태를 읽습니다. 패키지, target 및 자동 업데이트가 없습니다. 개별 읽기에서는 다른 상태가 나타날 수 있습니다.
    Dim before = UO.GetUserStatics()
    UO.Wait(500)
    Dim after = UO.GetUserStatics()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**매개변수 및 실행 설명:**

- 현재 로컬 상태를 읽습니다. 패키지, target 및 자동 업데이트가 없습니다. 개별 읽기에서는 다른 상태가 나타날 수 있습니다.

---

[ru](API-UO-GetUserStatics) · [en](API-UO-GetUserStatics-en) · [uk](API-UO-GetUserStatics-uk) · [de](API-UO-GetUserStatics-de) · [fr](API-UO-GetUserStatics-fr) · [it](API-UO-GetUserStatics-it) · [es](API-UO-GetUserStatics-es) · [zh-tw](API-UO-GetUserStatics-zh-tw) · [ja](API-UO-GetUserStatics-ja) · [ko](API-UO-GetUserStatics-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
