# UO.GetFlags

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

알려진 로컬 개체에서 비트마스크 Entity.Flags를 읽습니다.

## 정확한 구문

```text
UO.GetFlags(id:Any) -> Integer
```

## 매개변수

- `id` — Serial 개체 또는 지원되는 이름 self/backpack/lasttarget/저장된 개체; 숫자 문자열과 0x 문자열은 runtime에서 허용됩니다.

## 반환값

Integer - 원본 Entity.Flags. 알 수 없거나 누락된 Entity는 0를 반환합니다. 그것은 논리적 결과가 아닌 마스크입니다.

## 동작

- GetObject가 링크를 확인한 다음 bridge.World.Get가 게임 스트림에서 Entity.Flags를 읽습니다. null 값은 플래그나 모델이 없는 객체를 의미할 수 있습니다. Exists는 이러한 경우를 분리합니다. 이 명령은 상태 업데이트를 요청하지 않습니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. GetFlags

알려진 로컬 개체에서 비트마스크 Entity.Flags를 읽습니다. 이 단계에서는 `GetFlags`가 호출됩니다. GetObject가 링크를 확인한 다음 bridge.World.Get가 게임 스트림에서 Entity.Flags를 읽습니다. null 값은 플래그나 모델이 없는 객체를 의미할 수 있습니다. Exists는 이러한 경우를 분리합니다. 이 명령은 상태 업데이트를 요청하지 않습니다.

```csharp
public int GetFlags(InjectionValue id) => bridge.GetFlags(GetObject(id));
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `GetFlags`.

#### 2. GetFlags

`GetFlags` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. 이 단계에서는 `Get`가 호출됩니다.

```csharp
public int GetFlags(int id) => Invoke(() => _world.Get((uint)id) is Entity entity ? (int)entity.Flags : 0);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetFlags`.

외부 명령의 결과: Integer - 원본 Entity.Flags. 알 수 없거나 누락된 Entity는 0를 반환합니다. 그것은 논리적 결과가 아닌 마스크입니다.


## 예제

### 자신을 신고하세요

```vb
# 자신을 신고하세요
#
# 알려진 로컬 개체에서 비트마스크 Entity.Flags를 읽습니다.
#
# Integer - 원본 Entity.Flags. 알 수 없거나 누락된 Entity는 0를 반환합니다. 그것은 논리적 결과가 아닌 마스크입니다.

SUB Main()
    # 현재 캐릭터의 마스크가 표시됩니다.

    # 현재 캐릭터의 마스크가 표시됩니다.
    VAR flags = UO.GetFlags('self')
    UO.Print(STR(flags))
END SUB
```

**매개변수 및 실행 설명:**

- 현재 캐릭터의 마스크가 표시됩니다.

### 알려진 대상 플래그

```vb
# 알려진 대상 플래그
#
# 알려진 로컬 개체에서 비트마스크 Entity.Flags를 읽습니다.
#
# Integer - 원본 Entity.Flags. 알 수 없거나 누락된 Entity는 0를 반환합니다. 그것은 논리적 결과가 아닌 마스크입니다.

SUB Main()
    # Exists 검사는 누락된 모델을 구별합니다.

    # Exists 검사는 누락된 모델을 구별합니다.
    VAR id = UO.LastTarget()
    IF UO.Exists(id) THEN
        VAR flags = UO.GetFlags(id)
        UO.Print(STR(flags))
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- Exists 검사는 누락된 모델을 구별합니다.

### serial 누락

```vb
# serial 누락
#
# 알려진 로컬 개체에서 비트마스크 Entity.Flags를 읽습니다.
#
# Integer - 원본 Entity.Flags. 알 수 없거나 누락된 Entity는 0를 반환합니다. 그것은 논리적 결과가 아닌 마스크입니다.

SUB Main()
    # null serial는 일반적으로 Entity와 일치하지 않으며 0를 반환합니다.

    # null serial는 일반적으로 Entity와 일치하지 않으며 0를 반환합니다.
    VAR flags = UO.GetFlags(0)
    UO.Print(STR(flags))
END SUB
```

**매개변수 및 실행 설명:**

- null serial는 일반적으로 Entity와 일치하지 않으며 0를 반환합니다.

---

[ru](API-UO-GetFlags) · [en](API-UO-GetFlags-en) · [uk](API-UO-GetFlags-uk) · [de](API-UO-GetFlags-de) · [fr](API-UO-GetFlags-fr) · [it](API-UO-GetFlags-it) · [es](API-UO-GetFlags-es) · [zh-tw](API-UO-GetFlags-zh-tw) · [ja](API-UO-GetFlags-ja) · [ko](API-UO-GetFlags-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
