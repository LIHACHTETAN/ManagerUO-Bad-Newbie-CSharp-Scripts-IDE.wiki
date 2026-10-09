# UO.ShardPath

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

현재 프로필의 경로를 읽습니다.

## 정확한 구문

```text
UO.ShardPath() -> Any
```

## 매개변수

매개변수가 없습니다.

## 반환값

String — bridge.CurrentProfilePath 필드의 텍스트입니다. 사용 가능한 데이터가 없으면 빈 문자열이 가능합니다. 이는 연결 표시가 아니며 숫자 ID가 아닙니다.

## 동작

- ExecuteClientApiCompatibility는 프로필이나 서버 선택을 변경하지 않고 bridge.CurrentProfilePath를 반환합니다.
- 현재 로컬 상태를 읽습니다. 패키지, target 및 자동 업데이트가 없습니다. 개별 읽기에서는 다른 상태가 나타날 수 있습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteClientApiCompatibility

현재 프로필의 경로를 읽습니다.

String — bridge.CurrentProfilePath 필드의 텍스트입니다. 사용 가능한 데이터가 없으면 빈 문자열이 가능합니다. 이는 연결 표시가 아니며 숫자 ID가 아닙니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

현재 로컬 상태를 읽습니다. 패키지, target 및 자동 업데이트가 없습니다. 개별 읽기에서는 다른 상태가 나타날 수 있습니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 현재 프로필의 경로를 읽습니다.
#
# String — bridge.CurrentProfilePath 필드의 텍스트입니다. 사용 가능한 데이터가 없으면 빈 문자열이 가능합니다.
# 이는 연결 표시가 아니며 숫자 ID가 아닙니다.

Sub Main()
    # 현재 프로필의 경로를 읽습니다.

    # 현재 프로필의 경로를 읽습니다.
    Dim value = UO.ShardPath()
    UO.Print(value)
End Sub
```

**매개변수 및 실행 설명:**

- 현재 프로필의 경로를 읽습니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 현재 프로필의 경로를 읽습니다.
#
# String — bridge.CurrentProfilePath 필드의 텍스트입니다. 사용 가능한 데이터가 없으면 빈 문자열이 가능합니다.
# 이는 연결 표시가 아니며 숫자 ID가 아닙니다.

Sub Main()
    # ExecuteClientApiCompatibility는 선택 사항을 변경하지 않고 bridge.CurrentProfilePath를 반환합니다.
    # 프로필 또는 서버.

    # ExecuteClientApiCompatibility는 프로필이나 서버 선택을 변경하지 않고 bridge.CurrentProfilePath를 반환합니다.
    Dim value = UO.ShardPath()
    If Len(value) > 0 Then
        UO.TextPrint(value)
    End If
End Sub
```

**매개변수 및 실행 설명:**

- ExecuteClientApiCompatibility는 프로필이나 서버 선택을 변경하지 않고 bridge.CurrentProfilePath를 반환합니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 현재 프로필의 경로를 읽습니다.
#
# String — bridge.CurrentProfilePath 필드의 텍스트입니다. 사용 가능한 데이터가 없으면 빈 문자열이 가능합니다.
# 이는 연결 표시가 아니며 숫자 ID가 아닙니다.

Sub Main()
    # 현재 로컬 상태를 읽습니다. 패키지, target 및 자동 업데이트가 없습니다. 별도의
    # 판독값은 다양한 상태를 볼 수 있습니다.

    # 현재 로컬 상태를 읽습니다. 패키지, target 및 자동 업데이트가 없습니다. 개별 읽기에서는 다른 상태가 나타날 수 있습니다.
    Dim before = UO.ShardPath()
    UO.Wait(500)
    Dim after = UO.ShardPath()
    UO.Print(before = after)
End Sub
```

**매개변수 및 실행 설명:**

- 현재 로컬 상태를 읽습니다. 패키지, target 및 자동 업데이트가 없습니다. 개별 읽기에서는 다른 상태가 나타날 수 있습니다.

---

[ru](API-UO-ShardPath) · [en](API-UO-ShardPath-en) · [uk](API-UO-ShardPath-uk) · [de](API-UO-ShardPath-de) · [fr](API-UO-ShardPath-fr) · [it](API-UO-ShardPath-it) · [es](API-UO-ShardPath-es) · [zh-tw](API-UO-ShardPath-zh-tw) · [ja](API-UO-ShardPath-ja) · [ko](API-UO-ShardPath-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
