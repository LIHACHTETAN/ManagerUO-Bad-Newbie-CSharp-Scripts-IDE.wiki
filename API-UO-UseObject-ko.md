# UO.UseObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

serial로 객체의 사용을 요청합니다. Bridge는 GameActions.DoubleClick를 호출합니다. 해당 항목은 type로 검색되지 않습니다.

## 정확한 구문

```text
UO.UseObject(ObjID:Any) -> Unit
UO.UseObject(id:Integer) -> Unit
UO.UseObject(id:String) -> Unit
```

## 매개변수

- `id` — Serial/ID 개체: Integer, 숫자/hex 문자열 또는 설정된 별칭(예: "lasttarget"). 이것은 graphic/type가 아닙니다. 조치를 취하기 전에 로드된 개체를 확인하십시오.
- `ObjID` — Serial/ID 개체: Integer, 숫자/hex 문자열 또는 설정된 별칭(예: "lasttarget"). 이것은 graphic/type가 아닙니다. 조치를 취하기 전에 로드된 개체를 확인하십시오.
- `serialOrName` — Serial/ID 개체: Integer, 숫자/hex 문자열 또는 설정된 별칭(예: "lasttarget"). 이것은 graphic/type가 아닙니다. 조치를 취하기 전에 로드된 개체를 확인하십시오.

## 반환값

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- GetObject는 별칭을 확인합니다. 알 수 없는 이름은 -1를 제공합니다. runtime를 호출한 후 UO.Timer 값으로 TicksUse를 업데이트합니다. 서버의 확인이 아닌 요청의 순간입니다.
- Bridge는 게임 스트림에 요청을 보냅니다. 서버 규칙이 적용됩니다. 확인을 기다리는 내장은 없습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. UseObject

serial로 객체의 사용을 요청합니다. Bridge는 GameActions.DoubleClick를 호출합니다. 해당 항목은 type로 검색되지 않습니다.

GetObject는 별칭을 확인합니다. 알 수 없는 이름은 -1를 제공합니다. runtime를 호출한 후 UO.Timer 값으로 TicksUse를 업데이트합니다. 서버의 확인이 아닌 요청의 순간입니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `UseObject`.

#### 2. UseObject

GetObject는 별칭을 확인합니다. 알 수 없는 이름은 -1를 제공합니다. runtime를 호출한 후 UO.Timer 값으로 TicksUse를 업데이트합니다. 서버의 확인이 아닌 요청의 순간입니다.

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `UseObject`.

Bridge는 게임 스트림에 요청을 보냅니다. 서버 규칙이 적용됩니다. 확인을 기다리는 내장은 없습니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# serial로 객체의 사용을 요청합니다. Bridge는 GameActions.DoubleClick를 호출합니다. 주제
# type를 검색하지 않았습니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # serial로 객체의 사용을 요청합니다. Bridge는 GameActions.DoubleClick를 호출합니다. 주제
    # type를 검색하지 않았습니다.

    # serial로 객체의 사용을 요청합니다. Bridge는 GameActions.DoubleClick를 호출합니다. 해당 항목은 type로 검색되지 않습니다.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.UseObject(id)
    End If
End Sub
```

**매개변수 및 실행 설명:**

- serial로 객체의 사용을 요청합니다. Bridge는 GameActions.DoubleClick를 호출합니다. 해당 항목은 type로 검색되지 않습니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# serial로 객체의 사용을 요청합니다. Bridge는 GameActions.DoubleClick를 호출합니다. 주제
# type를 검색하지 않았습니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # GetObject는 별칭을 확인합니다. 알 수 없는 이름은 -1를 제공합니다. runtime를 호출한 후 TicksUse를 업데이트합니다.
    # 값 UO.Timer; 서버의 확인이 아닌 요청의 순간입니다.

    # GetObject는 별칭을 확인합니다. 알 수 없는 이름은 -1를 제공합니다. runtime를 호출한 후 UO.Timer 값으로 TicksUse를 업데이트합니다. 서버의 확인이 아닌 요청의 순간입니다.
    Dim id = UO.GetSerial("self")
    If UO.Exists(id) Then
        UO.UseObject(id)
    End If
End Sub
```

**매개변수 및 실행 설명:**

- GetObject는 별칭을 확인합니다. 알 수 없는 이름은 -1를 제공합니다. runtime를 호출한 후 UO.Timer 값으로 TicksUse를 업데이트합니다. 서버의 확인이 아닌 요청의 순간입니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# serial로 객체의 사용을 요청합니다. Bridge는 GameActions.DoubleClick를 호출합니다. 주제
# type를 검색하지 않았습니다.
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
        UO.UseObject(id)
    End If
End Sub
```

**매개변수 및 실행 설명:**

- Bridge는 게임 스트림에 요청을 보냅니다. 서버 규칙이 적용됩니다. 확인을 기다리는 내장은 없습니다.

---

[ru](API-UO-UseObject) · [en](API-UO-UseObject-en) · [uk](API-UO-UseObject-uk) · [de](API-UO-UseObject-de) · [fr](API-UO-UseObject-fr) · [it](API-UO-UseObject-it) · [es](API-UO-UseObject-es) · [zh-tw](API-UO-UseObject-zh-tw) · [ja](API-UO-UseObject-ja) · [ko](API-UO-UseObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
