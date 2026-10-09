# UO.ScanInt

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

문자열의 position에서 시작하여 첫 번째 부호 있는 decimal/hex 숫자를 찾습니다.

## 정확한 구문

```text
UO.ScanInt(textValue:Any, startValue:Any) -> Integer
```

## 매개변수

- `textValue` — ToString를 통해 문자 메시지를 보내세요. 정규식 [-+]?(?:0[xX][0-9A-Fa-f]+|\d+)의 첫 번째 일치 항목을 검색합니다.
- `startValue` — Integer, 제로 위치 UTF-16. 0..text.Length로 제한됩니다. 1의 색인이 아닙니다.

## 반환값

Integer는 처음으로 인식되는 32 비트 번호입니다. 일치하는 항목이 없거나 숫자가 맞지 않습니다. - 0; 진정한 0은 또한 0를 제공합니다.

## 동작

- Regex.Match는 Substring(start)에 적용됩니다. 첫 번째 일치 항목이 TryStr2Int 변환에 실패하면 다음 숫자는 검색되지 않습니다. .5와 같은 분수 부분은 숫자 토큰에 포함되지 않습니다.
- 음수 start는 0가 되고, 줄 끝 너머의 start는 text.Length가 되며 결과는 0가 됩니다. 원래 줄은 변경되지 않습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ScanInt

문자열의 position에서 시작하여 첫 번째 부호 있는 decimal/hex 숫자를 찾습니다.

Regex.Match는 Substring(start)에 적용됩니다. 첫 번째 일치 항목이 TryStr2Int 변환에 실패하면 다음 숫자는 검색되지 않습니다. .5와 같은 분수 부분은 숫자 토큰에 포함되지 않습니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ScanInt`.

#### 2. TryStr2Int

Regex.Match는 Substring(start)에 적용됩니다. 첫 번째 일치 항목이 TryStr2Int 변환에 실패하면 다음 숫자는 검색되지 않습니다. .5와 같은 분수 부분은 숫자 토큰에 포함되지 않습니다.

Integer는 처음으로 인식되는 32 비트 번호입니다. 일치하는 항목이 없거나 숫자가 맞지 않습니다. - 0; 진정한 0은 또한 0를 제공합니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/NumberConversions.cs`; 기능 `TryStr2Int`.

음수 start는 0가 되고, 줄 끝 너머의 start는 text.Length가 되며 결과는 0가 됩니다. 원래 줄은 변경되지 않습니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 문자열의 position에서 시작하여 첫 번째 부호 있는 decimal/hex 숫자를 찾습니다.
#
# Integer는 처음으로 인식되는 32 비트 번호입니다. 일치하는 항목이 없거나 숫자가 맞지 않습니다. - 0;
# 실제 0은 또한 0를 제공합니다.

Sub Main()
    # 문자열의 position에서 시작하여 첫 번째 부호 있는 decimal/hex 숫자를 찾습니다.

    # 문자열의 position에서 시작하여 첫 번째 부호 있는 decimal/hex 숫자를 찾습니다.
    UO.Print(UO.ScanInt("gold=123", 0))
End Sub
```

**매개변수 및 실행 설명:**

- 문자열의 position에서 시작하여 첫 번째 부호 있는 decimal/hex 숫자를 찾습니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 문자열의 position에서 시작하여 첫 번째 부호 있는 decimal/hex 숫자를 찾습니다.
#
# Integer는 처음으로 인식되는 32 비트 번호입니다. 일치하는 항목이 없거나 숫자가 맞지 않습니다. - 0;
# 실제 0은 또한 0를 제공합니다.

Sub Main()
    # Regex.Match는 Substring(start)에 적용됩니다. 첫 번째 일치 항목이 변환에 실패한 경우
    # TryStr2Int, 다음 번호는 검색되지 않습니다. .5와 같은 분수 부분은 숫자 토큰에 포함되지 않습니다.

    # Regex.Match는 Substring(start)에 적용됩니다. 첫 번째 일치 항목이 TryStr2Int 변환에 실패하면 다음 숫자는 검색되지 않습니다. .5와 같은 분수 부분은 숫자 토큰에 포함되지 않습니다.
    UO.Print(UO.ScanInt("-7 0xFF", 3))
End Sub
```

**매개변수 및 실행 설명:**

- Regex.Match는 Substring(start)에 적용됩니다. 첫 번째 일치 항목이 TryStr2Int 변환에 실패하면 다음 숫자는 검색되지 않습니다. .5와 같은 분수 부분은 숫자 토큰에 포함되지 않습니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 문자열의 position에서 시작하여 첫 번째 부호 있는 decimal/hex 숫자를 찾습니다.
#
# Integer는 처음으로 인식되는 32 비트 번호입니다. 일치하는 항목이 없거나 숫자가 맞지 않습니다. - 0;
# 실제 0은 또한 0를 제공합니다.

Sub Main()
    # 음수 start는 0가 되고, 줄 끝 너머의 start는 text.Length가 되며 결과는 0가 됩니다. 원본
    # 줄은 바뀌지 않습니다.

    # 음수 start는 0가 되고, 줄 끝 너머의 start는 text.Length가 되며 결과는 0가 됩니다. 원래 줄은 변경되지 않습니다.
    Dim text = "count=0x20"
    Dim amount = UO.ScanInt(text, 6)
    UO.Print(amount)
End Sub
```

**매개변수 및 실행 설명:**

- 음수 start는 0가 되고, 줄 끝 너머의 start는 text.Length가 되며 결과는 0가 됩니다. 원래 줄은 변경되지 않습니다.

---

[ru](API-UO-ScanInt) · [en](API-UO-ScanInt-en) · [uk](API-UO-ScanInt-uk) · [de](API-UO-ScanInt-de) · [fr](API-UO-ScanInt-fr) · [it](API-UO-ScanInt-it) · [es](API-UO-ScanInt-es) · [zh-tw](API-UO-ScanInt-zh-tw) · [ja](API-UO-ScanInt-ja) · [ko](API-UO-ScanInt-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
