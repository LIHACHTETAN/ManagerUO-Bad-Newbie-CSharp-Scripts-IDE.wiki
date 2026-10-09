# UO.GetEasyUO

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

사용자 Windows registry EasyUO로부터 라인을 읽습니다.

## 정확한 구문

```text
UO.GetEasyUO(number:Any) -> String
```

## 매개변수

- `number` — Integer/NumberConversions.ToInt로 변환된 값입니다. 10진수 이름 registry value를 형성합니다.

## 반환값

String - 값 HKCU\Software\EasyUO\<number>; 존재하지 않는 경우 *<number> 이름이 확인됩니다. 키/값이 없거나 Windows 외부에 있는 경우 빈 문자열이 반환됩니다.

## 동작

- 독서는 열쇠를 생성하거나 게임 세계에 접근하지 않습니다. 레거시 registry 인터페이스는 GetGlobal와 다릅니다. 시스템 액세스 오류 registry가 확산될 수 있습니다. bridge에는 별도의 catch가 없습니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. GetEasyUO

사용자 Windows registry EasyUO로부터 라인을 읽습니다. 이 단계에서는 `GetEasyUO`가 호출됩니다. 독서는 열쇠를 생성하거나 게임 세계에 접근하지 않습니다. 레거시 registry 인터페이스는 GetGlobal와 다릅니다. 시스템 액세스 오류 registry가 확산될 수 있습니다. bridge에는 별도의 catch가 없습니다.

```csharp
public string GetEasyUO(InjectionValue number) => bridge.GetEasyUO(NumberConversions.ToInt(number));
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `GetEasyUO`.

#### 2. GetEasyUO

`GetEasyUO` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public string GetEasyUO(int number)
        {
            if (!OperatingSystem.IsWindows())
            {
                return string.Empty;
            }
            using RegistryKey key = Registry.CurrentUser.OpenSubKey(@"Software\EasyUO", false);
            return key?.GetValue(number.ToString(CultureInfo.InvariantCulture))?.ToString()
                ?? key?.GetValue("*" + number.ToString(CultureInfo.InvariantCulture))?.ToString()
                ?? string.Empty;
        }
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetEasyUO`.

외부 명령의 결과: String - 값 HKCU\Software\EasyUO\<number>; 존재하지 않는 경우 *<number> 이름이 확인됩니다. 키/값이 없거나 Windows 외부에 있는 경우 빈 문자열이 반환됩니다.


## 예제

### 항목 1 읽기

```vb
# 항목 1 읽기
#
# 사용자 Windows registry EasyUO로부터 라인을 읽습니다.
#
# String - 값 HKCU\Software\EasyUO\<number>; 존재하지 않는 경우 *<number> 이름이 확인됩니다. 키/값이 없거나 Windows 외부에
# 있는 경우 빈 문자열이 반환됩니다.

SUB Main()
    # 1라는 이름을 먼저 읽은 다음 *1를 읽습니다.

    # 1라는 이름을 먼저 읽은 다음 *1를 읽습니다.
    VAR value = UO.GetEasyUO(1)
    UO.Print(value)
END SUB
```

**매개변수 및 실행 설명:**

- 1라는 이름을 먼저 읽은 다음 *1를 읽습니다.

### 빈 결과 확인

```vb
# 빈 결과 확인
#
# 사용자 Windows registry EasyUO로부터 라인을 읽습니다.
#
# String - 값 HKCU\Software\EasyUO\<number>; 존재하지 않는 경우 *<number> 이름이 확인됩니다. 키/값이 없거나 Windows 외부에
# 있는 경우 빈 문자열이 반환됩니다.

SUB Main()
    # 빈 문자열은 값이 없거나 빈 텍스트로 저장될 수 있습니다.

    # 빈 문자열은 값이 없거나 빈 텍스트로 저장될 수 있습니다.
    VAR value = UO.GetEasyUO(999)
    IF Len(value) = 0 THEN
        UO.Print('empty')
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 빈 문자열은 값이 없거나 빈 텍스트로 저장될 수 있습니다.

### 저장된 번호

```vb
# 저장된 번호
#
# 사용자 Windows registry EasyUO로부터 라인을 읽습니다.
#
# String - 값 HKCU\Software\EasyUO\<number>; 존재하지 않는 경우 *<number> 이름이 확인됩니다. 키/값이 없거나 Windows 외부에
# 있는 경우 빈 문자열이 반환됩니다.

SUB Main()
    # 숫자는 개체의 serial가 아닌 registry value를 식별합니다.

    # 숫자는 개체의 serial가 아닌 registry value를 식별합니다.
    VAR number = 2
    VAR value = UO.GetEasyUO(number)
    UO.Print(value)
END SUB
```

**매개변수 및 실행 설명:**

- 숫자는 개체의 serial가 아닌 registry value를 식별합니다.

---

[ru](API-UO-GetEasyUO) · [en](API-UO-GetEasyUO-en) · [uk](API-UO-GetEasyUO-uk) · [de](API-UO-GetEasyUO-de) · [fr](API-UO-GetEasyUO-fr) · [it](API-UO-GetEasyUO-it) · [es](API-UO-GetEasyUO-es) · [zh-tw](API-UO-GetEasyUO-zh-tw) · [ja](API-UO-GetEasyUO-ja) · [ko](API-UO-GetEasyUO-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
