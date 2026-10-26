[Українська](Reference-Catalogs) · [Русский](RU-Reference-Catalogs) · [English](EN-Reference-Catalogs) · [Deutsch](DE-Reference-Catalogs) · [Français](FR-Reference-Catalogs) · [Italiano](IT-Reference-Catalogs) · [Español](ES-Reference-Catalogs) · [繁體中文](ZH-TW-Reference-Catalogs) · [日本語](JA-Reference-Catalogs) · [한국어](KO-Reference-Catalogs)

# 目錄：參數中可以指定什麼

[首頁](ZH-TW-Home) · [API 按任務](ZH-TW-UO-API-by-Topic) ​​· [所有指令 A–Z](ZH-TW-Runtime-API-Alphabetical-Index)

選擇你想做的事。目錄包含真實姓名和含義；點擊該命令的連結 - 其語法、參數、結果和完整範例。

| 任務 | 去哪裡 | 你會發現什麼 |
| --- | --- | --- |
|施展法術 | [所有法術](ZH-TW-Spell-Catalog) | 182 八所學校的記錄，準確名稱，全局ID，單詞，試劑和挑戰Cast |
| 選擇魔法學校 | [Magery](ZH-TW-Spells-Magery) · [Necromancy](ZH-TW-Spells-Necromancy) · [Chivalry](ZH-TW-Spells-Chivalry) · [Bushido](ZH-TW-Spells-Bushido) · [Ninjitsu](ZH-TW-Spells-Ninjitsu) · [Spellweaving](ZH-TW-Spells-Spellweaving) · [Mysticism](ZH-TW-Spells-Mysticism) · [Mastery](ZH-TW-Spells-Mastery) | 選定學校的單獨入圍名單 |
|使用或測試技能 | [技能](ZH-TW-Skill-Catalog) |所有UseSkill字典名稱、激活和閱讀差異、索引和範例 |
| 購買或出售商品 | [商品詳情](ZH-TW-Shop-Lists) | 如何設定規則、開店和處理報價；這些規則與 GetShopList |
|選擇物品或容器 | [物品](ZH-TW-UO-Topic-items) · [目標](ZH-TW-UO-Topic-targeting) ​​|串行、type、容器和目標操作 |
| 了解常數或層 | [常數與特殊值](ZH-TW-Constants-and-Special-Values) | 設備層、物件名稱、方向和特殊值 |

## 經常出現難以理解的情況

- **我想隱藏自己：** [UseSkill("隱藏")](ZH-TW-UO-Topic-skills#uouseskill-1)。為此，請勿加上 self、距離或惡名。
- **我想將技能導向到一個角色：** [UseSkill](ZH-TW-UO-Topic-skills#uouseskill-1) 採用一個名稱；目標單獨準備WaitTargetObject。
- **我想使用移動咒語：** [Cast](ZH-TW-UO-Topic-magic#uocast-1) 取名自 [法術目錄](ZH-TW-Spell-Catalog);對於符文，單獨設置 [目標](ZH-TW-UO-Topic-targeting#uowaittargetobject-1).
- **我想查一下航班：** [Flying](ZH-TW-UO-Topic-character#uoflying) 讀取狀態； [ToggleFly](ZH-TW-UO-Topic-character-Part-4#uotogglefly) 請求切換。
- **我同時想要幾個惡名：** [FindNotoriety](ZH-TW-UO-Topic-search-Part-2#uofindnotoriety)解釋了面具5|6; Cast 不接受這類過濾器。


[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [API](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes)
