[Українська](UO-Topic-diagnostics-introspection) · [Русский](RU-UO-Topic-diagnostics-introspection) · [English](EN-UO-Topic-diagnostics-introspection) · [Deutsch](DE-UO-Topic-diagnostics-introspection) · [Français](FR-UO-Topic-diagnostics-introspection) · [Italiano](IT-UO-Topic-diagnostics-introspection) · [Español](ES-UO-Topic-diagnostics-introspection) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection) · [日本語](JA-UO-Topic-diagnostics-introspection) · [한국어](KO-UO-Topic-diagnostics-introspection)

# 진단 및 성찰

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

물체, 타일 및 검프 검사, 이름, 매개변수 및 서명 확인 API. 서명이 있다고 해서 현재 상태에서 게임 작업의 가능성이 확인되는 것은 아닙니다.

## 섹션

| 주제 | 명령 및 설명 |
| --- | --- |
| Help | [UO.Help](KO-API-UO-Help) |
| Dump | [UO.Dump](KO-API-UO-Dump) |
| Info | [UO.Info](KO-API-UO-Info) |
| InfoTile | [UO.InfoTile](KO-API-UO-InfoTile) |
| InfoGump | [UO.InfoGump](KO-API-UO-InfoGump) |
| API Name Exists | [UO.ApiNameExists](KO-API-UO-ApiNameExists) |
| API Signature Exists | [UO.ApiSignatureExists](KO-API-UO-ApiSignatureExists) |
| API Parameter Exists | [UO.ApiParameterExists](KO-API-UO-ApiParameterExists) |
| Version | [UO.Version](KO-API-UO-Version) |

<a id="все-команды-темы"></a>
## 모든 테마 명령

### 점검

[UO.Help](KO-API-UO-Help) · [UO.Dump](KO-API-UO-Dump) · [UO.Info](KO-API-UO-Info) · [UO.InfoColor](KO-API-UO-InfoColor) · [UO.GetInfo](KO-API-UO-GetInfo) · [UO.ExtendedInfo](KO-API-UO-ExtendedInfo) · [UO.InfoTile](KO-API-UO-InfoTile) · [UO.InfoGump](KO-API-UO-InfoGump) · [UO.InfoGumps](KO-API-UO-InfoGumps) · [UO.ApiNameExists](KO-API-UO-ApiNameExists) · [UO.ApiParameterExists](KO-API-UO-ApiParameterExists) · [UO.ApiSignatureExists](KO-API-UO-ApiSignatureExists) · [UO.Version](KO-API-UO-Version) · [UO.ClientInfo](KO-API-UO-ClientInfo)

## 주제에 대한 예

각 명령 카드에는 직접 코드, 함수 및 클래스 등 여러 가지 독립적인 시나리오가 있습니다. 다음은 선택된 짧은 시나리오입니다. 제한사항과 전체 분석이 카드에 포함되어 있습니다.

### UO.InfoGump

[매개변수, 결과 및 모든 시나리오](KO-API-UO-InfoGump)

```csharp
UO.InfoGump();
```

### UO.ApiNameExists

[매개변수, 결과 및 모든 시나리오](KO-API-UO-ApiNameExists)

```csharp
return UO.ApiNameExists("UO.GetType");
```
