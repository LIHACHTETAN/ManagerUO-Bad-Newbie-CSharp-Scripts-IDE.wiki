# UO.Random

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

의사 난수 정수 하나를 선택합니다. Random(min,max)는 양쪽 경계를 포함하고, 기존 Random(max)는 상한을 포함하지 않습니다.

## 정확한 구문

```text
UO.Random(max:Integer) -> Integer
UO.Random(min:Integer, max:Integer) -> Integer
```

## 매개변수

- `min` — 하한이며 인수가 두 개일 때만 사용합니다. -2147483648부터 2147483647까지의 부호 있는 32비트 정수로, max 이하여야 합니다.
- `max` — 인수가 두 개: 포함되는 상한이며 모든 Integer 값이 가능합니다. 인수가 하나: 제외되는 상한이며 0..2147483647입니다. Random(0)은 0을 반환합니다.

## 반환값

Integer — 선택한 숫자 하나입니다. 논리값이나 serial이 아닙니다. 두 인수: min <= 결과 <= max. 양수 인수 하나: 0 <= 결과 < max. 같은 값이 반복될 수 있습니다.

## 동작

- 인수가 없는 형식은 없습니다. 경계가 같으면 그 값을 반환합니다. 경계를 거꾸로 지정하거나 단일 인수를 음수로 지정하면 스크립트 오류가 발생하며, 경계를 자동으로 바꾸지 않습니다.
- max+1 오버플로 없이 부호 있는 32비트 전체 범위를 지원합니다. 일정 간격의 소수가 필요하면 정수를 선택한 뒤 나눕니다. 예: Random(0,100)/100.0.
- 생성기는 스크립트 runtime에 속하고 동시 호출은 동기화됩니다. seed 매개변수는 없으며 BASIC Rnd와 다른 함수입니다. 같은 결과를 다시 쓰려면 변수에 저장합니다.
- 로컬 계산만 하며 대기, 이동, 패킷 전송을 하지 않습니다. 무작위 좌표는 지도와 경로를 따로 확인해야 합니다. Random(0)=0이어도 빈 배열에는 유효한 인덱스가 없습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. Random

임의의 정수를 반환합니다. 새로운 형식 UO.Random(min, max)는 FROM min부터 max까지의 숫자를 선택합니다. 이전 형식 UO.Random(max)가 유지됩니다. 즉, 0에서 max−1까지 선택됩니다. 결과는 변수에 저장되어 지연, 좌표, 인덱스 또는 조건으로 사용될 수 있습니다.

등록된 양식:
```text
UO.Random(max:Integer) -> Integer
UO.Random(min:Integer, max:Integer) -> Integer
```

정확히 두 가지 형식이 지원됩니다: UO.Random(max) 및 UO.Random(min, max). 인수가 없는 호출은 등록되지 않습니다. "시작 및 끝" 범위의 경우 두 개의 인수를 사용합니다.

테스트된 조각 C#:
```csharp
public int Random(int max)
        {
            lock (randomSync) return random.Next(max);
        }
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `Random`.

#### 2. Random

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

Random(5, 5)는 항상 5를 반환합니다. Random(10, 1)는 범위 오류를 보고합니다. 경계는 자동으로 교환되지 않습니다. Random(-10, -1)는 −10가 −1보다 작기 때문에 정확합니다.

테스트된 조각 C#:
```csharp
public int Random(int min, int max)
        {
            if (min > max)
                throw new NativeSubrutineException("UO.Random(min, max): min must not exceed max.");
            if (min == max) return min;
            long count = (long)max - min + 1;
            lock (randomSync)
            {
                if (count <= int.MaxValue)
                    return (int)(min + (long)random.Next((int)count));

                // Inclusive Int32.MaxValue and the full signed range must not
                // overflow. Rejection avoids modulo bias; reuse the four bytes.
                const ulong domain = 1UL << 32;
                ulong limit = domain - domain % (ulong)count;
                uint sample;
                do
                {
                    random.NextBytes(randomRangeBytes);
                    sample = BitConverter.ToUInt32(randomRangeBytes, 0);
                } while (sample >= limit);
                return (int)(min + (long)(sample % (ulong)count));
            }
        }
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `Random`.

Integer는 하나의 의사 난수 정수입니다. 두 개의 인수 min ≤ 결과 ≤ max; 두 테두리가 모두 빠질 수 있습니다. 하나의 양수 인수를 사용하면 0 ≤ 결과 < max입니다. 이전에 추첨된 숫자를 반복하는 것은 허용됩니다. 팀은 반복 없이 숫자를 선택하지 않습니다.


## 예제

### 주사위 굴리기

```vb
# 주사위 굴리기
#
# 의사 난수 정수 하나를 선택합니다. Random(min,max)는 양쪽 경계를 포함하고, 기존 Random(max)는 상한을 포함하지 않습니다.
#
# Integer — 선택한 숫자 하나입니다. 논리값이나 serial이 아닙니다. 두 인수: min <= 결과 <= max. 양수 인수 하나: 0 <= 결과 < max.
# 같은 값이 반복될 수 있습니다.

SUB Main()
    # min=1, max=6은 여섯 값을 모두 포함합니다. roll에 한 번의 결과를 저장하고 STR로 문자열로 바꿉니다. 다음 호출에서 같은 값이 나올 수도 있습니다.

    VAR roll = UO.Random(1, 6)
    UO.Print(STR(roll))
END SUB
```

**매개변수 및 실행 설명:**

- min=1, max=6은 여섯 값을 모두 포함합니다. roll에 한 번의 결과를 저장하고 STR로 문자열로 바꿉니다. 다음 호출에서 같은 값이 나올 수도 있습니다.

### 무작위 시간 동안 대기

```vb
# 무작위 시간 동안 대기
#
# 의사 난수 정수 하나를 선택합니다. Random(min,max)는 양쪽 경계를 포함하고, 기존 Random(max)는 상한을 포함하지 않습니다.
#
# Integer — 선택한 숫자 하나입니다. 논리값이나 serial이 아닙니다. 두 인수: min <= 결과 <= max. 양수 인수 하나: 0 <= 결과 < max.
# 같은 값이 반복될 수 있습니다.

SUB Main()
    # min=350, max=700은 경계를 포함한 밀리초 범위입니다. Random은 delay를 계산하고 UO.Wait(delay)가 실제로 기다립니다. 서버에 필요한 최소
    # 지연을 유지하세요.

    VAR delay = UO.Random(350, 700)
    UO.Print(STR(delay))
    UO.Wait(delay)
END SUB
```

**매개변수 및 실행 설명:**

- min=350, max=700은 경계를 포함한 밀리초 범위입니다. Random은 delay를 계산하고 UO.Wait(delay)가 실제로 기다립니다. 서버에 필요한 최소 지연을 유지하세요.

### 기존 인덱스 형식과 같은 경계

```vb
# 기존 인덱스 형식과 같은 경계
#
# 의사 난수 정수 하나를 선택합니다. Random(min,max)는 양쪽 경계를 포함하고, 기존 Random(max)는 상한을 포함하지 않습니다.
#
# Integer — 선택한 숫자 하나입니다. 논리값이나 serial이 아닙니다. 두 인수: min <= 결과 <= max. 양수 인수 하나: 0 <= 결과 < max.
# 같은 값이 반복될 수 있습니다.

SUB Main()
    # Random(10)은 0..9이며 10은 나오지 않습니다. Random(7,7)은 항상 7입니다. Random(-2,2)는 -2,-1,0,1,2 중 하나입니다. 각 식은
    # 별도로 값을 선택합니다.

    VAR index = UO.Random(10)
    VAR fixedValue = UO.Random(7, 7)
    VAR offset = UO.Random(-2, 2)
    UO.Print(STR(index) + ', ' + STR(fixedValue) + ', ' + STR(offset))
END SUB
```

**매개변수 및 실행 설명:**

- Random(10)은 0..9이며 10은 나오지 않습니다. Random(7,7)은 항상 7입니다. Random(-2,2)는 -2,-1,0,1,2 중 하나입니다. 각 식은 별도로 값을 선택합니다.

---

[ru](API-UO-Random) · [en](API-UO-Random-en) · [uk](API-UO-Random-uk) · [de](API-UO-Random-de) · [fr](API-UO-Random-fr) · [it](API-UO-Random-it) · [es](API-UO-Random-es) · [zh-tw](API-UO-Random-zh-tw) · [ja](API-UO-Random-ja) · [ko](API-UO-Random-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
