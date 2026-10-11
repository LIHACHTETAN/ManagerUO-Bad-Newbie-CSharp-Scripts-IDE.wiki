[Українська](Runtime-API-07-Identification) · [Русский](RU-Runtime-API-07-Identification) · [English](EN-Runtime-API-07-Identification) · [Deutsch](DE-Runtime-API-07-Identification) · [Français](FR-Runtime-API-07-Identification) · [Italiano](IT-Runtime-API-07-Identification) · [Español](ES-Runtime-API-07-Identification) · [繁體中文](ZH-TW-Runtime-API-07-Identification) · [日本語](JA-Runtime-API-07-Identification) · [한국어](KO-Runtime-API-07-Identification)

# 런타임 API — 식별

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

각 팀은 C# 서명, 매개변수 및 몇 가지 독립적인 예시가 포함된 카드를 엽니다.

<a id="api-uo-charactertitle"></a>
### [UO.CharacterTitle](KO-UO-Topic-character#uo-charactertitle)

[캐릭터](KO-UO-Topic-character)

현재 캐릭터/클라이언트 상태 또는 런타임의 등록된 값을 읽습니다. 유형은 서명에 지정됩니다. 쓰려면 등록된 경우 적절한 Set 메서드를 사용하세요.

<a id="api-uo-charname"></a>
### [UO.CharName](KO-UO-Topic-character#uo-charname)

[캐릭터](KO-UO-Topic-character)

현재 캐릭터의 이름을 반환합니다.

<a id="api-uo-chartitle"></a>
### [UO.CharTitle](KO-UO-Topic-character#uo-chartitle)

[캐릭터](KO-UO-Topic-character)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-getrace"></a>
### [UO.GetRace](KO-UO-Topic-character-Part-2#uo-getrace)

[캐릭터](KO-UO-Topic-character)

현재 캐릭터/클라이언트 상태 또는 런타임의 등록된 값을 읽습니다. 유형은 서명에 지정됩니다. 쓰려면 등록된 경우 적절한 Set 메서드를 사용하세요.

<a id="api-uo-getsex"></a>
### [UO.GetSex](KO-UO-Topic-character-Part-2#uo-getsex)

[캐릭터](KO-UO-Topic-character)

현재 캐릭터/클라이언트 상태 또는 런타임의 등록된 값을 읽습니다. 유형은 서명에 지정됩니다. 쓰려면 등록된 경우 적절한 Set 메서드를 사용하세요.

<a id="api-uo-info"></a>
### [UO.Info](KO-UO-Topic-diagnostics-introspection#uo-info)

[진단 및 성찰](KO-UO-Topic-diagnostics-introspection)

인수 없이 로컬 타겟팅을 활성화하여 로드된 항목이나 캐릭터를 선택할 수 있습니다. 선택하면 C# 개체 정보 창이 열리고 해당 정보가 로그에 표시됩니다. Info(serial) 양식은 로그의 지정된 개체에 대한 텍스트를 즉시 표시하고 검사기를 열지 않습니다. 대화형 선택을 사용할 수 없는 경우 인수가 없는 양식에서는 lasttarget를 사용합니다. 토지 및 정적 타일의 경우 InfoTile를 사용하세요.

<a id="api-uo-infocolor"></a>
### [UO.InfoColor](KO-UO-Topic-diagnostics-introspection#uo-infocolor)

[진단 및 성찰](KO-UO-Topic-diagnostics-introspection)

개체의 색상을 16진수 0xHHHH로 기록합니다. 인수가 없으면 lasttarget가 사용됩니다. 반환 값이 없습니다.

<a id="api-uo-race"></a>
### [UO.Race](KO-UO-Topic-character-Part-3#uo-race)

[캐릭터](KO-UO-Topic-character)

캐릭터의 종족을 숫자 값으로 반환합니다(확장 상태 정보에서).

<a id="api-uo-sex"></a>
### [UO.Sex](KO-UO-Topic-character-Part-4#uo-sex)

[캐릭터](KO-UO-Topic-character)

현재 캐릭터의 성별을 반환합니다.
