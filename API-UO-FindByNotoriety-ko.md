# UO.FindByNotoriety

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

지정된 상태 notoriety 중 하나를 갖는 가장 가까운 다른 문자/NPC를 찾습니다. 먼저 적, 아군 또는 관찰된 대상을 선택한 다음 공격할지 아니면 따라갈지 별도로 결정해야 할 때 유용합니다.

## 정확한 구문

```text
UO.FindByNotoriety(distance:Any, notoriety:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any, notoriety23:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any, notoriety23:Any, notoriety24:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any, notoriety23:Any, notoriety24:Any, notoriety25:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any, notoriety23:Any, notoriety24:Any, notoriety25:Any, notoriety26:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any, notoriety23:Any, notoriety24:Any, notoriety25:Any, notoriety26:Any, notoriety27:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any, notoriety23:Any, notoriety24:Any, notoriety25:Any, notoriety26:Any, notoriety27:Any, notoriety28:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any, notoriety23:Any, notoriety24:Any, notoriety25:Any, notoriety26:Any, notoriety27:Any, notoriety28:Any, notoriety29:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any, notoriety23:Any, notoriety24:Any, notoriety25:Any, notoriety26:Any, notoriety27:Any, notoriety28:Any, notoriety29:Any, notoriety30:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any, notoriety23:Any, notoriety24:Any, notoriety25:Any, notoriety26:Any, notoriety27:Any, notoriety28:Any, notoriety29:Any, notoriety30:Any, notoriety31:Any) -> Integer
```

## 매개변수

- `distance` — 포함된 셀의 수평 반경: 5는 거리 0..5를 허용합니다. 거리는 max(abs(dx),abs(dy))이므로 인접한 대각선도 1입니다. 기본적으로 또는 숫자가 음수인 경우 무제한 검색 대신 UO.FindDistance()가 사용됩니다. 0는 동일한 셀 X/Y를 떠납니다. 경로의 길이가 아닙니다. 장애물과 바닥은 이 매개변수로 확인되지 않습니다.
- `notoriety` — 서버로부터 받은 캐릭터 관계 상태 : 0 - 알 수 없음, 1 - Innocent, 2 - Ally, 3 - Gray, 4 - Criminal, 5 - Enemy, 6 - Murderer, 7 - Invulnerable. 숫자는 하나의 상태를 의미합니다. "5|6" 또는 숫자 배열 - 위 항목 중 하나입니다. 옷의 색깔이나 수업의 색깔이 아닙니다. 음수(일반적으로 -1), 0xFFFF, "any", 빈 문자열 또는 빈 배열은 이 필터를 별도로 비활성화합니다. 유효한 숫자가 없는 잘못된 문자열은 누구도 찾을 수 없습니다. 상태 순서에 따라 우선순위가 설정되지 않습니다. 5 필터는 Enemy를 선택하고 NPC/몬스터를 자동으로 선택하지 않습니다. 실제 값은 서버에 따라 다릅니다. 여러 값은 OR(숫자 5, 문자열 "5|6" 또는 숫자/숫자 문자열의 평면 배열)로 결합됩니다. 평면 배열과 개별 인수를 혼합할 수 있습니다. 값의 순서는 우선순위를 부여하지 않습니다. 숫자가 아닌 토큰은 제외됩니다. 완전히 잘못된 마스크는 아무것도 찾지 못합니다. 중첩 배열은 숫자가 아니며 잘못된 요소로 무시됩니다. 다차원 마스크는 지원되지 않습니다.
- `notoriety2` — 옵션 추가 마스크 notoriety; notoriety와 같은 모양. OR를 통해 이전 것들과 결합되며, 별도의 반경, hue, Z 또는 우선 순위를 설정하지 않습니다.
- `notoriety3` — 옵션 추가 마스크 notoriety; notoriety와 같은 모양. OR를 통해 이전 것들과 결합되며, 별도의 반경, hue, Z 또는 우선 순위를 설정하지 않습니다.
- `notoriety4` — 옵션 추가 마스크 notoriety; notoriety와 같은 모양. OR를 통해 이전 것들과 결합되며, 별도의 반경, hue, Z 또는 우선 순위를 설정하지 않습니다.
- `notoriety5` — 옵션 추가 마스크 notoriety; notoriety와 같은 모양. OR를 통해 이전 것들과 결합되며, 별도의 반경, hue, Z 또는 우선 순위를 설정하지 않습니다.
- `notoriety6` — 옵션 추가 마스크 notoriety; notoriety와 같은 모양. OR를 통해 이전 것들과 결합되며, 별도의 반경, hue, Z 또는 우선 순위를 설정하지 않습니다.
- `notoriety7` — 옵션 추가 마스크 notoriety; notoriety와 같은 모양. OR를 통해 이전 것들과 결합되며, 별도의 반경, hue, Z 또는 우선 순위를 설정하지 않습니다.
- `notoriety8` — 옵션 추가 마스크 notoriety; notoriety와 같은 모양. OR를 통해 이전 것들과 결합되며, 별도의 반경, hue, Z 또는 우선 순위를 설정하지 않습니다.
- `notoriety9` — 옵션 추가 마스크 notoriety; notoriety와 같은 모양. OR를 통해 이전 것들과 결합되며, 별도의 반경, hue, Z 또는 우선 순위를 설정하지 않습니다.
- `notoriety10` — 옵션 추가 마스크 notoriety; notoriety와 같은 모양. OR를 통해 이전 것들과 결합되며, 별도의 반경, hue, Z 또는 우선 순위를 설정하지 않습니다.
- `notoriety11` — 옵션 추가 마스크 notoriety; notoriety와 같은 모양. OR를 통해 이전 것들과 결합되며, 별도의 반경, hue, Z 또는 우선 순위를 설정하지 않습니다.
- `notoriety12` — 옵션 추가 마스크 notoriety; notoriety와 같은 모양. OR를 통해 이전 것들과 결합되며, 별도의 반경, hue, Z 또는 우선 순위를 설정하지 않습니다.
- `notoriety13` — 옵션 추가 마스크 notoriety; notoriety와 같은 모양. OR를 통해 이전 것들과 결합되며, 별도의 반경, hue, Z 또는 우선 순위를 설정하지 않습니다.
- `notoriety14` — 옵션 추가 마스크 notoriety; notoriety와 같은 모양. OR를 통해 이전 것들과 결합되며, 별도의 반경, hue, Z 또는 우선 순위를 설정하지 않습니다.
- `notoriety15` — 옵션 추가 마스크 notoriety; notoriety와 같은 모양. OR를 통해 이전 것들과 결합되며, 별도의 반경, hue, Z 또는 우선 순위를 설정하지 않습니다.
- `notoriety16` — 옵션 추가 마스크 notoriety; notoriety와 같은 모양. OR를 통해 이전 것들과 결합되며, 별도의 반경, hue, Z 또는 우선 순위를 설정하지 않습니다.
- `notoriety17` — 옵션 추가 마스크 notoriety; notoriety와 같은 모양. OR를 통해 이전 것들과 결합되며, 별도의 반경, hue, Z 또는 우선 순위를 설정하지 않습니다.
- `notoriety18` — 옵션 추가 마스크 notoriety; notoriety와 같은 모양. OR를 통해 이전 것들과 결합되며, 별도의 반경, hue, Z 또는 우선 순위를 설정하지 않습니다.
- `notoriety19` — 옵션 추가 마스크 notoriety; notoriety와 같은 모양. OR를 통해 이전 것들과 결합되며, 별도의 반경, hue, Z 또는 우선 순위를 설정하지 않습니다.
- `notoriety20` — 옵션 추가 마스크 notoriety; notoriety와 같은 모양. OR를 통해 이전 것들과 결합되며, 별도의 반경, hue, Z 또는 우선 순위를 설정하지 않습니다.
- `notoriety21` — 옵션 추가 마스크 notoriety; notoriety와 같은 모양. OR를 통해 이전 것들과 결합되며, 별도의 반경, hue, Z 또는 우선 순위를 설정하지 않습니다.
- `notoriety22` — 옵션 추가 마스크 notoriety; notoriety와 같은 모양. OR를 통해 이전 것들과 결합되며, 별도의 반경, hue, Z 또는 우선 순위를 설정하지 않습니다.
- `notoriety23` — 옵션 추가 마스크 notoriety; notoriety와 같은 모양. OR를 통해 이전 것들과 결합되며, 별도의 반경, hue, Z 또는 우선 순위를 설정하지 않습니다.
- `notoriety24` — 옵션 추가 마스크 notoriety; notoriety와 같은 모양. OR를 통해 이전 것들과 결합되며, 별도의 반경, hue, Z 또는 우선 순위를 설정하지 않습니다.
- `notoriety25` — 옵션 추가 마스크 notoriety; notoriety와 같은 모양. OR를 통해 이전 것들과 결합되며, 별도의 반경, hue, Z 또는 우선 순위를 설정하지 않습니다.
- `notoriety26` — 옵션 추가 마스크 notoriety; notoriety와 같은 모양. OR를 통해 이전 것들과 결합되며, 별도의 반경, hue, Z 또는 우선 순위를 설정하지 않습니다.
- `notoriety27` — 옵션 추가 마스크 notoriety; notoriety와 같은 모양. OR를 통해 이전 것들과 결합되며, 별도의 반경, hue, Z 또는 우선 순위를 설정하지 않습니다.
- `notoriety28` — 옵션 추가 마스크 notoriety; notoriety와 같은 모양. OR를 통해 이전 것들과 결합되며, 별도의 반경, hue, Z 또는 우선 순위를 설정하지 않습니다.
- `notoriety29` — 옵션 추가 마스크 notoriety; notoriety와 같은 모양. OR를 통해 이전 것들과 결합되며, 별도의 반경, hue, Z 또는 우선 순위를 설정하지 않습니다.
- `notoriety30` — 옵션 추가 마스크 notoriety; notoriety와 같은 모양. OR를 통해 이전 것들과 결합되며, 별도의 반경, hue, Z 또는 우선 순위를 설정하지 않습니다.
- `notoriety31` — 옵션 추가 마스크 notoriety; notoriety와 같은 모양. OR를 통해 이전 것들과 결합되며, 별도의 반경, hue, Z 또는 우선 순위를 설정하지 않습니다.

## 반환값

선택된 mobile 또는 0 중 Integer - serial(적합한 것이 없는 경우) 이는 graphic/type가 아닌 ID, 발견된 객체 수 또는 TRUE/FALSE입니다. IF found <> 0 THEN, found = TRUE가 아닙니다. 일단 발견되면 ID는 UO.AddObject, UO.Attack 또는 UO.Follow로 전달될 수 있지만 각 게임 작업은 별도로 호출됩니다.

## 동작

- 검색에서는 클라이언트가 이미 다운로드한 mobiles만 읽습니다. 파기된 기록과 Ignore는 제외됩니다. 호출 자체는 target를 열지 않으며, 공격하지도 않고, 대상으로 이동하지도 않으며, 서버에 원격 개체를 요청하지도 않습니다.
- 거리는 경로 길이가 아닌 기하학적 max(abs(dx),abs(dy))입니다. 근접성이 있다고 해서 벽이 없거나 다른 층에 대한 접근성이 보장되는 것은 아닙니다. 반품 시 상태가 변경될 수 있습니다.
- 생명, 스텔스, 시야는 자동으로 확인되지 않습니다. 중요하다면 aliveOnly/visibleOnly와 함께 GetMobiles를 사용하거나 자체 검사를 사용하세요. 서버의 Enemy 상태로 인해 NPC가 적합하지 않습니다.
- FindItem, FindCount 또는 GetFoundItems를 변경하지 않습니다. 이러한 필드에는 이전 다른 명령의 결과가 포함될 수 있습니다. 반환된 ID를 직접 사용하세요.
- 두 개 이상의 인수: distance, notoriety. 최대 32: 마스크의 반경 및 최대 31. 더 많은 값을 얻으려면 평면 배열을 하나의 인수로 전달하세요. 필터 제거: -1/any/0xFFFF/빈 문자열 또는 빈 배열을 별도로 제거합니다. 특정 코드가 나란히 나열되어 있으면 제한 사항이 유지됩니다.
- self는 제외됩니다. 차이 Z의 한계로 UO.FindVertical()를 준수합니다. 이 명령에는 maxZ 매개변수가 없습니다. 동일한 경우 항상 가장 가까운 것, 즉 더 작은 serial를 선택합니다. notoriety 이후의 인수는 nearest도 아니고 body도 아닌 여전히 notoriety입니다.

### 내부 기능: 실행 순서

이 엔진의 구현은 아래에 설명되어 있습니다. 내부 메소드 이름은 추가 BASIC 명령이 아닙니다.

#### 1. RegisterCompactSearchApi

정확한 인수 수와 매개변수 이름을 기록합니다.

옵션은 비슷한 이름을 가진 다른 명령에 대한 옵션이 되지 않습니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `RegisterCompactSearchApi`.

#### 2. FindFilteredMobileSerial

요청 마스크와 제약 조건을 준비합니다.

처음으로 일치하는 serial 또는 Integer 0를 반환합니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `FindFilteredMobileSerial`.

#### 3. ParseIntMask

스칼라 및 플랫 마스크 요소를 정수 세트로 변환합니다.

완전히 잘못된 마스크는 일치하지 않는 마커를 받습니다. 중첩된 배열은 0가 되지 않습니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ParseIntMask`.

#### 4. CombineMask

개별 인수와 전달된 평면 배열의 요소를 연결합니다.

첫 번째 distance는 마스크에 포함되지 않습니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CombineMask`.

#### 5. FilterMobiles

self/Ignore를 제거하고 거리 Z를 확인하며 notoriety를 허용합니다.

결과는 거리를 기준으로 정렬된 다음 serial로 정렬됩니다. FindItem는 업데이트되지 않습니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `FilterMobiles`.

예제에서는 미리 만들어진 프로시저와 완전한 사용자 정의 기능을 보여줍니다. 내부 C# 메소드는 BASIC와 별도로 호출되지 않습니다.


## 예제

### 가장 가까운 대상을 선택하고 이름을 저장합니다.

```vb
SUB Main()
    # 12는 반지름이고, 5|6는 body가 아니라 Enemy 또는 Murderer입니다.
    VAR found = UO.FindByNotoriety(12, "5|6")
    IF found <> 0 THEN
        UO.AddObject("opponent", found)
        UO.Print("Selected: " + UO.GetName(found))
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 저장된 opponent는 나중에 사용할 수 있습니다. 이 예는 공격하지 않습니다. X/Y에서 대상이 가까운 경우에도 현재 FindVertical도 적용됩니다.

### 배열의 상태 목록과 별도의 코드

```vb
SUB Main()
    DIM allowed[0]
    allowed[0] = 5
    VAR found = UO.FindByNotoriety(8, allowed, 6)
    # 이는 별도의 게임 작업이며 검색의 일부가 아닙니다.
    IF found <> 0 AndAlso NOT UO.IsDead(found) THEN
        UO.Attack(found)
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- allowed에는 Enemy가 포함되고, 별도의 6에는 Murderer가 추가됩니다. 상태는 우선순위별로 정렬되지 않고 결합됩니다. 이 예에서는 살아있는 mobile를 발견한 사람에 대한 공격을 요청합니다. 서버 규칙은 허용되는 사항을 결정합니다.

### 동일한 높이에서 전체 검색 기능

```vb
SUB Main()
    VAR found = FindOpponentAtSameLevel(10)
    IF found <> 0 THEN
        UO.AddObject("same_level", found)
    END IF
END SUB

FUNCTION FindOpponentAtSameLevel(radius)
    # 이 runtime의 설정을 저장하고 검색 후 복원합니다.
    VAR previous = UO.FindVertical()
    TRY
        UO.FindVertical(0)
        RETURN UO.FindByNotoriety(radius, "5|6")
    FINALLY
        UO.FindVertical(previous)
    END TRY
END FUNCTION
```

**매개변수 및 실행 설명:**

- radius — 셀 내 X/Y의 반경입니다. FindVertical(0)에는 동일한 Z가 필요합니다. 이것은 바닥이나 벽 검사가 아닙니다. 이 함수는 ID/0를 반환하고 Finally는 스크립트의 다른 부분에 대한 설정을 저장합니다.

---

[ru](API-UO-FindByNotoriety) · [en](API-UO-FindByNotoriety-en) · [uk](API-UO-FindByNotoriety-uk) · [de](API-UO-FindByNotoriety-de) · [fr](API-UO-FindByNotoriety-fr) · [it](API-UO-FindByNotoriety-it) · [es](API-UO-FindByNotoriety-es) · [zh-tw](API-UO-FindByNotoriety-zh-tw) · [ja](API-UO-FindByNotoriety-ja) · [ko](API-UO-FindByNotoriety-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
