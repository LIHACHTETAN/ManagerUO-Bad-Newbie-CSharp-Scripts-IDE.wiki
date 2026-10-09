# UO.UseWorldObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

serialOrName를 통해 GetObject를 확인하고 UseObject를 호출합니다. 문자열 이름은 이름 graphic/type가 아니라 개체 별칭입니다.

## 정확한 구문

```text
UO.UseWorldObject(serialOrName:Any) -> Unit
```

## 매개변수

- `id` — Serial/ID 개체: Integer, 숫자/hex 문자열 또는 설정된 별칭(예: "lasttarget"). 이것은 graphic/type가 아닙니다. 조치를 취하기 전에 로드된 개체를 확인하십시오.
- `ObjID` — Serial/ID 개체: Integer, 숫자/hex 문자열 또는 설정된 별칭(예: "lasttarget"). 이것은 graphic/type가 아닙니다. 조치를 취하기 전에 로드된 개체를 확인하십시오.
- `serialOrName` — Serial/ID 개체: Integer, 숫자/hex 문자열 또는 설정된 별칭(예: "lasttarget"). 이것은 graphic/type가 아닙니다. 조치를 취하기 전에 로드된 개체를 확인하십시오.

## 반환값

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- metadata에서는 UserObject에 직접 등록되었습니다. 이는 전체 서버 세계를 검색하는 것이 아니라 serial의 일반적인 사용입니다.
- Bridge는 게임 스트림에 요청을 보냅니다. 서버 규칙이 적용됩니다. 확인을 기다리는 내장은 없습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. UserObject

serialOrName를 통해 GetObject를 확인하고 UseObject를 호출합니다. 문자열 이름은 이름 graphic/type가 아니라 개체 별칭입니다.

metadata에서는 UserObject에 직접 등록되었습니다. 이는 전체 서버 세계를 검색하는 것이 아니라 serial의 일반적인 사용입니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `UserObject`.

#### 2. UseObject

metadata에서는 UserObject에 직접 등록되었습니다. 이는 전체 서버 세계를 검색하는 것이 아니라 serial의 일반적인 사용입니다.

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `UseObject`.

Bridge는 게임 스트림에 요청을 보냅니다. 서버 규칙이 적용됩니다. 확인을 기다리는 내장은 없습니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# serialOrName를 통해 GetObject를 확인하고 UseObject를 호출합니다. 문자열 이름은 객체 별칭이 아닌 객체 별칭입니다.
# 이름 graphic/type.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # serialOrName를 통해 GetObject를 확인하고 UseObject를 호출합니다. 문자열 이름은 객체 별칭이 아닌 객체 별칭입니다.
    # 이름 graphic/type.

    # serialOrName를 통해 GetObject를 확인하고 UseObject를 호출합니다. 문자열 이름은 이름 graphic/type가 아니라 개체 별칭입니다.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.UseWorldObject(id)
    End If
End Sub
```

**매개변수 및 실행 설명:**

- serialOrName를 통해 GetObject를 확인하고 UseObject를 호출합니다. 문자열 이름은 이름 graphic/type가 아니라 개체 별칭입니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# serialOrName를 통해 GetObject를 확인하고 UseObject를 호출합니다. 문자열 이름은 객체 별칭이 아닌 객체 별칭입니다.
# 이름 graphic/type.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # metadata에서는 UserObject에 직접 등록되었습니다. 이는 검색이 아닌 serial의 일반적인 사용입니다.
    # 서버 세계 전반에 걸쳐.

    # metadata에서는 UserObject에 직접 등록되었습니다. 이는 전체 서버 세계를 검색하는 것이 아니라 serial의 일반적인 사용입니다.
    Dim id = UO.GetSerial("self")
    If UO.Exists(id) Then
        UO.UseWorldObject(id)
    End If
End Sub
```

**매개변수 및 실행 설명:**

- metadata에서는 UserObject에 직접 등록되었습니다. 이는 전체 서버 세계를 검색하는 것이 아니라 serial의 일반적인 사용입니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# serialOrName를 통해 GetObject를 확인하고 UseObject를 호출합니다. 문자열 이름은 객체 별칭이 아닌 객체 별칭입니다.
# 이름 graphic/type.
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
        UO.UseWorldObject(id)
    End If
End Sub
```

**매개변수 및 실행 설명:**

- Bridge는 게임 스트림에 요청을 보냅니다. 서버 규칙이 적용됩니다. 확인을 기다리는 내장은 없습니다.

---

[ru](API-UO-UseWorldObject) · [en](API-UO-UseWorldObject-en) · [uk](API-UO-UseWorldObject-uk) · [de](API-UO-UseWorldObject-de) · [fr](API-UO-UseWorldObject-fr) · [it](API-UO-UseWorldObject-it) · [es](API-UO-UseWorldObject-es) · [zh-tw](API-UO-UseWorldObject-zh-tw) · [ja](API-UO-UseWorldObject-ja) · [ko](API-UO-UseWorldObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
