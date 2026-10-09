# InStrRev

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

텍스트가 마지막으로 나타나는 위치를 찾습니다. 경로와 파일 이름, 확장자, 범주의 마지막 부분을 나누는 데 유용합니다.

## 정확한 구문

```text
InStrRev(value:String, search:String) -> Integer
```

## 매개변수

- `value` — 설정 또는 이미 읽은 일지 줄 등의 입력 문자열입니다. 함수 자체는 일지를 읽지 않습니다.
- `search` — 검색할 부분 문자열로 ""도 가능합니다. 대소문자를 무시하려면 먼저 두 문자열에 LCase를 적용할 수 있습니다. 함수의 별도 모드가 아닙니다.

## 반환값

Integer: 1부터 시작하는 마지막 일치 위치이며 없으면 0입니다. 빈 검색은 Len(value)+1이고 빈 입력에도 1입니다. 인자는 둘뿐이며 별도 시작 위치는 없습니다. True와 비교하지 말고 result > 0을 확인하세요.

## 동작

- 로컬 텍스트 처리로 패킷이나 게임 동작이 없고 입력도 바꾸지 않습니다. 위치와 길이는 UTF-16 단위입니다. emoji는 두 단위일 수 있으며 UTF-8 바이트나 보이는 문자 수와 다릅니다. 대소문자를 구분하는 정확한 검색이며 추가 비교 모드나 정규식 인자는 없습니다.
- [InStr](API-InStr-ko) · [InStrRev](API-InStrRev-ko) · [mid](API-mid-ko)

### 내부 함수: 호출부터 결과까지

로컬 텍스트 처리로 패킷이나 게임 동작이 없고 입력도 바꾸지 않습니다. 위치와 길이는 UTF-16 단위입니다. emoji는 두 단위일 수 있으며 UTF-8 바이트나 보이는 문자 수와 다릅니다. 대소문자를 구분하는 정확한 검색이며 추가 비교 모드나 정규식 인자는 없습니다.

#### 1. BasicInStrRev

설정 또는 이미 읽은 일지 줄 등의 입력 문자열입니다. 함수 자체는 일지를 읽지 않습니다. 검색할 부분 문자열로 ""도 가능합니다. 대소문자를 무시하려면 먼저 두 문자열에 LCase를 적용할 수 있습니다. 함수의 별도 모드가 아닙니다.

Integer: 1부터 시작하는 마지막 일치 위치이며 없으면 0입니다. 빈 검색은 Len(value)+1이고 빈 입력에도 1입니다. 인자는 둘뿐이며 별도 시작 위치는 없습니다. True와 비교하지 말고 result > 0을 확인하세요.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 함수 `BasicInStrRev`.




## 예제

### InStrRev — 1

```vb
# InStrRev — 1
#
# 텍스트가 마지막으로 나타나는 위치를 찾습니다. 경로와 파일 이름, 확장자, 범주의 마지막 부분을 나누는 데 유용합니다.
#
# Integer: 1부터 시작하는 마지막 일치 위치이며 없으면 0입니다. 빈 검색은 Len(value)+1이고 빈 입력에도 1입니다. 인자는 둘뿐이며 별도 시작 위치는
# 없습니다. True와 비교하지 말고 result > 0을 확인하세요.

SUB Main()
    # FileName은 "Scripts/harvest.sc"를 받아 마지막 /와 역슬래시 Chr(92)의 위치를 비교하고 더 뒤의 구분자 다음을 반환합니다:
    # harvest.sc. 구분자 없으면 전체, 끝이 구분자면 ""입니다. 파일을 열지 않습니다.

    RETURN FileName("Scripts/harvest.sc")
END SUB

SUB FileName(path)
    VAR p = InStrRev(path, "/")
    VAR other = InStrRev(path, Chr(92))
    IF other > p THEN
        p = other
    END IF
    RETURN Mid(path, p + 1)
END SUB
```

**매개변수 및 실행 설명:**

- FileName은 "Scripts/harvest.sc"를 받아 마지막 /와 역슬래시 Chr(92)의 위치를 비교하고 더 뒤의 구분자 다음을 반환합니다: harvest.sc. 구분자 없으면 전체, 끝이 구분자면 ""입니다. 파일을 열지 않습니다.

### InStrRev — 2

```vb
# InStrRev — 2
#
# 텍스트가 마지막으로 나타나는 위치를 찾습니다. 경로와 파일 이름, 확장자, 범주의 마지막 부분을 나누는 데 유용합니다.
#
# Integer: 1부터 시작하는 마지막 일치 위치이며 없으면 0입니다. 빈 검색은 Len(value)+1이고 빈 입력에도 1입니다. 인자는 둘뿐이며 별도 시작 위치는
# 없습니다. True와 비교하지 말고 result > 0을 확인하세요.

SUB Main()
    # FileStem은 경로 없는 "harvest.logs.sc"만 받습니다. 마지막 점으로 확장자를 나눠 harvest.logs를 반환합니다. 점이 없으면 그대로, 유일한
    # 점이 처음이면 빈 이름 줄기입니다. 파일 이름은 바꾸지 않습니다.

    RETURN FileStem("harvest.logs.sc")
END SUB

SUB FileStem(name)
    VAR p = InStrRev(name, ".")
    IF p = 0 THEN
        RETURN name
    END IF
    RETURN Left(name, p - 1)
END SUB
```

**매개변수 및 실행 설명:**

- FileStem은 경로 없는 "harvest.logs.sc"만 받습니다. 마지막 점으로 확장자를 나눠 harvest.logs를 반환합니다. 점이 없으면 그대로, 유일한 점이 처음이면 빈 이름 줄기입니다. 파일 이름은 바꾸지 않습니다.

### InStrRev — 3

```vb
# InStrRev — 3
#
# 텍스트가 마지막으로 나타나는 위치를 찾습니다. 경로와 파일 이름, 확장자, 범주의 마지막 부분을 나누는 데 유용합니다.
#
# Integer: 1부터 시작하는 마지막 일치 위치이며 없으면 0입니다. 빈 검색은 Len(value)+1이고 빈 입력에도 1입니다. 인자는 둘뿐이며 별도 시작 위치는
# 없습니다. True와 비교하지 말고 result > 0을 확인하세요.

SUB Main()
    # ParentCategory는 "craft/mining/logs"를 받습니다. 마지막 /는 13이고 Left(text,p-1)은 craft/mining입니다. /가 없으면
    # ""를 반환하며 그룹을 바꾸지 않습니다.

    RETURN ParentCategory("craft/mining/logs")
END SUB

SUB ParentCategory(text)
    VAR p = InStrRev(text, "/")
    IF p = 0 THEN
        RETURN ""
    END IF
    RETURN Left(text, p - 1)
END SUB
```

**매개변수 및 실행 설명:**

- ParentCategory는 "craft/mining/logs"를 받습니다. 마지막 /는 13이고 Left(text,p-1)은 craft/mining입니다. /가 없으면 ""를 반환하며 그룹을 바꾸지 않습니다.

---

[ru](API-InStrRev) · [en](API-InStrRev-en) · [uk](API-InStrRev-uk) · [de](API-InStrRev-de) · [fr](API-InStrRev-fr) · [it](API-InStrRev-it) · [es](API-InStrRev-es) · [zh-tw](API-InStrRev-zh-tw) · [ja](API-InStrRev-ja) · [ko](API-InStrRev-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
