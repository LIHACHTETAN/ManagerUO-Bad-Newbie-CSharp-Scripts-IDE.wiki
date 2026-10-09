# mid

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

설정값이나 기록 필드처럼 텍스트 일부를 추출합니다. 이 엔진의 두 형식은 인덱스 시작점이 다릅니다.

## 정확한 구문

```text
mid(str:String, start:Integer, length:Integer) -> String
mid(value:String, start:Integer) -> String
```

## 매개변수

- `value` — 설정 또는 이미 읽은 일지 줄 등의 입력 문자열입니다. 함수 자체는 일지를 읽지 않습니다.
- `str` — 설정 또는 이미 읽은 일지 줄 등의 입력 문자열입니다. 함수 자체는 일지를 읽지 않습니다.
- `start` — Mid(value,start)는 1부터 시작하며 start <= 1은 처음입니다. Mid(str,start,length)는 0부터 시작하고 음수 start는 ""입니다. 세 번째 인자를 빼면 인덱스도 조정하세요.
- `length` — 세 인자 형식에서만 쓰는 최대 UTF-16 단위 수입니다. length <= 0이면 ""이고 너무 길면 남은 부분까지입니다. 두 인자 형식은 나머지 전체입니다.

## 반환값

String: 선택한 텍스트이며 끝을 넘으면 ""입니다. Mid("abc",2) = "bc", Mid("abc",2,1) = "c"입니다. InStr 위치 p의 문자를 포함하려면 Mid(text,p) 또는 Mid(text,p-1,length), 그 뒤부터면 Mid(text,p+1) 또는 Mid(text,p,length)입니다.

## 동작

- 로컬 텍스트 처리로 패킷이나 게임 동작이 없고 입력도 바꾸지 않습니다. 위치와 길이는 UTF-16 단위입니다. emoji는 두 단위일 수 있으며 UTF-8 바이트나 보이는 문자 수와 다릅니다. 대소문자를 구분하는 정확한 검색이며 추가 비교 모드나 정규식 인자는 없습니다.
- [InStr](API-InStr-ko) · [InStrRev](API-InStrRev-ko) · [mid](API-mid-ko)

### 내부 함수: 호출부터 결과까지

로컬 텍스트 처리로 패킷이나 게임 동작이 없고 입력도 바꾸지 않습니다. 위치와 길이는 UTF-16 단위입니다. emoji는 두 단위일 수 있으며 UTF-8 바이트나 보이는 문자 수와 다릅니다. 대소문자를 구분하는 정확한 검색이며 추가 비교 모드나 정규식 인자는 없습니다.

#### 1. BasicMid

설정 또는 이미 읽은 일지 줄 등의 입력 문자열입니다. 함수 자체는 일지를 읽지 않습니다. Mid(value,start)는 1부터 시작하며 start <= 1은 처음입니다. Mid(str,start,length)는 0부터 시작하고 음수 start는 ""입니다. 세 번째 인자를 빼면 인덱스도 조정하세요.

String: 선택한 텍스트이며 끝을 넘으면 ""입니다. Mid("abc",2) = "bc", Mid("abc",2,1) = "c"입니다. InStr 위치 p의 문자를 포함하려면 Mid(text,p) 또는 Mid(text,p-1,length), 그 뒤부터면 Mid(text,p+1) 또는 Mid(text,p,length)입니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 함수 `BasicMid`.

#### 2. Mid

Mid(value,start)는 1부터 시작하며 start <= 1은 처음입니다. Mid(str,start,length)는 0부터 시작하고 음수 start는 ""입니다. 세 번째 인자를 빼면 인덱스도 조정하세요. 세 인자 형식에서만 쓰는 최대 UTF-16 단위 수입니다. length <= 0이면 ""이고 너무 길면 남은 부분까지입니다. 두 인자 형식은 나머지 전체입니다.

String: 선택한 텍스트이며 끝을 넘으면 ""입니다. Mid("abc",2) = "bc", Mid("abc",2,1) = "c"입니다. InStr 위치 p의 문자를 포함하려면 Mid(text,p) 또는 Mid(text,p-1,length), 그 뒤부터면 Mid(text,p+1) 또는 Mid(text,p,length)입니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InternalSubrutines.cs`; 함수 `Mid`.




## 예제

### mid — 1

```vb
# mid — 1
#
# 설정값이나 기록 필드처럼 텍스트 일부를 추출합니다. 이 엔진의 두 형식은 인덱스 시작점이 다릅니다.
#
# String: 선택한 텍스트이며 끝을 넘으면 ""입니다. Mid("abc",2) = "bc", Mid("abc",2,1) = "c"입니다. InStr 위치 p의 문자를
# 포함하려면 Mid(text,p) 또는 Mid(text,p-1,length), 그 뒤부터면 Mid(text,p+1) 또는 Mid(text,p,length)입니다.

SUB Main()
    # ReadSetting은 "loot=gold"를 받습니다. InStr가 =를 5에서 찾고 p < 2는 = 없음이나 빈 이름을 거부합니다. Mid(text,p+1)은 위치
    # 6부터 gold를 반환합니다. 빈 값은 허용하며 설정을 저장하지 않습니다.

    RETURN ReadSetting("loot=gold")
END SUB

SUB ReadSetting(text)
    VAR p = InStr(text, "=")
    IF p < 2 THEN
        RETURN ""
    END IF
    RETURN Mid(text, p + 1)
END SUB
```

**매개변수 및 실행 설명:**

- ReadSetting은 "loot=gold"를 받습니다. InStr가 =를 5에서 찾고 p < 2는 = 없음이나 빈 이름을 거부합니다. Mid(text,p+1)은 위치 6부터 gold를 반환합니다. 빈 값은 허용하며 설정을 저장하지 않습니다.

### mid — 2

```vb
# mid — 2
#
# 설정값이나 기록 필드처럼 텍스트 일부를 추출합니다. 이 엔진의 두 형식은 인덱스 시작점이 다릅니다.
#
# String: 선택한 텍스트이며 끝을 넘으면 ""입니다. Mid("abc",2) = "bc", Mid("abc",2,1) = "c"입니다. InStr 위치 p의 문자를
# 포함하려면 Mid(text,p) 또는 Mid(text,p-1,length), 그 뒤부터면 Mid(text,p+1) 또는 Mid(text,p,length)입니다.

SUB Main()
    # ReadField는 "qty=50;next"에서 =를 4, 다음 ;를 7에서 찾습니다. 세 인자 Mid는 0기준 p=4, 즉 = 다음부터 길이7-4-1=2를 가져와
    # "50"입니다. 숫자로 바꾸지 않습니다. 구분자 없음이나 빈 이름은 ""입니다.

    RETURN ReadField("qty=50;next")
END SUB

SUB ReadField(text)
    VAR p = InStr(text, "=")
    IF p < 2 THEN
        RETURN ""
    END IF
    VAR finish = InStr(p + 1, text, ";")
    IF finish = 0 THEN
        RETURN ""
    END IF
    RETURN Mid(text, p, finish - p - 1)
END SUB
```

**매개변수 및 실행 설명:**

- ReadField는 "qty=50;next"에서 =를 4, 다음 ;를 7에서 찾습니다. 세 인자 Mid는 0기준 p=4, 즉 = 다음부터 길이7-4-1=2를 가져와 "50"입니다. 숫자로 바꾸지 않습니다. 구분자 없음이나 빈 이름은 ""입니다.

### mid — 3

```vb
# mid — 3
#
# 설정값이나 기록 필드처럼 텍스트 일부를 추출합니다. 이 엔진의 두 형식은 인덱스 시작점이 다릅니다.
#
# String: 선택한 텍스트이며 끝을 넘으면 ""입니다. Mid("abc",2) = "bc", Mid("abc",2,1) = "c"입니다. InStr 위치 p의 문자를
# 포함하려면 Mid(text,p) 또는 Mid(text,p-1,length), 그 뒤부터면 Mid(text,p+1) 또는 Mid(text,p,length)입니다.

SUB Main()
    # UnpackPoint는 고정 길이 9인 "144516900"을 받습니다. 0기준 인덱스0,4,8과 길이4,4,1로 X,Y,Z를 선택해 "1445,1690,0"을
    # 반환합니다. 길이가 다르면 ""입니다. 예제 Z는 부호 없는 한 자리이며 일반적인 UO 좌표 형식이나 숫자 검증이 아닙니다.

    RETURN UnpackPoint("144516900")
END SUB

SUB UnpackPoint(record)
    IF Len(record) <> 9 THEN
        RETURN ""
    END IF
    VAR x = Mid(record, 0, 4)
    VAR y = Mid(record, 4, 4)
    VAR z = Mid(record, 8, 1)
    RETURN x + "," + y + "," + z
END SUB
```

**매개변수 및 실행 설명:**

- UnpackPoint는 고정 길이 9인 "144516900"을 받습니다. 0기준 인덱스0,4,8과 길이4,4,1로 X,Y,Z를 선택해 "1445,1690,0"을 반환합니다. 길이가 다르면 ""입니다. 예제 Z는 부호 없는 한 자리이며 일반적인 UO 좌표 형식이나 숫자 검증이 아닙니다.

---

[ru](API-mid) · [en](API-mid-en) · [uk](API-mid-uk) · [de](API-mid-de) · [fr](API-mid-fr) · [it](API-mid-it) · [es](API-mid-es) · [zh-tw](API-mid-zh-tw) · [ja](API-mid-ja) · [ko](API-mid-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
