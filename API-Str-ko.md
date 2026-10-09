# str

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

Str(value)는 Basic 스칼라 값을 문자열로 만듭니다.

## 정확한 구문

```text
str(value:Decimal) -> String
str(value:Integer) -> String
str(value:String) -> String
```

## 매개변수

- `value` — Integer, Decimal 또는 String 하나가 필수입니다. 실제 종류에 따라 오버로드를 고릅니다. Array, Object, Unit에 맞는 Str 오버로드는 없습니다.

## 반환값

String: 언어에 독립적인 숫자 텍스트 또는 바뀌지 않은 원래 String입니다. 양수 앞에 공백을 붙이지 않습니다. 자릿수 매개변수는 없습니다.

## 동작

- 둘 다 게임 조회 없이 로컬에서 계산합니다. 인수를 생략하면 오류입니다. 능력치는 Int()/Str()가 아닌 UO.Int()/UO.Str()로 읽습니다. Int는 BasicDouble과 Math.Floor를 사용하고 Str는 종류에 맞는 InternalSubrutines.Str와 고정 문화권 형식을 사용합니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. Str

Str(value)는 스칼라 값 Basic를 텍스트로 변환합니다. 두 기능 모두 게임을 참조하지 않고 로컬로 평가됩니다. 인수가 없으면 오류입니다. Int() 및 Str()는 특성을 읽지 않습니다. 이를 위해 UO.Int() 및 UO.Str()가 사용됩니다. Int는 ​​BasicDouble 및 Math.Floor를 통과합니다. Str는 언어 독립적 형식을 사용하여 해당 InternalSubrutines.Str를 선택합니다.

```csharp
public int Str() => bridge.Strength;
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `Str`.

외부 명령의 결과: String: 언어 독립적 형식의 숫자 텍스트 또는 변경 사항이 없는 원본 String. 양수 앞에 공백이 추가되지 않습니다. 문자 수에 대한 매개변수가 없습니다.


## 예제

### Str — 1

```vb
# Str — 1
#
# Str(value)는 Basic 스칼라 값을 문자열로 만듭니다.
#
# String: 언어에 독립적인 숫자 텍스트 또는 바뀌지 않은 원래 String입니다. 양수 앞에 공백을 붙이지 않습니다. 자릿수 매개변수는 없습니다.

SUB Main()
    # value=42는 Integer입니다. Str는 앞 공백 없는 "42"를 만들며 Main이 그 String을 반환합니다.

    RETURN Str(42)
END SUB
```

**매개변수 및 실행 설명:**

- value=42는 Integer입니다. Str는 앞 공백 없는 "42"를 만들며 Main이 그 String을 반환합니다.

### Str — 2

```vb
# Str — 2
#
# Str(value)는 Basic 스칼라 값을 문자열로 만듭니다.
#
# String: 언어에 독립적인 숫자 텍스트 또는 바뀌지 않은 원래 String입니다. 양수 앞에 공백을 붙이지 않습니다. 자릿수 매개변수는 없습니다.

SUB Main()
    # amount=-12.5는 Decimal입니다. Str는 표시 언어와 관계없이 점을 포함한 "-12.5"를 text에 저장합니다. Main은 text를 반환하고
    # amount는 숫자로 남습니다.

    VAR amount = -12.5
    VAR text = Str(amount)
    RETURN text
END SUB
```

**매개변수 및 실행 설명:**

- amount=-12.5는 Decimal입니다. Str는 표시 언어와 관계없이 점을 포함한 "-12.5"를 text에 저장합니다. Main은 text를 반환하고 amount는 숫자로 남습니다.

### Str — 3

```vb
# Str — 3
#
# Str(value)는 Basic 스칼라 값을 문자열로 만듭니다.
#
# String: 언어에 독립적인 숫자 텍스트 또는 바뀌지 않은 원래 String입니다. 양수 앞에 공백을 붙이지 않습니다. 자릿수 매개변수는 없습니다.

SUB Main()
    # ItemLabel은 name="ore", count=3을 받습니다. Str(name)은 이름을 유지하고 Str(count)는 "3"을 만듭니다. 함수가 " x"로
    # 연결하며 Main은 "ore x3"을 반환합니다.

    RETURN ItemLabel("ore",3)
END SUB

SUB ItemLabel(name,count)
    RETURN Str(name) + " x" + Str(count)
END SUB
```

**매개변수 및 실행 설명:**

- ItemLabel은 name="ore", count=3을 받습니다. Str(name)은 이름을 유지하고 Str(count)는 "3"을 만듭니다. 함수가 " x"로 연결하며 Main은 "ore x3"을 반환합니다.

---

[ru](API-Str) · [en](API-Str-en) · [uk](API-Str-uk) · [de](API-Str-de) · [fr](API-Str-fr) · [it](API-Str-it) · [es](API-Str-es) · [zh-tw](API-Str-zh-tw) · [ja](API-Str-ja) · [ko](API-Str-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
