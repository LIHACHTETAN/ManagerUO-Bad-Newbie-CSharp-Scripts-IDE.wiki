# UO.SetMulPath

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

경로 문자열 mulPath를 runtime에 저장합니다.

## 정확한 구문

```text
UO.SetMulPath(pathValue:Any) -> Unit
```

## 매개변수

- `pathValue` — ToString를 통한 문자 메시지; 전송된 상태로 저장됩니다.

## 반환값

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- mulPath = ToString 또는 빈 문자열을 할당합니다. 파일이 열리지 않고 지도 데이터가 다시 로드되지 않으며 이 기능으로 경로 가용성을 확인하지 않습니다.
- 현재 runtime의 compatibility 스토리지입니다. private mulPath/showZ 프로젝트에는 소비자가 없습니다. 변경 사항은 assets를 재설정하거나 고도 표시를 변경하지 않습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. SetMulPath

경로 문자열 mulPath를 runtime에 저장합니다.

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `SetMulPath`.

현재 runtime의 compatibility 스토리지입니다. private mulPath/showZ 프로젝트에는 소비자가 없습니다. 변경 사항은 assets를 재설정하거나 고도 표시를 변경하지 않습니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 경로 문자열 mulPath를 runtime에 저장합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 경로 문자열 mulPath를 runtime에 저장합니다.

    # 경로 문자열 mulPath를 runtime에 저장합니다.
    UO.SetMulPath("C:\Ultima Online")
End Sub
```

**매개변수 및 실행 설명:**

- 경로 문자열 mulPath를 runtime에 저장합니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 경로 문자열 mulPath를 runtime에 저장합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # mulPath = ToString 또는 빈 문자열을 할당합니다. 파일이 열리지 않습니다. 카드 데이터가 열리지 않습니다.
    # 재부팅되고 경로 가용성은 이 기능으로 확인되지 않습니다.

    # mulPath = ToString 또는 빈 문자열을 할당합니다. 파일이 열리지 않고 지도 데이터가 다시 로드되지 않으며 이 기능으로 경로 가용성을 확인하지 않습니다.
    UO.SetMulPath("")
End Sub
```

**매개변수 및 실행 설명:**

- mulPath = ToString 또는 빈 문자열을 할당합니다. 파일이 열리지 않고 지도 데이터가 다시 로드되지 않으며 이 기능으로 경로 가용성을 확인하지 않습니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 경로 문자열 mulPath를 runtime에 저장합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 현재 runtime의 compatibility 스토리지입니다. private 프로젝트에는 소비자가 없습니다.
    # mulPath/showZ; 변경 사항은 assets를 재설정하거나 고도 표시를 변경하지 않습니다.

    # 현재 runtime의 compatibility 스토리지입니다. private mulPath/showZ 프로젝트에는 소비자가 없습니다. 변경 사항은 assets를 재설정하거나 고도 표시를 변경하지 않습니다.
    ApplyValue("C:\Ultima Online")
End Sub

Sub ApplyValue(value)
    # value는 숨겨진 개체 검색 없이 전송됩니다.
    UO.SetMulPath(value)
End Sub
```

**매개변수 및 실행 설명:**

- 현재 runtime의 compatibility 스토리지입니다. private mulPath/showZ 프로젝트에는 소비자가 없습니다. 변경 사항은 assets를 재설정하거나 고도 표시를 변경하지 않습니다.

---

[ru](API-UO-SetMulPath) · [en](API-UO-SetMulPath-en) · [uk](API-UO-SetMulPath-uk) · [de](API-UO-SetMulPath-de) · [fr](API-UO-SetMulPath-fr) · [it](API-UO-SetMulPath-it) · [es](API-UO-SetMulPath-es) · [zh-tw](API-UO-SetMulPath-zh-tw) · [ja](API-UO-SetMulPath-ja) · [ko](API-UO-SetMulPath-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
