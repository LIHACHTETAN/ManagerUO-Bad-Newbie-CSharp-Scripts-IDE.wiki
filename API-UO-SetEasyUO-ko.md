# UO.SetEasyUO

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

Windows registry EasyUO에 문자열 값을 씁니다.

## 정확한 구문

```text
UO.SetEasyUO(number:Any, value:Any) -> Unit
```

## 매개변수

- `number` — Integer 값 번호, *-접두사 없이 decimal 형식으로 지정됩니다.
- `value` — ToString를 통한 문자 메시지; 전송된 상태로 저장됩니다.

## 반환값

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- Windows에서는 쓰기 권한 SetValue(decimalNumber,value,RegistryValueKind.String)를 사용하여 HKCU\Software\EasyUO를 열거나 생성합니다. 다른 OS에서는 메시지를 표시하고 기록하지 않습니다.
- 이는 scoped global runtime 및 게임 serial가 아닌 현재 사용자의 registry에 대한 외부 영구 항목입니다. registry에 대한 액세스 오류는 이 기능으로 숨겨지지 않습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. SetEasyUO

Windows registry EasyUO에 문자열 값을 씁니다.

Windows에서는 쓰기 권한 SetValue(decimalNumber,value,RegistryValueKind.String)를 사용하여 HKCU\Software\EasyUO를 열거나 생성합니다. 다른 OS에서는 메시지를 표시하고 기록하지 않습니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `SetEasyUO`.

#### 2. SetEasyUO

Windows에서는 쓰기 권한 SetValue(decimalNumber,value,RegistryValueKind.String)를 사용하여 HKCU\Software\EasyUO를 열거나 생성합니다. 다른 OS에서는 메시지를 표시하고 기록하지 않습니다.

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `SetEasyUO`.

이는 scoped global runtime 및 게임 serial가 아닌 현재 사용자의 registry에 대한 외부 영구 항목입니다. registry에 대한 액세스 오류는 이 기능으로 숨겨지지 않습니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# Windows registry EasyUO에 문자열 값을 씁니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # Windows registry EasyUO에 문자열 값을 씁니다.

    # Windows registry EasyUO에 문자열 값을 씁니다.
    UO.SetEasyUO(9001, "manual-example")
End Sub
```

**매개변수 및 실행 설명:**

- Windows registry EasyUO에 문자열 값을 씁니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# Windows registry EasyUO에 문자열 값을 씁니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # Windows에서 쓰기 권한으로 HKCU\Software\EasyUO를 열거나 생성합니다.
    # SetValue(decimalNumber,value,RegistryValueKind.String). 다른 OS에서는 메시지가 표시되지만 표시되지 않습니다.
    # 적어 둡니다.

    # Windows에서는 쓰기 권한 SetValue(decimalNumber,value,RegistryValueKind.String)를 사용하여 HKCU\Software\EasyUO를 열거나 생성합니다. 다른 OS에서는 메시지를 표시하고 기록하지 않습니다.
    UO.SetEasyUO(9001, "")
End Sub
```

**매개변수 및 실행 설명:**

- Windows에서는 쓰기 권한 SetValue(decimalNumber,value,RegistryValueKind.String)를 사용하여 HKCU\Software\EasyUO를 열거나 생성합니다. 다른 OS에서는 메시지를 표시하고 기록하지 않습니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# Windows registry EasyUO에 문자열 값을 씁니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 이는 scoped global runtime가 아닌 현재 사용자의 registry에 있는 외부 영구 항목입니다.
    # 게이밍 serial. registry에 대한 액세스 오류는 이 기능으로 숨겨지지 않습니다.

    # 이는 scoped global runtime 및 게임 serial가 아닌 현재 사용자의 registry에 대한 외부 영구 항목입니다. registry에 대한 액세스 오류는 이 기능으로 숨겨지지 않습니다.
    UO.SetEasyUO(9001, "manual-example")
    UO.Print(UO.GetEasyUO(9001))
End Sub
```

**매개변수 및 실행 설명:**

- 이는 scoped global runtime 및 게임 serial가 아닌 현재 사용자의 registry에 대한 외부 영구 항목입니다. registry에 대한 액세스 오류는 이 기능으로 숨겨지지 않습니다.

---

[ru](API-UO-SetEasyUO) · [en](API-UO-SetEasyUO-en) · [uk](API-UO-SetEasyUO-uk) · [de](API-UO-SetEasyUO-de) · [fr](API-UO-SetEasyUO-fr) · [it](API-UO-SetEasyUO-it) · [es](API-UO-SetEasyUO-es) · [zh-tw](API-UO-SetEasyUO-zh-tw) · [ja](API-UO-SetEasyUO-ja) · [ko](API-UO-SetEasyUO-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
