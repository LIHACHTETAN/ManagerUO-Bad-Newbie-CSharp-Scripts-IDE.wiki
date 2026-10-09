# UO.ProfileShardName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

샤드 이름을 읽습니다.

## 정확한 구문

```text
UO.ProfileShardName() -> Any
```

## 매개변수

매개변수가 없습니다.

## 반환값

String — bridge.ShardName 필드의 텍스트입니다. 사용 가능한 데이터가 없으면 빈 문자열이 가능합니다. 이는 연결 표시가 아니며 숫자 ID가 아닙니다.

## 동작

- ExecuteClientApiCompatibility는 프로필이나 서버 선택을 변경하지 않고 bridge.ShardName를 반환합니다.
- 현재 로컬 상태를 읽습니다. 패키지, target 및 자동 업데이트가 없습니다. 개별 읽기에서는 다른 상태가 나타날 수 있습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteClientApiCompatibility

샤드 이름을 읽습니다.

String — bridge.ShardName 필드의 텍스트입니다. 사용 가능한 데이터가 없으면 빈 문자열이 가능합니다. 이는 연결 표시가 아니며 숫자 ID가 아닙니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

현재 로컬 상태를 읽습니다. 패키지, target 및 자동 업데이트가 없습니다. 개별 읽기에서는 다른 상태가 나타날 수 있습니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 샤드 이름을 읽습니다.
#
# String — bridge.ShardName 필드의 텍스트입니다. 사용 가능한 데이터가 없으면 빈 문자열이 가능합니다. 이것은 아니다
# 숫자 ID가 아닌 연결 기호입니다.

Sub Main()
    # 샤드 이름을 읽습니다.

    # 샤드 이름을 읽습니다.
    Dim value = UO.ProfileShardName()
    UO.Print(value)
End Sub
```

**매개변수 및 실행 설명:**

- 샤드 이름을 읽습니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 샤드 이름을 읽습니다.
#
# String — bridge.ShardName 필드의 텍스트입니다. 사용 가능한 데이터가 없으면 빈 문자열이 가능합니다. 이것은 아니다
# 숫자 ID가 아닌 연결 기호입니다.

Sub Main()
    # ExecuteClientApiCompatibility는 프로필 선택을 변경하지 않고 bridge.ShardName를 반환합니다.
    # 서버.

    # ExecuteClientApiCompatibility는 프로필이나 서버 선택을 변경하지 않고 bridge.ShardName를 반환합니다.
    Dim value = UO.ProfileShardName()
    If Len(value) > 0 Then
        UO.TextPrint(value)
    End If
End Sub
```

**매개변수 및 실행 설명:**

- ExecuteClientApiCompatibility는 프로필이나 서버 선택을 변경하지 않고 bridge.ShardName를 반환합니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 샤드 이름을 읽습니다.
#
# String — bridge.ShardName 필드의 텍스트입니다. 사용 가능한 데이터가 없으면 빈 문자열이 가능합니다. 이것은 아니다
# 숫자 ID가 아닌 연결 기호입니다.

Sub Main()
    # 현재 로컬 상태를 읽습니다. 패키지, target 및 자동 업데이트가 없습니다. 별도의
    # 판독값은 다양한 상태를 볼 수 있습니다.

    # 현재 로컬 상태를 읽습니다. 패키지, target 및 자동 업데이트가 없습니다. 개별 읽기에서는 다른 상태가 나타날 수 있습니다.
    Dim before = UO.ProfileShardName()
    UO.Wait(500)
    Dim after = UO.ProfileShardName()
    UO.Print(before = after)
End Sub
```

**매개변수 및 실행 설명:**

- 현재 로컬 상태를 읽습니다. 패키지, target 및 자동 업데이트가 없습니다. 개별 읽기에서는 다른 상태가 나타날 수 있습니다.

---

[ru](API-UO-ProfileShardName) · [en](API-UO-ProfileShardName-en) · [uk](API-UO-ProfileShardName-uk) · [de](API-UO-ProfileShardName-de) · [fr](API-UO-ProfileShardName-fr) · [it](API-UO-ProfileShardName-it) · [es](API-UO-ProfileShardName-es) · [zh-tw](API-UO-ProfileShardName-zh-tw) · [ja](API-UO-ProfileShardName-ja) · [ko](API-UO-ProfileShardName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
