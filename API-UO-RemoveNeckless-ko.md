# UO.RemoveNeckless

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

Neck 레이어에서 항목 제거를 요청합니다.

## 정확한 구문

```text
UO.RemoveNeckless() -> Unit
```

## 매개변수

매개변수가 없습니다.

## 반환값

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- ExecuteLegacyManualAlias는 Unequip("Neck")를 호출합니다. ConvertLayer는 숫자 레이어를 선택하고 bridge.Unequip는 배낭으로의 전송을 요청합니다.
- legacy 명령의 내부 Unequip(1/0) 결과는 폐기됩니다. 별도의 회선으로 전화하세요. 아이템/배낭이 없을 경우 요청이 실행되지 않을 수 있습니다. 호출 후 ObjAtLayer 검사는 로컬 상태만 읽습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteLegacyManualAlias

Neck 레이어에서 항목 제거를 요청합니다.

ExecuteLegacyManualAlias는 Unequip("Neck")를 호출합니다. ConvertLayer는 숫자 레이어를 선택하고 bridge.Unequip는 배낭으로의 전송을 요청합니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteLegacyManualAlias`.

#### 2. Unequip

ExecuteLegacyManualAlias는 Unequip("Neck")를 호출합니다. ConvertLayer는 숫자 레이어를 선택하고 bridge.Unequip는 배낭으로의 전송을 요청합니다.

legacy 명령의 내부 Unequip(1/0) 결과는 폐기됩니다. 별도의 회선으로 전화하세요. 아이템/배낭이 없을 경우 요청이 실행되지 않을 수 있습니다. 호출 후 ObjAtLayer 검사는 로컬 상태만 읽습니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `Unequip`.

#### 3. Unequip

legacy 명령의 내부 Unequip(1/0) 결과는 폐기됩니다. 별도의 회선으로 전화하세요. 아이템/배낭이 없을 경우 요청이 실행되지 않을 수 있습니다. 호출 후 ObjAtLayer 검사는 로컬 상태만 읽습니다.

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `Unequip`.

legacy 명령의 내부 Unequip(1/0) 결과는 폐기됩니다. 별도의 회선으로 전화하세요. 아이템/배낭이 없을 경우 요청이 실행되지 않을 수 있습니다. 호출 후 ObjAtLayer 검사는 로컬 상태만 읽습니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# Neck 레이어에서 항목 제거를 요청합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # Neck 레이어에서 항목 제거를 요청합니다.

    # Neck 레이어에서 항목 제거를 요청합니다.
    UO.RemoveNeckless()
End Sub
```

**매개변수 및 실행 설명:**

- Neck 레이어에서 항목 제거를 요청합니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# Neck 레이어에서 항목 제거를 요청합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # ExecuteLegacyManualAlias는 Unequip("Neck")를 호출합니다. ConvertLayer는 숫자 레이어를 선택하고,
    # bridge.Unequip는 배낭으로의 이동을 요청합니다.

    # ExecuteLegacyManualAlias는 Unequip("Neck")를 호출합니다. ConvertLayer는 숫자 레이어를 선택하고 bridge.Unequip는 배낭으로의 전송을 요청합니다.
    UO.Print(UO.ObjAtLayer("Neck"))
    UO.RemoveNeckless()
End Sub
```

**매개변수 및 실행 설명:**

- ExecuteLegacyManualAlias는 Unequip("Neck")를 호출합니다. ConvertLayer는 숫자 레이어를 선택하고 bridge.Unequip는 배낭으로의 전송을 요청합니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# Neck 레이어에서 항목 제거를 요청합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # legacy 명령의 내부 Unequip(1/0) 결과는 폐기됩니다. 따로 전화해
    # 라인. 아이템/배낭이 없을 경우 요청이 실행되지 않을 수 있습니다. 이후 ObjAtLayer 확인 중
    # 호출은 로컬 상태만 읽습니다.

    # legacy 명령의 내부 Unequip(1/0) 결과는 폐기됩니다. 별도의 회선으로 전화하세요. 아이템/배낭이 없을 경우 요청이 실행되지 않을 수 있습니다. 호출 후 ObjAtLayer 검사는 로컬 상태만 읽습니다.
    UO.RemoveNeckless()
    UO.Wait(500)
    UO.Print(UO.ObjAtLayer("Neck"))
End Sub
```

**매개변수 및 실행 설명:**

- legacy 명령의 내부 Unequip(1/0) 결과는 폐기됩니다. 별도의 회선으로 전화하세요. 아이템/배낭이 없을 경우 요청이 실행되지 않을 수 있습니다. 호출 후 ObjAtLayer 검사는 로컬 상태만 읽습니다.

---

[ru](API-UO-RemoveNeckless) · [en](API-UO-RemoveNeckless-en) · [uk](API-UO-RemoveNeckless-uk) · [de](API-UO-RemoveNeckless-de) · [fr](API-UO-RemoveNeckless-fr) · [it](API-UO-RemoveNeckless-it) · [es](API-UO-RemoveNeckless-es) · [zh-tw](API-UO-RemoveNeckless-zh-tw) · [ja](API-UO-RemoveNeckless-ja) · [ko](API-UO-RemoveNeckless-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
