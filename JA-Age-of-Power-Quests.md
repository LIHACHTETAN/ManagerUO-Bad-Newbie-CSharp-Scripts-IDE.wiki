# Age of Power — クエスト

<!-- LOCALIZED-NAVIGATION:START -->
**ナビゲーション:**
- [ガイド](Manual-JA)
- [インストール](JA-Installation)
- [Bad Newbie](JA-Bad-Newbie)
- [Basic Runtime と IDE](JA-Basic)
- [AutoLoad とマクロ](JA-AutoLoad)
- [API マニュアル](JA-API-Manual)
- [完全な Runtime API](Runtime-API-Manual)
- [ビルドとテスト](JA-Build-and-Testing)
- [トラブルシューティング](JA-Troubleshooting)
- [言語](Languages)

**Age of Power:**
- [概要](JA-Age-of-Power)
- [サーバーコマンド](JA-Age-of-Power-Console-Commands)
- [クエスト](JA-Age-of-Power-Quests)
- [クラフト](JA-Age-of-Power-Crafting)
- [リソース](JA-Age-of-Power-Resources)
- [アイテムカタログ](JA-Item-Guide-Age-of-Power)
<!-- LOCALIZED-NAVIGATION:END -->

## Hunter Guild の基本

1. 必要な Hunter Guild NPC を探します。Xenos、Barton、Nolan、Tyrone は依頼を販売し、Mark は依頼を提供します。Mortram は別系統の Cult 依頼を扱います。
2. 受注できるクエスト NPC は名前の前に `!` を表示します。依頼を受けると `?` に変わり、完了後は `v` に変わります。
3. 依頼対象の mutant には赤い髑髏と交差した骨の印があります。
4. quest deed はバックパックに入れたままにします。取り出すと進行が取り消されますが、死亡後も deed はキャラクターに残ります。
5. 目標を達成したら、`v` を表示している NPC のところへ戻ります。

クエストアイコンには `AOP-fonts.zip` が必要です。依頼の間には待ち時間があり、02.06.2025 に短縮されました。

## クエスト NPC の場所

| NPC | 場所 | 座標 | 役割 |
| --- | --- | --- | --- |
| Benedict | Britain | — | quest potions を受け取ります。 |
| Xenos | Yew | `475, 846` | Hunter Guild の依頼を三件販売します。 |
| Barton | Skara Brae | `891, 2390` | Hunter Guild の依頼を三件販売します。 |
| Nolan | Trinsic, Paladin Island | `1983, 2735` | Hunter Guild の依頼を三件販売します。 |
| Tyrone | Britain | — | Hunter Guild の依頼を四件販売します。 |
| Mark | Orc Fort | — | fort を支配するギルドのメンバーに依頼を三件提供します。 |
| Mortram | Vesper、中央広場の西 | `2857, 808` | Cultist 依頼、Blood Crossbow blueprint、Shards of the Cult。 |
| Van | Vesper、中央広場の西 | `2857, 808` | Blood Crossbow の poison および fire 強化レシピを販売します。 |
| Mika | Vesper、中央広場の西 | `2857, 808` | Cultist の secret manuscripts を受け取り、近くの altar を進行させます。 |

### NPC と目印のギャラリー

| 画像 | NPC | 場所と座標 |
| --- | --- | --- |
| ![Benedict — Britain の NPC](images/aop/npc/npc-benedict-britain.jpeg) | Benedict | Britain |
| ![Xenos — Yew の NPC](images/aop/npc/npc-xenos-yew.jpeg) | Xenos | Yew; `475, 846` |
| ![Barton — Skara Brae の NPC](images/aop/npc/npc-barton-skara-brae.jpeg) | Barton | Skara Brae; `891, 2390` |
| ![Nolan — Trinsic の NPC](images/aop/npc/npc-nolan-trinsic.jpeg) | Nolan | Trinsic, Paladin Island; `1983, 2735` |
| ![Tyrone — Britain の NPC](images/aop/npc/npc-tyrone-britain.jpeg) | Tyrone | Britain |
| ![Mark — Orc Fort の NPC](images/aop/npc/npc-mark-orc-fort.png) | Mark | Orc Fort |
| ![Mortram — Vesper の NPC](images/aop/npc/npc-mortram-vesper.png) | Mortram | Vesper、中央広場の西; `2857, 808` |
| ![Van — Vesper の NPC](images/aop/npc/npc-van-vesper.png) | Van | Vesper、中央広場の西; `2857, 808` |
| ![Mika — Vesper の NPC](images/aop/npc/npc-mika-vesper.png) | Mika | Vesper、中央広場の西; `2857, 808` |

## 常設依頼

### Mutant Lord of Abyss

- **NPC:** `Xenos`
- **場所:** Yew
- **座標:** `475, 846`
- **取得:** Xenos から依頼を購入し、quest deed をバックパックに入れたままにします。
- **目標:** `10 Mutant Lord of Abyss` を倒します。有効な対象には赤い髑髏と交差した骨の印があります。
- **完了:** `v` の印が現れたら Xenos のところへ戻ります。
- **報酬:** `60 000` gold、`2 000` fame、6 日間使える名前付きクラス武器。warrior — `No-Dachi`、mage — `Amethyst Staff`、archer — `Composite bow`。

#### 報酬アイテムの種類

| No-Dachi | Composite Bow |
| --- | --- |
| ![No-Dachi のイラスト](images/aop/quest/reward-no-dachi-illustration.jpg) | ![Composite Bow のイラスト](images/aop/quest/reward-composite-bow-illustration.jpg) |

| No-Dachi | Composite Bow |
| --- | --- |
| ![No-Dachi のアイコン](images/aop/quest/reward-no-dachi.gif) | ![Composite Bow のアイコン](images/aop/quest/reward-composite-bow.gif) |

画像は基本アイテム種を示します。一時的なクエスト報酬は、色、名前、追加特性が異なる場合があります。

### Mutant elder gazer

- **NPC:** `Xenos`
- **場所:** Yew
- **座標:** `475, 846`
- **取得:** Xenos から `3 000` gold で依頼を購入し、deed をバックパックに入れたままにします。
- **目標:** `15 Mutant elder gazer` を倒します。
- **完了:** `v` の印が現れたら Xenos のところへ戻ります。
- **報酬:** `38 000` gold と `850` fame。

### Mutant ogre lord

- **NPC:** `Xenos`
- **場所:** Yew
- **座標:** `475, 846`
- **取得:** Xenos から `3 000` gold で依頼を購入し、deed をバックパックに入れたままにします。
- **目標:** `15 Mutant ogre lord` を倒します。
- **完了:** `v` の印が現れたら Xenos のところへ戻ります。
- **報酬:** `31 500` gold と `700` fame。

### Mutant Collector of souls

- **NPC:** `Barton`
- **場所:** Skara Brae
- **座標:** `891, 2390`
- **取得:** Barton から `5 000` gold で依頼を購入し、deed をバックパックに入れたままにします。
- **目標:** `10 Mutant Collector of souls` を倒します。
- **完了:** `v` の印が現れたら Barton のところへ戻ります。
- **報酬:** `60 000` gold、`2 000` fame、`Lesser potion of weapon master`。別の報酬案には `No-Dachi`、`Amber staff`、`Composite bow` があり、クラス対応とアイテム数量は記載されていません。

### Mutant basilisk

- **NPC:** `Barton`
- **場所:** Skara Brae
- **座標:** `891, 2390`
- **取得:** Barton から `3 000` gold で依頼を購入し、deed をバックパックに入れたままにします。
- **目標:** `15 Mutant basilisk` を倒します。
- **完了:** `v` の印が現れたら Barton のところへ戻ります。
- **報酬:** `36 000` gold と `800` fame。

### Mutant Fire gargoyle

- **NPC:** `Barton`
- **場所:** Skara Brae
- **座標:** `891, 2390`
- **取得:** Barton から `1 000` gold で依頼を購入し、deed をバックパックに入れたままにします。
- **目標:** `20 Mutant Fire gargoyle` を倒します。
- **完了:** `v` の印が現れたら Barton のところへ戻ります。
- **報酬:** `21 000` gold と `360` fame。

### Mutant stone harpy

- **NPC:** `Nolan`
- **場所:** Trinsic, Paladin Island
- **座標:** `1983, 2735`
- **取得:** Nolan から `1 000` gold で依頼を購入し、deed をバックパックに入れたままにします。
- **目標:** `20 Mutant stone harpy` を倒します。
- **完了:** `v` の印が現れたら Nolan のところへ戻ります。
- **報酬:** `18 000` gold と `300` fame。

### Mutant ancient brown wyrm

- **NPC:** `Nolan`
- **場所:** Trinsic, Paladin Island
- **座標:** `1983, 2735`
- **取得:** Nolan から `5 000` gold で依頼を購入し、deed をバックパックに入れたままにします。
- **目標:** `10 Mutant ancient brown wyrm` を倒します。
- **完了:** `v` の印が現れたら Nolan のところへ戻ります。
- **報酬:** `120 000` gold、`4 000` fame、6 日間使える名前付きクラス武器。warrior — `No-Dachi`、mage — `Amber staff`、archer — `Composite bow`。

### Mutant elder lich

- **NPC:** `Nolan`
- **場所:** Trinsic, Paladin Island
- **座標:** `1983, 2735`
- **取得:** Nolan から `3 000` gold で依頼を購入し、deed をバックパックに入れたままにします。
- **目標:** `15 Mutant elder lich` を倒します。
- **完了:** `v` の印が現れたら Nolan のところへ戻ります。
- **報酬:** `45 000` gold と `1 000` fame。

### Giant rat

- **NPC:** `Tyrone`
- **場所:** Britain
- **座標:** —
- **取得:** Tyrone から依頼を受け、deed をバックパックに入れたままにします。
- **目標:** `10 Giant rat` を倒します。
- **完了:** `v` の印が現れたら Tyrone のところへ戻ります。
- **報酬:** —

### Mutant bone Magi

- **NPC:** `Tyrone`
- **場所:** Britain
- **座標:** —
- **取得:** Tyrone から `500` gold で依頼を購入し、deed をバックパックに入れたままにします。
- **目標:** `10 Mutant bone Magi` を倒します。
- **完了:** `v` の印が現れたら Tyrone のところへ戻ります。
- **報酬:** `3 600` gold と `70` fame。

### Mutant skeletal knight

- **NPC:** `Tyrone`
- **場所:** Britain
- **座標:** —
- **取得:** Tyrone から `500` gold で依頼を購入し、deed をバックパックに入れたままにします。
- **目標:** `15 Mutant skeletal knight` を倒します。
- **完了:** `v` の印が現れたら Tyrone のところへ戻ります。
- **報酬:** `15 700` gold と `350` fame。

### Mutant mummy

- **NPC:** `Tyrone`
- **場所:** Britain
- **座標:** —
- **取得:** Tyrone から `500` gold で依頼を購入し、deed をバックパックに入れたままにします。
- **目標:** `15 Mutant mummy` を倒します。
- **完了:** `v` の印が現れたら Tyrone のところへ戻ります。
- **報酬:** `11 200` gold と `245` fame。

### Fire lord

- **NPC:** `Mark`
- **場所:** Orc Fort
- **座標:** —
- **取得:** Orc Fort を支配するギルドのメンバーとして Mark から依頼を受け、deed をバックパックに入れたままにします。
- **目標:** `20 Fire lord` を倒します。
- **完了:** `v` の印が現れたら Mark のところへ戻ります。
- **報酬:** —

### White wyrm

- **NPC:** `Mark`
- **場所:** Orc Fort
- **座標:** —
- **取得:** Orc Fort を支配するギルドのメンバーとして Mark から依頼を受け、deed をバックパックに入れたままにします。
- **目標:** `15 White wyrm` を倒します。
- **完了:** `v` の印が現れたら Mark のところへ戻ります。
- **報酬:** —

### Flame bird

- **NPC:** `Mark`
- **場所:** Orc Fort
- **座標:** —
- **取得:** Orc Fort を支配するギルドのメンバーとして Mark から依頼を受け、deed をバックパックに入れたままにします。
- **目標:** `15 Flame bird` を倒します。
- **完了:** `v` の印が現れたら Mark のところへ戻ります。
- **報酬:** Gold、fame、`Orc's warrior mask`、`Orc's archer mask`、`Orc's mage mask`。数量と選択規則は記載されていません。

## Britain — Benedict のポーション交換

- **NPC:** `Benedict`
- **場所:** Britain
- **座標:** —
- **取得:** quest potions を Benedict へ持っていきます。
- **目標:** quest potions を Benedict に渡します。
- **完了:** Benedict と交換します。
- **報酬:** `essence of fireproof` と `10 000` gold。

![Britain のクエスト NPC Benedict](images/aop/quest/benedict-npc-starinnyie-zelya.jpg)

## 常設 Cult システム — Mortram、Van、Mika

三人の NPC は全員、Vesper の中央広場から西、`2857, 808` にいます。

### Cultist

![Cultist のバリエーション](images/aop/quest/cultist-reference.png)

### Mortram

- **NPC:** `Mortram`
- **場所:** Vesper、中央広場の西
- **座標:** `2857, 808`
- **取得:** Mortram と話します。
- **目標:** Britain の主要ダンジョンにいる特に危険な Cult 構成員を狩ります。
- **完了:** 依頼を達成したら Mortram のところへ戻ります。
- **報酬:** Gold と Blood Crossbow 作製用の blueprint。

### Van

- **NPC:** `Van`
- **場所:** Vesper、中央広場の西
- **座標:** `2857, 808`
- **取得:** Blood Crossbow 用の poison 強化レシピ、または hot-blood/fire 強化レシピを購入します。
- **目標:** 危険で tameable な poisonous creatures から poison 部品を得るか、強力な fire creatures から hot blood を得ます。
- **完了:** 選んだ Blood Crossbow 強化を作製します。
- **報酬:** ダメージ、速度、追加特性が向上する一方、lifetime が大幅に短い Blood Crossbow。[武器レシピ](JA-Age-of-Power-Crafting-Weapons)も参照してください。

### Mika と altar

- **NPC:** `Mika`
- **場所:** Vesper、中央広場の西
- **座標:** `2857, 808`
- **取得:** Britain の主要ダンジョンにいる Cult NPC が落とす secret manuscripts を集めます。
- **目標:** manuscripts を Mika に渡し、共有 altar の起動を進めます。
- **完了:** altar の炎が 4 本すべて燃え、pentagram が血で覆われます。その後、pentagram の中央にボスの場所を示すヒントが現れます。
- **報酬:** Mika は manuscript ごとに支払います。

#### Altar の状態

| 非起動の altar | 起動した altar |
| --- | --- |
| ![非起動の Cult altar](images/aop/quest/cult-altar-inactive.png) | ![起動した Cult altar](images/aop/quest/cult-altar-active.png) |

## Shards of the Cult — Mortram（19.08.2025 追加）

- **NPC:** `Mortram`
- **場所:** Vesper、中央広場の西
- **座標:** `2857, 808`
- **取得:** Mortram から Hunter Guild の依頼を受けます。
- **目標:** 各地のダンジョンにいる Cult の魂の幽霊のような残骸、`Void Remnant` を破壊します。
- **完了:** Mortram のところへ戻ります。
- **報酬:** Gold。archer — balanced bow、warrior — shield、mage — wizard's hat。

過去の日付付きイベントは[クエストアーカイブ](JA-Age-of-Power-Quest-Archive)にあります。関連項目: [Age of Power](JA-Age-of-Power)、[コンソールコマンド](JA-Age-of-Power-Console-Commands)、[クラフト](JA-Age-of-Power-Crafting)。

<!-- LOCALIZED-NAVIGATION:START -->
**ナビゲーション:**
- [ガイド](Manual-JA)
- [インストール](JA-Installation)
- [Bad Newbie](JA-Bad-Newbie)
- [Basic Runtime と IDE](JA-Basic)
- [AutoLoad とマクロ](JA-AutoLoad)
- [API マニュアル](JA-API-Manual)
- [完全な Runtime API](Runtime-API-Manual)
- [ビルドとテスト](JA-Build-and-Testing)
- [トラブルシューティング](JA-Troubleshooting)
- [言語](Languages)

**Age of Power:**
- [概要](JA-Age-of-Power)
- [サーバーコマンド](JA-Age-of-Power-Console-Commands)
- [クエスト](JA-Age-of-Power-Quests)
- [クラフト](JA-Age-of-Power-Crafting)
- [リソース](JA-Age-of-Power-Resources)
- [アイテムカタログ](JA-Item-Guide-Age-of-Power)
<!-- LOCALIZED-NAVIGATION:END -->
