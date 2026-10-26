[Українська](Spell-Catalog) · [Русский](RU-Spell-Catalog) · [English](EN-Spell-Catalog) · [Deutsch](DE-Spell-Catalog) · [Français](FR-Spell-Catalog) · [Italiano](IT-Spell-Catalog) · [Español](ES-Spell-Catalog) · [繁體中文](ZH-TW-Spell-Catalog) · [日本語](JA-Spell-Catalog) · [한국어](KO-Spell-Catalog)

# 책의 모든 주문과 능력

[홈](KO-Home) · [카탈로그](KO-Reference-Catalogs)

전체 내장 목록: **182 기록, 8 학교**. 이는 새 명령이 아닌 철자 매개변수 값에 대한 참조입니다.

[UO.Cast](KO-UO-Topic-magic#uocast-1) · [UO.WaitForTarget](KO-UO-Topic-targeting#uowaitfortarget) · [UO.CancelWaitTarget](KO-UO-Topic-targeting#uocancelwaittarget)

## 선택 및 호출 방법

첫 번째 열의 이름이 유일한 인수입니다: `UO.Cast("Greater Heal")`. ID은 내부 프로토콜 참조용으로 제공됩니다. 이름 대신 전송되지 않습니다. 영어 이름은 인터페이스와 함께 번역되지 않습니다.

클라이언트는 또한 테이블에서 주문 단어를 인식합니다. 책을 검색할 때 대소문자, 공백 및 구두점은 고려되지 않습니다. 단어가 일치하면 표 순서대로 첫 번째 학교가 선택됩니다. 명확성을 위해 정확한 이름을 사용하십시오. 추가 이름은 아래에 나열되어 있습니다.

Cast에는 두 번째 인수가 없습니다. 대상을 별도로 선택하십시오: 마우스로 또는 [UO.WaitTargetObject](KO-UO-Topic-targeting#uowaittargetobject-1)를 통해 미리 선택하십시오. 토지는 [UO.WaitTargetTile](KO-UO-Topic-targeting#uowaittargettile), Cast를 이름 하나로 준비하세요. 시야가 없는 주문의 경우 목표가 필요하지 않습니다.

1/TRUE는 성공적인 효과가 아니라 요청 수락을 나타냅니다. 서버는 가용성, 리소스 및 제한 사항을 결정합니다. 숙달에는 수동적 능력도 포함됩니다. 이름이 있다고 해서 그러한 능력을 별도로 시전할 수 있는 것은 아닙니다. Cast는 시야 또는 버스트 버스트를 기다리지 않습니다.

## 테이블을 읽는 방법

"클래스" - 클라이언트 라벨: 유익함/유용함, 유해함/해로움, 중립/중립. 스코프의 모양을 정의하거나 모든 효과를 설명하지는 않습니다. 마나/스킬/십일조 - 서버 가치에 대한 약속이 아닌 책 정의의 가치입니다. "—"는 해당 필드가 이 정의 형식에 지정되지 않았으며 자유 변환이 아님을 의미합니다. Magery의 경우 원은 1..8입니다. 시약은 전적으로 고객의 데이터에 따라 나열됩니다.

[Magery](KO-Spells-Magery) · [Necromancy](KO-Spells-Necromancy) · [Chivalry](KO-Spells-Chivalry) · [Bushido](KO-Spells-Bushido) · [Ninjitsu](KO-Spells-Ninjitsu) · [Spellweaving](KO-Spells-Spellweaving) · [Mysticism](KO-Spells-Mysticism) · [Mastery](KO-Spells-Mastery)

## 마술

| Cast의 이름 | ID | 서클 | 단어 | 수업 | 마나/스킬/십일조 | 시약 |
| --- | ---: | ---: | --- | --- | --- | --- |
| `Clumsy` | 1 | 1 | Uus Jux | Harmful | — / — / — | Bloodmoss, Nightshade |
| `Create Food` | 2 | 1 | In Mani Ylem | Neutral | — / — / — | Garlic, Ginseng, MandrakeRoot |
| `Feeblemind` | 3 | 1 | Rel Wis | Harmful | — / — / — | Nightshade, Ginseng |
| `Heal` | 4 | 1 | In Mani | Beneficial | — / — / — | Garlic, Ginseng, SpidersSilk |
| `Magic Arrow` | 5 | 1 | In Por Ylem | Harmful | — / — / — | SulfurousAsh |
| `Night Sight` | 6 | 1 | In Lor | Beneficial | — / — / — | SpidersSilk, SulfurousAsh |
| `Reactive Armor` | 7 | 1 | Flam Sanct | Beneficial | — / — / — | Garlic, SpidersSilk, SulfurousAsh |
| `Weaken` | 8 | 1 | Des Mani | Harmful | — / — / — | Garlic, Nightshade |
| `Agility` | 9 | 2 | Ex Uus | Beneficial | — / — / — | Bloodmoss, MandrakeRoot |
| `Cunning` | 10 | 2 | Uus Wis | Beneficial | — / — / — | Nightshade, MandrakeRoot |
| `Cure` | 11 | 2 | An Nox | Beneficial | — / — / — | Garlic, Ginseng |
| `Harm` | 12 | 2 | An Mani | Harmful | — / — / — | Nightshade, SpidersSilk |
| `Magic Trap` | 13 | 2 | In Jux | Neutral | — / — / — | Garlic, SpidersSilk, SulfurousAsh |
| `Magic Untrap` | 14 | 2 | An Jux | Neutral | — / — / — | Bloodmoss, SulfurousAsh |
| `Protection` | 15 | 2 | Uus Sanct | Beneficial | — / — / — | Garlic, Ginseng, SulfurousAsh |
| `Strength` | 16 | 2 | Uus Mani | Beneficial | — / — / — | MandrakeRoot, Nightshade |
| `Bless` | 17 | 3 | Rel Sanct | Beneficial | — / — / — | Garlic, MandrakeRoot |
| `Fireball` | 18 | 3 | Vas Flam | Harmful | — / — / — | BlackPearl |
| `Magic Lock` | 19 | 3 | An Por | Neutral | — / — / — | Bloodmoss, Garlic, SulfurousAsh |
| `Poison` | 20 | 3 | In Nox | Harmful | — / — / — | Nightshade |
| `Telekinesis` | 21 | 3 | Ort Por Ylem | Neutral | — / — / — | Bloodmoss, MandrakeRoot |
| `Teleport` | 22 | 3 | Rel Por | Neutral | — / — / — | Bloodmoss, MandrakeRoot |
| `Unlock` | 23 | 3 | Ex Por | Neutral | — / — / — | Bloodmoss, SulfurousAsh |
| `Wall of Stone` | 24 | 3 | In Sanct Ylem | Neutral | — / — / — | Bloodmoss, Garlic |
| `Arch Cure` | 25 | 4 | Vas An Nox | Beneficial | — / — / — | Garlic, Ginseng, MandrakeRoot |
| `Arch Protection` | 26 | 4 | Vas Uus Sanct | Beneficial | — / — / — | Garlic, Ginseng, MandrakeRoot, SulfurousAsh |
| `Curse` | 27 | 4 | Des Sanct | Harmful | — / — / — | Garlic, Nightshade, SulfurousAsh |
| `Fire Field` | 28 | 4 | In Flam Grav | Neutral | — / — / — | BlackPearl, SpidersSilk, SulfurousAsh |
| `Greater Heal` | 29 | 4 | In Vas Mani | Beneficial | — / — / — | Garlic, Ginseng, MandrakeRoot, SpidersSilk |
| `Lightning` | 30 | 4 | Por Ort Grav | Harmful | — / — / — | MandrakeRoot, SulfurousAsh |
| `Mana Drain` | 31 | 4 | Ort Rel | Harmful | — / — / — | BlackPearl, MandrakeRoot, SpidersSilk |
| `Recall` | 32 | 4 | Kal Ort Por | Neutral | — / — / — | BlackPearl, Bloodmoss, MandrakeRoot |
| `Blade Spirits` | 33 | 5 | In Jux Hur Ylem | Neutral | — / — / — | BlackPearl, MandrakeRoot, Nightshade |
| `Dispel Field` | 34 | 5 | An Grav | Neutral | — / — / — | BlackPearl, Garlic, SpidersSilk, SulfurousAsh |
| `Incognito` | 35 | 5 | Kal In Ex | Neutral | — / — / — | Bloodmoss, Garlic, Nightshade |
| `Magic Reflection` | 36 | 5 | In Jux Sanct | Beneficial | — / — / — | Garlic, MandrakeRoot, SpidersSilk |
| `Mind Blast` | 37 | 5 | Por Corp Wis | Harmful | — / — / — | BlackPearl, MandrakeRoot, Nightshade, SulfurousAsh |
| `Paralyze` | 38 | 5 | An Ex Por | Harmful | — / — / — | Garlic, MandrakeRoot, SpidersSilk |
| `Poison Field` | 39 | 5 | In Nox Grav | Neutral | — / — / — | BlackPearl, Nightshade, SpidersSilk |
| `Summon Creature` | 40 | 5 | Kal Xen | Neutral | — / — / — | Bloodmoss, MandrakeRoot, SpidersSilk |
| `Dispel` | 41 | 6 | An Ort | Neutral | — / — / — | Garlic, MandrakeRoot, SulfurousAsh |
| `Energy Bolt` | 42 | 6 | Corp Por | Harmful | — / — / — | BlackPearl, Nightshade |
| `Explosion` | 43 | 6 | Vas Ort Flam | Harmful | — / — / — | Bloodmoss, MandrakeRoot |
| `Invisibility` | 44 | 6 | An Lor Xen | Beneficial | — / — / — | Bloodmoss, Nightshade |
| `Mark` | 45 | 6 | Kal Por Ylem | Neutral | — / — / — | BlackPearl, Bloodmoss, MandrakeRoot |
| `Mass Curse` | 46 | 6 | Vas Des Sanct | Harmful | — / — / — | Garlic, MandrakeRoot, Nightshade, SulfurousAsh |
| `Paralyze Field` | 47 | 6 | In Ex Grav | Neutral | — / — / — | BlackPearl, Ginseng, SpidersSilk |
| `Reveal` | 48 | 6 | Wis Quas | Neutral | — / — / — | Bloodmoss, SulfurousAsh |
| `Chain Lightning` | 49 | 7 | Vas Ort Grav | Harmful | — / — / — | BlackPearl, Bloodmoss, MandrakeRoot, SulfurousAsh |
| `Energy Field` | 50 | 7 | In Sanct Grav | Neutral | — / — / — | BlackPearl, MandrakeRoot, SpidersSilk, SulfurousAsh |
| `Flamestrike` | 51 | 7 | Kal Vas Flam | Harmful | — / — / — | SpidersSilk, SulfurousAsh |
| `Gate Travel` | 52 | 7 | Vas Rel Por | Neutral | — / — / — | BlackPearl, MandrakeRoot, SulfurousAsh |
| `Mana Vampire` | 53 | 7 | Ort Sanct | Harmful | — / — / — | BlackPearl, Bloodmoss, MandrakeRoot, SpidersSilk |
| `Mass Dispel` | 54 | 7 | Vas An Ort | Neutral | — / — / — | BlackPearl, Garlic, MandrakeRoot, SulfurousAsh |
| `Meteor Swarm` | 55 | 7 | Flam Kal Des Ylem | Harmful | — / — / — | Bloodmoss, MandrakeRoot, SpidersSilk, SulfurousAsh |
| `Polymorph` | 56 | 7 | Vas Ylem Rel | Neutral | — / — / — | Bloodmoss, MandrakeRoot, SpidersSilk |
| `Earthquake` | 57 | 8 | In Vas Por | Harmful | — / — / — | Bloodmoss, Ginseng, MandrakeRoot, SulfurousAsh |
| `Energy Vortex` | 58 | 8 | Vas Corp Por | Neutral | — / — / — | BlackPearl, Bloodmoss, MandrakeRoot, Nightshade |
| `Resurrection` | 59 | 8 | An Corp | Beneficial | — / — / — | Bloodmoss, Ginseng, Garlic |
| `Air Elemental` | 60 | 8 | Kal Vas Xen Hur | Neutral | — / — / — | Bloodmoss, MandrakeRoot, SpidersSilk |
| `Summon Daemon` | 61 | 8 | Kal Vas Xen Corp | Neutral | — / — / — | Bloodmoss, MandrakeRoot, SpidersSilk, SulfurousAsh |
| `Earth Elemental` | 62 | 8 | Kal Vas Xen Ylem | Neutral | — / — / — | Bloodmoss, MandrakeRoot, SpidersSilk |
| `Fire Elemental` | 63 | 8 | Kal Vas Xen Flam | Neutral | — / — / — | Bloodmoss, MandrakeRoot, SpidersSilk, SulfurousAsh |
| `Water Elemental` | 64 | 8 | Kal Vas Xen An Flam | Neutral | — / — / — | Bloodmoss, MandrakeRoot, SpidersSilk |

## 점

| Cast의 이름 | ID | 서클 | 단어 | 수업 | 마나/스킬/십일조 | 시약 |
| --- | ---: | ---: | --- | --- | --- | --- |
| `Animate Dead` | 101 | — | Uus Corp | Neutral | 23 / 40 / — | DaemonBlood, GraveDust |
| `Blood Oath` | 102 | — | In Jux Mani Xen | Harmful | 13 / 20 / — | DaemonBlood |
| `Corpse Skin` | 103 | — | In Agle Corp Ylem | Harmful | 11 / 20 / — | BatWing, GraveDust |
| `Curse Weapon` | 104 | — | An Sanct Gra Char | Neutral | 7 / 0 / — | PigIron |
| `Evil Omen` | 105 | — | Pas Tym An Sanct | Harmful | 11 / 20 / — | BatWing, NoxCrystal |
| `Horrific Beast` | 106 | — | Rel Xen Vas Bal | Neutral | 11 / 40 / — | BatWing, DaemonBlood |
| `Lich Form` | 107 | — | Rel Xen Corp Ort | Neutral | 25 / 70 / — | DaemonBlood, GraveDust, NoxCrystal |
| `Mind Rot` | 108 | — | Wis An Ben | Harmful | 17 / 30 / — | BatWing, DaemonBlood, PigIron |
| `Pain Spike` | 109 | — | In Sar | Harmful | 5 / 20 / — | GraveDust, PigIron |
| `Poison Strike` | 110 | — | In Vas Nox | Harmful | 17 / 50 / — | NoxCrystal |
| `Strangle` | 111 | — | In Bal Nox | Harmful | 29 / 65 / — | DaemonBlood, NoxCrystal |
| `Summon Familiar` | 112 | — | Kal Xen Bal | Neutral | 17 / 30 / — | BatWing, DaemonBlood, GraveDust |
| `Vampiric Embrace` | 113 | — | Rel Xen An Sanct | Neutral | 25 / 99 / — | BatWing, NoxCrystal, PigIron |
| `Vengeful Spirit` | 114 | — | Kal Xen Bal Beh | Harmful | 41 / 80 / — | BatWing, GraveDust, PigIron |
| `Wither` | 115 | — | Kal Vas An Flam | Harmful | 23 / 60 / — | GraveDust, NoxCrystal, PigIron |
| `Wraith Form` | 116 | — | Rel Xen Um | Neutral | 17 / 20 / — | NoxCrystal, PigIron |
| `Exorcism` | 117 | — | Ort Corp Grav | Neutral | 40 / 80 / — | NoxCrystal, GraveDust |

## 기사도

| Cast의 이름 | ID | 서클 | 단어 | 수업 | 마나/스킬/십일조 | 시약 |
| --- | ---: | ---: | --- | --- | --- | --- |
| `Cleanse by Fire` | 201 | — | Expor Flamus | Beneficial | 10 / 5 / 10 | — |
| `Close Wounds` | 202 | — | Obsu Vulni | Beneficial | 10 / 0 / 10 | — |
| `Consecrate Weapon` | 203 | — | Consecrus Arma | Neutral | 10 / 15 / 10 | — |
| `Dispel Evil` | 204 | — | Dispiro Malas | Neutral | 10 / 35 / 10 | — |
| `Divine Fury` | 205 | — | Divinum Furis | Neutral | 10 / 25 / 10 | — |
| `Enemy of One` | 206 | — | Forul Solum | Neutral | 20 / 45 / 10 | — |
| `Holy Light` | 207 | — | Augus Luminos | Harmful | 20 / 55 / 10 | — |
| `Noble Sacrifice` | 208 | — | Dium Prostra | Beneficial | 20 / 65 / 30 | — |
| `Remove Curse` | 209 | — | Extermo Vomica | Beneficial | 20 / 5 / 10 | — |
| `Sacred Journey` | 210 | — | Sanctum Viatas | Neutral | 20 / 5 / 10 | — |

## 부시도

| Cast의 이름 | ID | 서클 | 단어 | 수업 | 마나/스킬/십일조 | 시약 |
| --- | ---: | ---: | --- | --- | --- | --- |
| `Honorable Execution` | 401 | — | — | Harmful | 0 / 25 / — | — |
| `Confidence` | 402 | — | — | Beneficial | 10 / 25 / — | — |
| `Evasion` | 403 | — | — | Beneficial | 10 / 60 / — | — |
| `Counter Attack` | 404 | — | — | Harmful | 5 / 40 / — | — |
| `Lightning Strike` | 405 | — | — | Harmful | 10 / 50 / — | — |
| `Momentum Strike` | 406 | — | — | Harmful | 10 / 70 / — | — |

## 닌지츠

| Cast의 이름 | ID | 서클 | 단어 | 수업 | 마나/스킬/십일조 | 시약 |
| --- | ---: | ---: | --- | --- | --- | --- |
| `Focus Attack` | 501 | — | — | Harmful | 20 / 60 / — | — |
| `Death Strike` | 502 | — | — | Harmful | 30 / 85 / — | — |
| `Animal Form` | 503 | — | — | Beneficial | 0 / 10 / — | — |
| `Ki Attack` | 504 | — | — | Harmful | 25 / 80 / — | — |
| `Surprise Attack` | 505 | — | — | Harmful | 20 / 30 / — | — |
| `Backstab` | 506 | — | — | Harmful | 30 / 20 / — | — |
| `Shadowjump` | 507 | — | — | Neutral | 15 / 50 / — | — |
| `Mirror Image` | 508 | — | — | Neutral | 10 / 40 / — | — |

## 주문 짜기

| Cast의 이름 | ID | 서클 | 단어 | 수업 | 마나/스킬/십일조 | 시약 |
| --- | ---: | ---: | --- | --- | --- | --- |
| `Arcane Circle` | 601 | — | Myrshalee | Neutral | 20 / 0 / — | — |
| `Gift of Renewal` | 602 | — | Olorisstra | Beneficial | 24 / 0 / — | — |
| `Immolating Weapon` | 603 | — | Thalshara | Neutral | 32 / 10 / — | — |
| `Attunement` | 604 | — | Haeldril | Harmful | 24 / 0 / — | — |
| `Thunderstorm` | 605 | — | Erelonia | Harmful | 32 / 10 / — | — |
| `Nature's Fury` | 606 | — | Rauvvrae | Neutral | 24 / 0 / — | — |
| `Summon Fey` | 607 | — | Alalithra | Neutral | 10 / 38 / — | — |
| `Summon Fiend` | 608 | — | Nylisstra | Neutral | 10 / 38 / — | — |
| `Reaper Form` | 609 | — | Tarisstree | Neutral | 34 / 24 / — | — |
| `Wildfire` | 610 | — | Haelyn | Harmful | 50 / 66 / — | — |
| `Essence of Wind` | 611 | — | Anathrae | Harmful | 40 / 52 / — | — |
| `Dryad Allure` | 612 | — | Rathril | Neutral | 40 / 52 / — | — |
| `Ethereal Voyage` | 613 | — | Orlavdra | Neutral | 32 / 24 / — | — |
| `Word of Death` | 614 | — | Nyraxle | Harmful | 50 / 23 / — | — |
| `Gift of Life` | 615 | — | Illorae | Beneficial | 70 / 38 / — | — |
| `Arcane Empowerment` | 616 | — | Aslavdra | Beneficial | 50 / 24 / — | — |

## 비밀

| Cast의 이름 | ID | 서클 | 단어 | 수업 | 마나/스킬/십일조 | 시약 |
| --- | ---: | ---: | --- | --- | --- | --- |
| `Nether Bolt` | 678 | — | In Corp Ylem | Harmful | 4 / 0 / — | BlackPearl, SulfurousAsh |
| `Healing Stone` | 679 | — | Kal In Mani | Neutral | 4 / 0 / — | Bone, Garlic, Ginseng, SpidersSilk |
| `Purge Magic` | 680 | — | An Ort Sanct | Beneficial | 6 / 8 / — | FertileDirt, Garlic, MandrakeRoot, SulfurousAsh |
| `Enchant` | 681 | — | In Ort Ylem | Neutral | 6 / 8 / — | SpidersSilk, MandrakeRoot, SulfurousAsh |
| `Sleep` | 682 | — | In Zu | Harmful | 8 / 20 / — | Nightshade, SpidersSilk, BlackPearl |
| `Eagle Strike` | 683 | — | Kal Por Xen | Harmful | 9 / 20 / — | Bloodmoss, Bone, MandrakeRoot, SpidersSilk |
| `Animated Weapon` | 684 | — | In Jux Por Ylem | Neutral | 11 / 33 / — | Bone, BlackPearl, MandrakeRoot, Nightshade |
| `Stone Form` | 685 | — | In Rel Ylem | Neutral | 11 / 33 / — | Bloodmoss, FertileDirt, Garlic |
| `Spell Trigger` | 686 | — | In Vas Ort Ex | Neutral | 14 / 45 / — | DragonsBlood, Garlic, MandrakeRoot, SpidersSilk |
| `Mass Sleep` | 687 | — | Vas Zu | Harmful | 14 / 45 / — | Ginseng, Nightshade, SpidersSilk |
| `Cleansing Winds` | 688 | — | In Vas Mani Hur | Beneficial | 20 / 58 / — | DragonsBlood, Garlic, Ginseng, MandrakeRoot |
| `Bombard` | 689 | — | Corp Por Ylem | Harmful | 20 / 58 / — | Bloodmoss, DragonsBlood, Garlic, SulfurousAsh |
| `Spell Plague` | 690 | — | Vas Rel Jux Ort | Harmful | 40 / 70 / — | DemonBone, DragonsBlood, Nightshade, SulfurousAsh |
| `Hail Storm` | 691 | — | Kal Des Ylem | Harmful | 50 / 70 / — | DragonsBlood, BlackPearl, Bloodmoss, MandrakeRoot |
| `Nether Cyclone` | 692 | — | Grav Hur | Harmful | 50 / 83 / — | MandrakeRoot, Nightshade, SulfurousAsh, Bloodmoss |
| `Rising Colossus` | 693 | — | Kal Vas Xen Corp Ylem | Neutral | 50 / 83 / — | DemonBone, DragonsBlood, FertileDirt, Nightshade |

## 지배

| Cast의 이름 | ID | 서클 | 단어 | 수업 | 마나/스킬/십일조 | 시약 |
| --- | ---: | ---: | --- | --- | --- | --- |
| `Inspire` | 701 | — | Uus Por | Beneficial | 16 / 90 / 4 | — |
| `Invigorate` | 702 | — | An Zu | Beneficial | 22 / 90 / 5 | — |
| `Resilience` | 703 | — | Kal Mani Tym | Beneficial | 16 / 90 / 4 | — |
| `Perseverance` | 704 | — | Uus Jux Sanct | Beneficial | 18 / 90 / 5 | — |
| `Tribulation` | 705 | — | In Jux Hur Rel | Harmful | 24 / 90 / 10 | — |
| `Despair` | 706 | — | Kal Des Mani Tym | Harmful | 26 / 90 / 12 | — |
| `Death Ray` | 707 | — | In Grav Corp | Harmful | 50 / 90 / 35 | BlackPearl, Bloodmoss, SpidersSilk |
| `Ethereal Burst` | 708 | — | Uus Ort Grav | Beneficial | 0 / 90 / 0 | Bloodmoss, Ginseng, MandrakeRoot |
| `Nether Blast` | 709 | — | In Vas Xen Por | Harmful | 40 / 90 / 0 | DragonsBlood, DemonBone |
| `Mystic Weapon` | 710 | — | Vas Ylem Wis | Neutral | 40 / 90 / 0 | FertileDirt, Bone |
| `Command Undead` | 711 | — | In Corp Xen Por | Neutral | 40 / 90 / 0 | DaemonBlood, PigIron, BatWing |
| `Conduit` | 712 | — | Uus Corp Grav | Harmful | 40 / 90 / 0 | NoxCrystal, BatWing, GraveDust |
| `Mana Shield` | 713 | — | Faerkulggen | Beneficial | 40 / 90 / 0 | — |
| `Summon Reaper` | 714 | — | Lartarisstree | Neutral | 50 / 90 / 0 | — |
| `Enchanted Summoning` | 715 | — | — | Neutral | 0 / 90 / 0 | — |
| `Anticipate Hit` | 716 | — | — | Neutral | 10 / 90 / 0 | — |
| `Warcry` | 717 | — | — | Neutral | 40 / 90 / 0 | — |
| `Intuition` | 718 | — | — | Neutral | 0 / 90 / 0 | — |
| `Rejuvenate` | 719 | — | — | Neutral | 10 / 90 / 35 | — |
| `Holy Fist` | 720 | — | — | Neutral | 50 / 90 / 35 | — |
| `Shadow` | 721 | — | — | Neutral | 10 / 90 / 4 | — |
| `White Tiger Form` | 722 | — | — | Neutral | 10 / 90 / 0 | — |
| `Flaming Shot` | 723 | — | — | Neutral | 30 / 90 / 0 | — |
| `Playing The Odds` | 724 | — | — | Neutral | 25 / 90 / 0 | — |
| `Thrust` | 725 | — | — | Neutral | 30 / 90 / 20 | — |
| `Pierce` | 726 | — | — | Neutral | 20 / 90 / 0 | — |
| `Stagger` | 727 | — | — | Neutral | 20 / 90 / 0 | — |
| `Toughness` | 728 | — | — | Neutral | 20 / 90 / 20 | — |
| `Onslaught` | 729 | — | — | Neutral | 20 / 90 / 0 | — |
| `Focused Eye` | 730 | — | — | Neutral | 20 / 90 / 20 | — |
| `Elemental Fury` | 731 | — | — | Neutral | 20 / 90 / 0 | — |
| `Called Shot` | 732 | — | — | Neutral | 40 / 90 / 0 | — |
| `Warrior's Gifts` | 733 | — | — | Neutral | 50 / 90 / 0 | — |
| `Shield Bash` | 734 | — | — | Neutral | 50 / 90 / 0 | — |
| `Bodyguard` | 735 | — | — | Neutral | 40 / 90 / 0 | — |
| `Heighten Senses` | 736 | — | — | Neutral | 10 / 90 / 10 | — |
| `Tolerance` | 737 | — | — | Neutral | 20 / 90 / 0 | — |
| `Injected Strike` | 738 | — | — | Neutral | 30 / 90 / 0 | — |
| `Potency` | 739 | — | — | Neutral | 0 / 90 / 0 | — |
| `Rampage` | 740 | — | — | Neutral | 20 / 90 / 0 | — |
| `Fists of Fury` | 741 | — | — | Neutral | 20 / 90 / 0 | — |
| `Knockout` | 742 | — | — | Neutral | 0 / 90 / 0 | — |
| `Whispering` | 743 | — | — | Neutral | 40 / 90 / 0 | — |
| `Combat Training` | 744 | — | — | Neutral | 40 / 90 / 0 | — |
| `Boarding` | 745 | — | — | Neutral | 0 / 90 / 0 | — |

## 지표계층

정식 버전에서는 이 목록의 182 항목 중 163에 대한 표시가 제공됩니다. 설정 Bad Newbie를 사용하면 학교 시간과 주문 시간을 별도로 설정할 수 있습니다. 이는 스트립 지속 시간의 추정치입니다. 서버 시전 속도를 변경하지 않으며 효과/버프의 지속 시간을 카운트다운하지 않습니다. Bad Newbie이 없는 클래식에서는 표시기가 비활성화됩니다.

귀하의 카스트는 귀하가 보낸 주문 번호로 인식됩니다. 외계인 - 받은 이름이나 단어로. 정확한 단어가 없는 애니메이션을 사용하면 일반 캐스팅만 표시할 수 있고 주문을 추측할 수는 없습니다. 서버가 적절한 신호를 보내지 않으면 외계인 카스트가 인식되지 않습니다. 지정된 시간에는 서버 구성이 필요합니다.

- **패시브 능력 - 별도의 계급이 없습니다:** `Enchanted Summoning`, `Anticipate Hit`, `Intuition`, `Warrior's Gifts`, `Potency`, `Knockout`, `Boarding`.
- **전투 기술 - 공격 준비, 시전 시간 아님:** `Honorable Execution`, `Lightning Strike`, `Momentum Strike`, `Focus Attack`, `Death Strike`, `Ki Attack`, `Surprise Attack`, `Backstab`, `Pierce`, `Stagger`, `Onslaught`, `Fists of Fury`.

이러한 항목은 카탈로그에 남아 있지만 클라이언트는 해당 항목에 대한 더미 막대와 시간 필드를 표시하지 않습니다. 예를 들어 Confidence의 활성화 단계는 짧은 반면 Lightning Strike는 공격을 준비합니다. 동일한 학교가 동일한 역학을 의미하지는 않습니다.

## 추가 이름

이는 동일한 ID의 별칭입니다. 별도의 주문을 생성하지 않습니다.

| 별칭 ​​| ID | 도서명 |
| --- | ---: | --- |
| `Telekenisis` | 21 | Telekinesis |
| `Reflection` | 36 | 매직 반사 |
| `Summ. Creature` | 40 | Summon Creature |
| `Flame Strike` | 51 | Flamestrike |
| `Gate` | 52 | Gate Travel |

## 완전한 예

### 제한된 기대로 자신을 대하기



`Greater Heal` - ID 29, `self` - 문자; 4000는 시간 초과(밀리초)의 예입니다. 이때 다른 대상 스크립트가 완료되어야 합니다. 잡지와 건강 상태를 확인하세요. 치료가 중단될 수 있습니다.

### 주문 이름으로 수동 대상 선택



여기에는 자동 목표가 설정되어 있지 않습니다. 서버가 치료 시력을 열면 원하는 캐릭터를 클릭하십시오. 실패하면 로그를 확인하십시오. 숫자 11는 Magery에서 선택되었습니다.

### 자동 시력이 없는 또 다른 학교



여기에는 표의 Bushido라는 이름이 사용됩니다. 이 기능을 사용하려면 서버 지원과 적절한 조건이 필요합니다. 1는 획득한 효과를 확인하지 않습니다. 이동 주문은 [UO.Cast](KO-UO-Topic-magic#uocast-1)를 통해 이름으로도 호출됩니다. 대상은 [UO.WaitTargetObject](KO-UO-Topic-targeting#uowaittargetobject-1)를 통해 별도로 지정됩니다.

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [API](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes)
