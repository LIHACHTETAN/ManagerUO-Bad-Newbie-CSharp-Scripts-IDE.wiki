[Українська](UO-Topic-conversion-compatibility) · [Русский](RU-UO-Topic-conversion-compatibility) · [English](EN-UO-Topic-conversion-compatibility) · [Deutsch](DE-UO-Topic-conversion-compatibility) · [Français](FR-UO-Topic-conversion-compatibility) · [Italiano](IT-UO-Topic-conversion-compatibility) · [Español](ES-UO-Topic-conversion-compatibility) · [繁體中文](ZH-TW-UO-Topic-conversion-compatibility) · [日本語](JA-UO-Topic-conversion-compatibility) · [한국어](KO-UO-Topic-conversion-compatibility)

# 변환 및 호환성

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

숫자, serial 및 레거시 스크립트 형식을 변환합니다. 호환 가능한 이름에는 제한 사항이 있거나 명시적으로 금지된 작업이 있을 수 있습니다. 이는 카드에 표시되어 있습니다.

## 섹션

| 주제 | 명령 및 설명 |
| --- | --- |
| Hex / int | [UO.Hex2Int](KO-API-UO-Hex2Int) · [UO.Int2Hex](KO-API-UO-Int2Hex) |
| EUO ↔ Injection | [UO.EUO2ID](KO-API-UO-EUO2ID) · [UO.EUO2Type](KO-API-UO-EUO2Type) · [UO.EUO2Inj](KO-API-UO-EUO2Inj) · [UO.Inj2EUO](KO-API-UO-Inj2EUO) |
| EasyUO | [UO.GetEasyUO](KO-API-UO-GetEasyUO) · [UO.SetEasyUO](KO-API-UO-SetEasyUO) |
| 유형 변환 | [C# 및 표준 라이브러리](KO-CSharp-Language-Manual) [C# 및 표준 라이브러리](KO-CSharp-Language-Manual) [C# 및 표준 라이브러리](KO-CSharp-Language-Manual) [C# 및 표준 라이브러리](KO-CSharp-Language-Manual) [C# 및 표준 라이브러리](KO-CSharp-Language-Manual) · [C# 및 표준 라이브러리](KO-CSharp-Language-Manual) |

<a id="все-команды-темы"></a>
## 모든 테마 명령

### 변환

[UO.Hex2Int](KO-API-UO-Hex2Int) · [UO.Int2Hex](KO-API-UO-Int2Hex) · [UO.ScanInt](KO-API-UO-ScanInt) · [UO.EUO2ID](KO-API-UO-EUO2ID) · [UO.EUO2Inj](KO-API-UO-EUO2Inj) · [UO.EUO2Type](KO-API-UO-EUO2Type) · [UO.Inj2EUO](KO-API-UO-Inj2EUO)

### 호환성 제한

[UO.BoxHack](KO-API-UO-BoxHack) · [UO.ShutdownWindows](KO-API-UO-ShutdownWindows)

## 주제에 대한 예

각 명령 카드에는 직접 코드, 함수 및 클래스 등 여러 가지 독립적인 시나리오가 있습니다. 다음은 선택된 짧은 시나리오입니다. 제한사항과 전체 분석이 카드에 포함되어 있습니다.

### UO.Int2Hex

[매개변수, 결과 및 모든 시나리오](KO-API-UO-Int2Hex)

```csharp
UO.Print(UO.Int2Hex(1073746484));
```

### UO.EUO2ID

[매개변수, 결과 및 모든 시나리오](KO-API-UO-EUO2ID)

```csharp
var value = UO.EUO2ID("B");
UO.Print(Convert.ToString(value));
```
