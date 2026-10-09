# RGB

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

세 가지 색상 구성 요소를 호환 가능한 전체 TColor에 패키지합니다.

## 정확한 구문

```text
RGB(red:Integer, green:Integer, blue:Integer) -> Integer
```

## 매개변수

- `red` — 빨간색 구성 요소 0..255; 범위 밖으로 나가는 것은 제한됩니다.
- `green` — 녹색 부품 0..255; 범위 밖으로 나가는 것은 제한됩니다.
- `blue` — 파란색 구성요소 0..255; 범위 밖으로 나가는 것은 제한됩니다.

## 반환값

Integer — red | green<<8 | blue<<16, 즉 0x00BBGGRR입니다. 이것은 팔레트 인덱스 UO hue가 아닙니다. 팔레트를 기다리는 명령에 hue 대신 전달하지 마십시오.

## 동작

- 로컬로 실행되며 게임 서버에 액세스하지 않습니다. 원래 문자열은 변경되지 않습니다. 결과를 저장하거나 전달해야 합니다.
- 라인 위치와 길이는 UTF-16 단위로 계산됩니다. emoji와 같이 BMP 외부의 기호는 두 단위를 차지합니다. 이는 UTF-8 바이트 수가 아닙니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. BasicRgb

세 가지 색상 구성 요소를 호환 가능한 전체 TColor에 패키지합니다. 로컬로 실행되며 게임 서버에 액세스하지 않습니다. 원래 문자열은 변경되지 않습니다. 결과를 저장하거나 전달해야 합니다. 라인 위치와 길이는 UTF-16 단위로 계산됩니다. emoji와 같이 BMP 외부의 기호는 두 단위를 차지합니다. 이는 UTF-8 바이트 수가 아닙니다.

```csharp
private static int BasicRgb(int red, int green, int blue)
            => Math.Max(0, Math.Min(255, red))
                | (Math.Max(0, Math.Min(255, green)) << 8)
                | (Math.Max(0, Math.Min(255, blue)) << 16);
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 기능 `BasicRgb`.

외부 명령의 결과: Integer - red | green<<8 | blue<<16, 즉 0x00BBGGRR입니다. 이것은 팔레트 인덱스 UO hue가 아닙니다. 팔레트를 기다리는 명령에 hue 대신 전달하지 마십시오.


## 예제

### 레드카드 피규어

```vb
# 레드카드 피규어
#
# 세 가지 색상 구성 요소를 호환 가능한 전체 TColor에 패키지합니다.
#
# Integer — red | green<<8 | blue<<16, 즉 0x00BBGGRR입니다. 이것은 팔레트 인덱스 UO hue가 아닙니다. 팔레트를 기다리는 명령에
# hue 대신 전달하지 마십시오.

SUB Main()
    # red=255, green=0, blue=0. 빨간색은 하위 바이트에 저장됩니다.
    # 예상 결과: 255. result는 표현식의 결과를 저장합니다. Print만 보여줍니다.

    # red=255, green=0, blue=0. 빨간색은 하위 바이트에 저장됩니다.
    VAR result = RGB(255,0,0)
    UO.Print(CStr(result))
END SUB
```

**매개변수 및 실행 설명:**

- red=255, green=0, blue=0. 빨간색은 하위 바이트에 저장됩니다.
- 예상 결과: 255. result는 표현식의 결과를 저장합니다. Print만 보여줍니다.

### hex의 파란색

```vb
# hex의 파란색
#
# 세 가지 색상 구성 요소를 호환 가능한 전체 TColor에 패키지합니다.
#
# Integer — red | green<<8 | blue<<16, 즉 0x00BBGGRR입니다. 이것은 팔레트 인덱스 UO hue가 아닙니다. 팔레트를 기다리는 명령에
# hue 대신 전달하지 마십시오.

SUB Main()
    # 파란색은 세 가지 색상 바이트 중 가장 높은 색상입니다.
    # 예상 결과: 문자열 FF0000. result는 표현식의 결과를 저장합니다. Print만 보여줍니다.

    # 파란색은 세 가지 색상 바이트 중 가장 높은 색상입니다.
    VAR result = Hex(RGB(0,0,255))
    UO.Print(CStr(result))
END SUB
```

**매개변수 및 실행 설명:**

- 파란색은 세 가지 색상 바이트 중 가장 높은 색상입니다.
- 예상 결과: 문자열 FF0000. result는 표현식의 결과를 저장합니다. Print만 보여줍니다.

### 유효하지 않은 구성요소 제한

```vb
# 유효하지 않은 구성요소 제한
#
# 세 가지 색상 구성 요소를 호환 가능한 전체 TColor에 패키지합니다.
#
# Integer — red | green<<8 | blue<<16, 즉 0x00BBGGRR입니다. 이것은 팔레트 인덱스 UO hue가 아닙니다. 팔레트를 기다리는 명령에
# hue 대신 전달하지 마십시오.

SUB Main()
    # 빨간색은 255로 제한되고, 녹색은 0로, 파란색은 0로 유지됩니다.
    # 예상 결과: 255. result는 표현식의 결과를 저장합니다. Print만 보여줍니다.

    # 빨간색은 255로 제한되고, 녹색은 0로, 파란색은 0로 유지됩니다.
    VAR result = RGB(300,-10,0)
    UO.Print(CStr(result))
END SUB
```

**매개변수 및 실행 설명:**

- 빨간색은 255로 제한되고, 녹색은 0로, 파란색은 0로 유지됩니다.
- 예상 결과: 255. result는 표현식의 결과를 저장합니다. Print만 보여줍니다.

---

[ru](API-RGB) · [en](API-RGB-en) · [uk](API-RGB-uk) · [de](API-RGB-de) · [fr](API-RGB-fr) · [it](API-RGB-it) · [es](API-RGB-es) · [zh-tw](API-RGB-zh-tw) · [ja](API-RGB-ja) · [ko](API-RGB-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
