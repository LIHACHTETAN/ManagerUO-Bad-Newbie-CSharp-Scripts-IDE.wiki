# UO.UpdateObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

이미 로드된 개체에 대한 업데이트를 요청합니다.

## 정확한 구문

```text
UO.UpdateObject(id:Any) -> Unit
```

## 매개변수

- `id` — Serial/ID 개체: Integer, 숫자/hex 문자열 또는 설정된 별칭(예: "lasttarget"). 이것은 graphic/type가 아닙니다. 조치를 취하기 전에 로드된 개체를 확인하십시오.
- `ObjID` — Serial/ID 개체: Integer, 숫자/hex 문자열 또는 설정된 별칭(예: "lasttarget"). 이것은 graphic/type가 아닙니다. 조치를 취하기 전에 로드된 개체를 확인하십시오.
- `serialOrName` — Serial/ID 개체: Integer, 숫자/hex 문자열 또는 설정된 별칭(예: "lasttarget"). 이것은 graphic/type가 아닙니다. 조치를 취하기 전에 로드된 개체를 확인하십시오.

## 반환값

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- Mobile의 경우 RequestMobileStatus(..., true)가 호출되고, Item - SingleClick의 경우 호출됩니다. serial가 두 로컬 테이블 모두에 없으면 아무 작업도 수행되지 않습니다. 알 수 없는 개체를 다운로드하거나 업데이트를 확인하는 것이 아닙니다.
- Bridge는 게임 스트림에 요청을 보냅니다. 서버 규칙이 적용됩니다. 확인을 기다리는 내장은 없습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. UpdateObject

이미 로드된 개체에 대한 업데이트를 요청합니다.

Mobile의 경우 RequestMobileStatus(..., true)가 호출되고, Item - SingleClick의 경우 호출됩니다. serial가 두 로컬 테이블 모두에 없으면 아무 작업도 수행되지 않습니다. 알 수 없는 개체를 다운로드하거나 업데이트를 확인하는 것이 아닙니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `UpdateObject`.

#### 2. UpdateObject

Mobile의 경우 RequestMobileStatus(..., true)가 호출되고, Item - SingleClick의 경우 호출됩니다. serial가 두 로컬 테이블 모두에 없으면 아무 작업도 수행되지 않습니다. 알 수 없는 개체를 다운로드하거나 업데이트를 확인하는 것이 아닙니다.

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `UpdateObject`.

Bridge는 게임 스트림에 요청을 보냅니다. 서버 규칙이 적용됩니다. 확인을 기다리는 내장은 없습니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 이미 로드된 개체에 대한 업데이트를 요청합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 이미 로드된 개체에 대한 업데이트를 요청합니다.

    # 이미 로드된 개체에 대한 업데이트를 요청합니다.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.UpdateObject(id)
    End If
End Sub
```

**매개변수 및 실행 설명:**

- 이미 로드된 개체에 대한 업데이트를 요청합니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 이미 로드된 개체에 대한 업데이트를 요청합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # Mobile의 경우 RequestMobileStatus(..., true)가 호출되고, Item - SingleClick의 경우 호출됩니다. serial인 경우
    # 두 로컬 테이블 모두에 존재하지 않으면 조치가 없습니다. 알 수 없는 개체를 로드하는 것이 아니며
    # 업데이트 확인이 없습니다.

    # Mobile의 경우 RequestMobileStatus(..., true)가 호출되고, Item - SingleClick의 경우 호출됩니다. serial가 두 로컬 테이블 모두에 없으면 아무 작업도 수행되지 않습니다. 알 수 없는 개체를 다운로드하거나 업데이트를 확인하는 것이 아닙니다.
    Dim id = UO.GetSerial("self")
    If UO.Exists(id) Then
        UO.UpdateObject(id)
    End If
End Sub
```

**매개변수 및 실행 설명:**

- Mobile의 경우 RequestMobileStatus(..., true)가 호출되고, Item - SingleClick의 경우 호출됩니다. serial가 두 로컬 테이블 모두에 없으면 아무 작업도 수행되지 않습니다. 알 수 없는 개체를 다운로드하거나 업데이트를 확인하는 것이 아닙니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 이미 로드된 개체에 대한 업데이트를 요청합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # Bridge는 게임 스트림에 요청을 보냅니다. 서버 규칙이 적용됩니다. 내장 대기
    # 확인이 없습니다.

    # Bridge는 게임 스트림에 요청을 보냅니다. 서버 규칙이 적용됩니다. 확인을 기다리는 내장은 없습니다.
    ApplyToLoaded(UO.GetSerial("lasttarget"))
End Sub

Sub ApplyToLoaded(id)
    # Exists는 로컬 객체 로딩만 확인합니다.
    If UO.Exists(id) Then
        UO.UpdateObject(id)
    End If
End Sub
```

**매개변수 및 실행 설명:**

- Bridge는 게임 스트림에 요청을 보냅니다. 서버 규칙이 적용됩니다. 확인을 기다리는 내장은 없습니다.

---

[ru](API-UO-UpdateObject) · [en](API-UO-UpdateObject-en) · [uk](API-UO-UpdateObject-uk) · [de](API-UO-UpdateObject-de) · [fr](API-UO-UpdateObject-fr) · [it](API-UO-UpdateObject-it) · [es](API-UO-UpdateObject-es) · [zh-tw](API-UO-UpdateObject-zh-tw) · [ja](API-UO-UpdateObject-ja) · [ko](API-UO-UpdateObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
