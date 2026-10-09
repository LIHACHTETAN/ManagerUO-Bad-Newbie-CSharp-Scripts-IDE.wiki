# Rnd

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

시퀀스 제어를 사용하여 의사 난수 분수를 반환합니다.

## 정확한 구문

```text
Rnd() -> Decimal
Rnd(seedMode:Any) -> Decimal
```

## 매개변수

- `seedMode` — 선택적 번호. >0 또는 부재 - 다음 숫자; 0 - 마지막 항목을 반복합니다(처음 호출할 때 생성). <0 - 이 값을 사용하여 시퀀스를 다시 초기화하고 첫 번째 숫자를 반환합니다.

## 반환값

절반 간격의 Decimal [0,1): 0는 허용되며 1는 반환되지 않습니다. 이것은 임의의 전체가 아닙니다. 시퀀스는 현재 runtime에 속하며 암호화용이 아닙니다.

## 동작

- 음수 값은 매번 생성기를 재설정합니다. Rnd(-123) 이후에 계속하려면 Rnd(-123)를 다시 호출하는 대신 Rnd() 또는 Rnd(1)를 호출하세요.
- 포함 범위의 정수에는 Random(min,max)를 사용합니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. BasicRnd

시퀀스 제어를 사용하여 의사 난수 분수를 반환합니다. 음수 값은 매번 생성기를 재설정합니다. Rnd(-123) 이후에 계속하려면 Rnd(-123)를 다시 호출하는 대신 Rnd() 또는 Rnd(1)를 호출하세요. 포함 범위의 정수에는 Random(min,max)를 사용합니다.

```csharp
private double BasicRnd() => BasicRnd(1d);
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 기능 `BasicRnd`.

#### 2. BasicRnd

`BasicRnd` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
private double BasicRnd(double seedMode)
        {
            lock (RandomLock)
            {
                if (seedMode < 0d)
                {
                    long bits = BitConverter.DoubleToInt64Bits(seedMode);
                    BasicRandom = new Random(unchecked((int)(bits ^ (bits >> 32))));
                }
                if (seedMode != 0d || !hasRandom)
                {
                    lastRandom = BasicRandom.NextDouble();
                    hasRandom = true;
                }
                return lastRandom;
            }
        }
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 기능 `BasicRnd`.

#### 3. Register

`Register` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
                    "RESULT -> natural logarithm as Decimal" }, InjectionValueKind.Decimal));
            metadata.Add(new NativeSubrutineDefinition("Rnd", (Func<double>)BasicRnd));
            metadata.Add(new NativeSubrutineDefinition("Rnd", 1,
                values => new InjectionValue(BasicRnd(BasicDouble(values[0]))), new[] { "seedMode" },
                new[] { "CALCULATION -> positive: next value; zero: repeat last value; negative: restart a deterministic runtime-local sequence",
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 기능 `Register`.

#### 4. Register

`Register` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
            metadata.Add(new NativeSubrutineDefinition("Rnd", (Func<double>)BasicRnd));
            metadata.Add(new NativeSubrutineDefinition("Rnd", 1,
                values => new InjectionValue(BasicRnd(BasicDouble(values[0]))), new[] { "seedMode" },
                new[] { "CALCULATION -> positive: next value; zero: repeat last value; negative: restart a deterministic runtime-local sequence",
                    "ARGUMENT -> position 1 seedMode: BASIC-compatible seed/repetition selector",
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 기능 `Register`.

외부 명령의 결과: 절반 간격 [0,1)의 Decimal: 0는 허용되며 1는 반환되지 않습니다. 이것은 임의의 전체가 아닙니다. 시퀀스는 현재 runtime에 속하며 암호화용이 아닙니다.


## 예제

### 새로운 무작위 분수

```vb
# 새로운 무작위 분수
#
# 시퀀스 제어를 사용하여 의사 난수 분수를 반환합니다.
#
# 절반 간격의 Decimal [0,1): 0는 허용되며 1는 반환되지 않습니다. 이것은 임의의 전체가 아닙니다. 시퀀스는 현재 runtime에 속하며 암호화용이 아닙니다.

SUB Main()
    # 인수가 없습니다. 시퀀스의 다음 요소가 사용됩니다.
    # 결과는 0 이상이며 1보다 엄격하게 작습니다.

    # 인수가 없습니다. 시퀀스의 다음 요소가 사용됩니다.
    VAR value = Rnd()
    UO.Print(CStr(value))
END SUB
```

**매개변수 및 실행 설명:**

- 인수가 없습니다. 시퀀스의 다음 요소가 사용됩니다.
- 결과는 0 이상이며 1보다 엄격하게 작습니다.

### 마지막 결과 반복

```vb
# 마지막 결과 반복
#
# 시퀀스 제어를 사용하여 의사 난수 분수를 반환합니다.
#
# 절반 간격의 Decimal [0,1): 0는 허용되며 1는 반환되지 않습니다. 이것은 임의의 전체가 아닙니다. 시퀀스는 현재 runtime에 속하며 암호화용이 아닙니다.

SUB Main()
    # seedMode=0는 이미 생성된 결과를 반복합니다.
    # 이 줄 사이에 동일한 runtime에서 Rnd에 대한 다른 호출이 없는 경우 비교 결과 1가 생성됩니다.

    # seedMode=0는 이미 생성된 결과를 반복합니다.
    VAR first = Rnd()
    VAR same = Rnd(0)
    UO.Print(STR(first = same))
END SUB
```

**매개변수 및 실행 설명:**

- seedMode=0는 이미 생성된 결과를 반복합니다.
- 이 줄 사이에 동일한 runtime에서 Rnd에 대한 다른 호출이 없는 경우 비교 결과 1가 생성됩니다.

### 재생 가능한 시퀀스

```vb
# 재생 가능한 시퀀스
#
# 시퀀스 제어를 사용하여 의사 난수 분수를 반환합니다.
#
# 절반 간격의 Decimal [0,1): 0는 허용되며 1는 반환되지 않습니다. 이것은 임의의 전체가 아닙니다. 시퀀스는 현재 runtime에 속하며 암호화용이 아닙니다.

SUB Main()
    # -123는 시퀀스를 재설정합니다. 인수 없이 호출하면 계속됩니다.
    # 첫 번째와 repeated가 일치합니다. 재설정을 반복해도 second가 생성되지 않습니다.

    # -123는 시퀀스를 재설정합니다. 인수 없이 호출하면 계속됩니다.
    VAR first = Rnd(-123)
    VAR second = Rnd()
    VAR repeated = Rnd(-123)
    UO.Print(STR(first = repeated))
END SUB
```

**매개변수 및 실행 설명:**

- -123는 시퀀스를 재설정합니다. 인수 없이 호출하면 계속됩니다.
- 첫 번째와 repeated가 일치합니다. 재설정을 반복해도 second가 생성되지 않습니다.

---

[ru](API-Rnd) · [en](API-Rnd-en) · [uk](API-Rnd-uk) · [de](API-Rnd-de) · [fr](API-Rnd-fr) · [it](API-Rnd-it) · [es](API-Rnd-es) · [zh-tw](API-Rnd-zh-tw) · [ja](API-Rnd-ja) · [ko](API-Rnd-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
