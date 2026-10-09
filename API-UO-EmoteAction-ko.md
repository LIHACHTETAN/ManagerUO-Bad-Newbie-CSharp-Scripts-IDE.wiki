# UO.EmoteAction

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

캐릭터의 액션/애니메이션의 문자열 이름을 GameActions.EmoteAction로 보냅니다.

## 정확한 구문

```text
UO.EmoteAction(action:Any) -> Unit
```

## 매개변수

- `action` — bow 또는 salute와 같은 작업 이름. String로 변환되었습니다. 동작 인식은 GameActions에 의해 수행됩니다.

## 반환값

Unit - 반환 값이 없습니다.

## 동작

- 이것은 잡지에 문구를 인쇄하는 것이 아니라 캐릭터 액션입니다. 이 명령은 서버 확인을 반환하지 않으며 애니메이션을 기다리지 않습니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ExecuteLegacyManualAlias

캐릭터의 액션/애니메이션의 문자열 이름을 GameActions.EmoteAction로 보냅니다. 이 단계에서는 `EmoteAction`가 호출됩니다. 이것은 잡지에 문구를 인쇄하는 것이 아니라 캐릭터 액션입니다. 이 명령은 서버 확인을 반환하지 않으며 애니메이션을 기다리지 않습니다.

```csharp
case "emoteaction": bridge.EmoteAction(Text(0)); break;
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteLegacyManualAlias`.

#### 2. EmoteAction

`EmoteAction` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public void EmoteAction(string action) => Invoke(() => GameActions.EmoteAction(action ?? string.Empty));
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `EmoteAction`.

외부 명령의 결과: Unit - 반환 값이 없습니다.


## 예제

### 활

```vb
# 활
#
# 캐릭터의 액션/애니메이션의 문자열 이름을 GameActions.EmoteAction로 보냅니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # 작업 이름 bow가 전달됩니다.

    # 작업 이름 bow가 전달됩니다.
    UO.EmoteAction('bow')
END SUB
```

**매개변수 및 실행 설명:**

- 작업 이름 bow가 전달됩니다.

### 인사말

```vb
# 인사말
#
# 캐릭터의 액션/애니메이션의 문자열 이름을 GameActions.EmoteAction로 보냅니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # 작업 이름 salute가 전달됩니다.

    # 작업 이름 salute가 전달됩니다.
    UO.EmoteAction('salute')
END SUB
```

**매개변수 및 실행 설명:**

- 작업 이름 salute가 전달됩니다.

### 변수의 이름

```vb
# 변수의 이름
#
# 캐릭터의 액션/애니메이션의 문자열 이름을 GameActions.EmoteAction로 보냅니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # action 문자열은 개체 대상을 할당하지 않고 전달됩니다.

    # action 문자열은 개체 대상을 할당하지 않고 전달됩니다.
    VAR action = 'bow'
    UO.EmoteAction(action)
END SUB
```

**매개변수 및 실행 설명:**

- action 문자열은 개체 대상을 할당하지 않고 전달됩니다.

---

[ru](API-UO-EmoteAction) · [en](API-UO-EmoteAction-en) · [uk](API-UO-EmoteAction-uk) · [de](API-UO-EmoteAction-de) · [fr](API-UO-EmoteAction-fr) · [it](API-UO-EmoteAction-it) · [es](API-UO-EmoteAction-es) · [zh-tw](API-UO-EmoteAction-zh-tw) · [ja](API-UO-EmoteAction-ja) · [ko](API-UO-EmoteAction-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
