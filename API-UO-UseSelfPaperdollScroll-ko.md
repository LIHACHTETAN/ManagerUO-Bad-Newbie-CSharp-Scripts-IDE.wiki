# UO.UseSelfPaperdollScroll

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

현재 문자를 사용하며 일반적으로 paperdoll를 나타냅니다.

## 정확한 구문

```text
UO.UseSelfPaperdollScroll() -> Unit
```

## 매개변수

매개변수가 없습니다.

## 반환값

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- ExecuteClientApiCompatibility는 bridge.UseObject(bridge.Self)를 호출합니다. paperdoll 요소를 별도로 읽거나 누르는 작업은 없습니다. 이는 self에 대한 일반적인 요청 UseObject입니다.
- 예제에서 WAIT는 스크립트 일시 중지만 지정합니다. 일시 중지가 끝났다고 해서 서버가 요청을 완료했음을 증명하는 것은 아닙니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteClientApiCompatibility

현재 문자를 사용하며 일반적으로 paperdoll를 나타냅니다.

ExecuteClientApiCompatibility는 bridge.UseObject(bridge.Self)를 호출합니다. paperdoll 요소를 별도로 읽거나 누르는 작업은 없습니다. 이는 self에 대한 일반적인 요청 UseObject입니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. UseObject

ExecuteClientApiCompatibility는 bridge.UseObject(bridge.Self)를 호출합니다. paperdoll 요소를 별도로 읽거나 누르는 작업은 없습니다. 이는 self에 대한 일반적인 요청 UseObject입니다.

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `UseObject`.

예제에서 WAIT는 스크립트 일시 중지만 지정합니다. 일시 중지가 끝났다고 해서 서버가 요청을 완료했음을 증명하는 것은 아닙니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 현재 문자를 사용하며 일반적으로 paperdoll를 나타냅니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 현재 문자를 사용하며 일반적으로 paperdoll를 나타냅니다.

    # 현재 문자를 사용하며 일반적으로 paperdoll를 나타냅니다.
    UO.UseSelfPaperdollScroll()
End Sub
```

**매개변수 및 실행 설명:**

- 현재 문자를 사용하며 일반적으로 paperdoll를 나타냅니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 현재 문자를 사용하며 일반적으로 paperdoll를 나타냅니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # ExecuteClientApiCompatibility는 bridge.UseObject(bridge.Self)를 호출합니다. 따로 읽지 않음
    # 또는 paperdoll 요소를 누르거나; 이는 self에 대한 일반적인 요청 UseObject입니다.

    # ExecuteClientApiCompatibility는 bridge.UseObject(bridge.Self)를 호출합니다. paperdoll 요소를 별도로 읽거나 누르는 작업은 없습니다. 이는 self에 대한 일반적인 요청 UseObject입니다.
    If UO.Self() <> 0 Then
        UO.UseSelfPaperdollScroll()
    End If
End Sub
```

**매개변수 및 실행 설명:**

- ExecuteClientApiCompatibility는 bridge.UseObject(bridge.Self)를 호출합니다. paperdoll 요소를 별도로 읽거나 누르는 작업은 없습니다. 이는 self에 대한 일반적인 요청 UseObject입니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 현재 문자를 사용하며 일반적으로 paperdoll를 나타냅니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 예제에서 WAIT는 스크립트 일시 중지만 지정합니다. 일시 중지가 끝났다고 해서 요청이 완료되었음을 증명하는 것은 아닙니다.
    # 서버.

    # 예제에서 WAIT는 스크립트 일시 중지만 지정합니다. 일시 중지가 끝났다고 해서 서버가 요청을 완료했음을 증명하는 것은 아닙니다.
    UO.UseSelfPaperdollScroll()
    UO.Wait(500)
    UO.Print(UO.Name())
End Sub
```

**매개변수 및 실행 설명:**

- 예제에서 WAIT는 스크립트 일시 중지만 지정합니다. 일시 중지가 끝났다고 해서 서버가 요청을 완료했음을 증명하는 것은 아닙니다.

---

[ru](API-UO-UseSelfPaperdollScroll) · [en](API-UO-UseSelfPaperdollScroll-en) · [uk](API-UO-UseSelfPaperdollScroll-uk) · [de](API-UO-UseSelfPaperdollScroll-de) · [fr](API-UO-UseSelfPaperdollScroll-fr) · [it](API-UO-UseSelfPaperdollScroll-it) · [es](API-UO-UseSelfPaperdollScroll-es) · [zh-tw](API-UO-UseSelfPaperdollScroll-zh-tw) · [ja](API-UO-UseSelfPaperdollScroll-ja) · [ko](API-UO-UseSelfPaperdollScroll-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
