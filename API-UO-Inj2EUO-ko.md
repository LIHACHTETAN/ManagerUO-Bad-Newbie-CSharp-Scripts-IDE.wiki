# UO.Inj2EUO

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

EasyUO에 대해 문자 A..Z를 사용하여 32 비트 번호 serial를 인코딩합니다.

## 정확한 구문

```text
UO.Inj2EUO(serialValue:Any) -> String
```

## 매개변수

- `serialValue` — 비트를 보존하면서 NumberConversions.ToInt부터 unsigned uint까지 번호를 매깁니다. 별칭의 경우 먼저 GetSerial/Hex2Int를 가져옵니다.

## 반환값

String - A=0..Z=25인 일반 기본 숫자 26입니다. 0은 "A"를 제공합니다. 이것은 hex 또는 개체 이름이 아닙니다.

## 동작

- 알고리즘은 문자 A + value % 26를 왼쪽에 삽입하고 uint를 26로 0으로 나눕니다. 이는 Excel A1 열 번호가 아닌 프로젝트 자체 변환입니다.
- EUO2Inj는 hex 문자열로의 역변환을 수행합니다. 인코딩은 객체를 생성하지 않으며 클라이언트에서 객체를 요청하지도 않습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. Inj2EUO

EasyUO에 대해 문자 A..Z를 사용하여 32 비트 번호 serial를 인코딩합니다.

알고리즘은 문자 A + value % 26를 왼쪽에 삽입하고 uint를 26로 0으로 나눕니다. 이는 Excel A1 열 번호가 아닌 프로젝트 자체 변환입니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `Inj2EUO`.

#### 2. EUO2Inj

알고리즘은 문자 A + value % 26를 왼쪽에 삽입하고 uint를 26로 0으로 나눕니다. 이는 Excel A1 열 번호가 아닌 프로젝트 자체 변환입니다.

String - A=0..Z=25인 일반 기본 숫자 26입니다. 0은 "A"를 제공합니다. 이것은 hex 또는 개체 이름이 아닙니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `EUO2Inj`.

EUO2Inj는 hex 문자열로의 역변환을 수행합니다. 인코딩은 객체를 생성하지 않으며 클라이언트에서 객체를 요청하지도 않습니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# EasyUO에 대해 문자 A..Z를 사용하여 32 비트 번호 serial를 인코딩합니다.
#
# String - A=0..Z=25인 일반 기본 숫자 26입니다. 0은 "A"를 제공합니다. 이것은 hex 또는 개체 이름이 아닙니다.

Sub Main()
    # EasyUO에 대해 문자 A..Z를 사용하여 32 비트 번호 serial를 인코딩합니다.

    # EasyUO에 대해 문자 A..Z를 사용하여 32 비트 번호 serial를 인코딩합니다.
    UO.Print(UO.Inj2EUO(0))
End Sub
```

**매개변수 및 실행 설명:**

- EasyUO에 대해 문자 A..Z를 사용하여 32 비트 번호 serial를 인코딩합니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# EasyUO에 대해 문자 A..Z를 사용하여 32 비트 번호 serial를 인코딩합니다.
#
# String - A=0..Z=25인 일반 기본 숫자 26입니다. 0은 "A"를 제공합니다. 이것은 hex 또는 개체 이름이 아닙니다.

Sub Main()
    # 알고리즘은 문자 A + value % 26를 왼쪽에 삽입하고 uint를 26로 0으로 나눕니다. 이것은 당신 자신의 것입니다
    # Excel A1 열 번호가 아닌 프로젝트 변환입니다.

    # 알고리즘은 문자 A + value % 26를 왼쪽에 삽입하고 uint를 26로 0으로 나눕니다. 이는 Excel A1 열 번호가 아닌 프로젝트 자체 변환입니다.
    UO.Print(UO.Inj2EUO(26))
    UO.Print(UO.Inj2EUO(25))
End Sub
```

**매개변수 및 실행 설명:**

- 알고리즘은 문자 A + value % 26를 왼쪽에 삽입하고 uint를 26로 0으로 나눕니다. 이는 Excel A1 열 번호가 아닌 프로젝트 자체 변환입니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# EasyUO에 대해 문자 A..Z를 사용하여 32 비트 번호 serial를 인코딩합니다.
#
# String - A=0..Z=25인 일반 기본 숫자 26입니다. 0은 "A"를 제공합니다. 이것은 hex 또는 개체 이름이 아닙니다.

Sub Main()
    # EUO2Inj는 hex 문자열로의 역변환을 수행합니다. 코딩은 객체를 생성하지 않으며,
    # 클라이언트에게 요청합니다.

    # EUO2Inj는 hex 문자열로의 역변환을 수행합니다. 인코딩은 객체를 생성하지 않으며 클라이언트에서 객체를 요청하지도 않습니다.
    Dim value = UO.Hex2Int("0x40001234")
    Dim encoded = UO.Inj2EUO(value)
    UO.Print(encoded)
    UO.Print(UO.EUO2Inj(encoded))
End Sub
```

**매개변수 및 실행 설명:**

- EUO2Inj는 hex 문자열로의 역변환을 수행합니다. 인코딩은 객체를 생성하지 않으며 클라이언트에서 객체를 요청하지도 않습니다.

---

[ru](API-UO-Inj2EUO) · [en](API-UO-Inj2EUO-en) · [uk](API-UO-Inj2EUO-uk) · [de](API-UO-Inj2EUO-de) · [fr](API-UO-Inj2EUO-fr) · [it](API-UO-Inj2EUO-it) · [es](API-UO-Inj2EUO-es) · [zh-tw](API-UO-Inj2EUO-zh-tw) · [ja](API-UO-Inj2EUO-ja) · [ko](API-UO-Inj2EUO-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
