# Age of Power — プレイヤー用コンソールコマンド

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

## これらのコマンドについて

Age of Power のコマンドは、ゲーム内でキャラクターが発言するフレーズです。ClassicUO は通常の発言パケットとしてサーバーへ送り、サーバーが文字列をコマンドとして扱うか通常の発言として扱うかを判断します。Basic IDE Runtime API の一部ではないため、[Basic API マニュアル](JA-API-Manual)には追加しないでください。

安全にコピーできるよう、コマンドの接頭辞には通常の ASCII アポストロフィ `'` を使います。

### 手動入力

ゲーム内の入力欄を開き、完全なコマンドを入力して `Enter` を押します。

```text
'pc status
```

### Basic スクリプトからコマンドを呼び出す

文字列を発言としてサーバーへ送るために `UO.Say` を使います。

```basic
SUB Main()
    UO.Say("'pc status")
END SUB
```

サーバーコマンドにローカル呼び出し `UO.Exec(...)` を使わないでください。これは Basic Runtime コマンド用です。

## 主なコマンド

| コマンドまたはフレーズ | 用途 |
| --- | --- |
| `bank` | バンカーの近くで使用すると、キャラクター個人の銀行箱を開きます。 |
| `guards` | 都市の Guard Zone 内で Murderer または Criminal に対してガードを呼びます。 |

## ベンダー

`<name>` を NPC ベンダーの正確な名前に置き換えます。

| コマンドまたはフレーズ | 用途と条件 |
| --- | --- |
| `<name> buy` | 近くの NPC の商品一覧を開きます。 |
| `<name> sell` | NPC が買い取るバックパック内のアイテムを表示します。 |
| `<name> balance` | 自分のベンダーの残高を表示します。 |
| `<name> gold` | 自分のベンダーが得た gold を回収します。 |
| `<name> deed` | 自分のベンダーを撤去します。銀行口座に 40 000 gold が必要で、未販売品は銀行へ移されます。 |
| `'pc allprice` | バッグ内の全商品に価格を設定します。 |

## 一般コマンド

| コマンド | 用途 |
| --- | --- |
| `'time` | 現在時刻を表示します。 |
| `'name` | 名前を表示します。 |
| `'where` | キャラクターの現在座標を表示します。 |
| `'changepack` | メインのバックパックを変更します。新しいバックパックは現在のものの中に入っている必要があります。 |
| `'rstats <radius>` | 指定した半径内のアイテム数を表示します。 |
| `'allnames` | 説明は記載されていません。 |
| `'resend` | 画面を更新します。テクスチャが正しく表示されない場合に使用します。 |

## 通信

| コマンドまたは接頭辞 | 用途 |
| --- | --- |
| `! <text>` | 叫びます。範囲: `SumStat / 10` 歩。 |
| `; <text>` | ささやきます。範囲: 数歩または `SumStat / 100`。 |
| `'asay <text>` | 同盟ギルドの全メンバーへメッセージを送ります。 |
| `'gsay <text>` | 自分のギルドのオンラインメンバーへメッセージを送ります。 |
| `'rsay <text>` | 自分の種族のメンバーへメッセージを送ります。対象は hobbit、elf、dwarf、drow、vampire、orc です。 |

## クラフト

| コマンド | 用途 |
| --- | --- |
| `'pc craft <number>` | 成功後、選択したアイテムを指定回数だけ繰り返し作製します。 |
| `'craftcreate 0` | リソースを節約する訓練モードとして作製品を破棄します。 |
| `'craftcreate 1` | 作製品を再び保持します。 |
| `'pc craft pack` | 作製品を入れるバッグを選択します。上限はバッグごとに 241 アイテムです。 |

## キャラクターとスキル

| コマンド | 用途 |
| --- | --- |
| `'pc heal self` | 自分に包帯を使います。 |
| `'pc heal lt` | 最後のターゲットに包帯を使います。 |
| `'pc quaf <type>` | 指定した種類のポーションを飲みます: `agile`、`cure`、`expl`、`heal`、`ns`、`posion`、`refresh`、`str`、`mana`、`lsd`。受け付ける表記には `quaf` と `posion` が含まれます。 |
| `'pc follow start` | 追従するターゲットを選択します。もう一度呼び出すと追従を停止します。 |
| `'pc recharge on` / `'pc recharge off` | Mark 中のルーン再充填を有効または無効にします。確率: 30%。 |
| `'pc repeat on` / `'pc repeat off` | リソース採集の自動反復を有効または無効にします。 |
| `'pc autoarm on` / `'pc autoarm off` | `pc heal` と `pc quaf` の後に武器を自動で再装備する機能を有効または無効にします。 |
| `'pc mine <direction>` | キャラクターを基準に選択方向へ採掘します: `center\|n\|s\|e\|w\|ne\|se\|sw\|ne`。 |
| `'pc <skill>` | 完全な名前、または下表の略称でスキルを使います。 |

### スキル名と略称

| スキル | 受け付ける形式 |
| --- | --- |
| Anatomy | `ANATOMY`, `ANAT` |
| Animal Lore | `ANIMALLORE`, `ANLORE`, `ANL` |
| Animal Taming | `TAMING`, `TAME` |
| Arms Lore | `ARMSLORE`, `ARLORE`, `ARL` |
| Begging | `BEGGING`, `BEG` |
| Blacksmithing | `BLACKSMITHING`, `BLACKSMITH`, `BS` |
| Cartography | `CARTOGRAPHY`, `CT`, `CART` |
| Detecting Hidden | `DETECTINGHIDDEN`, `DETECTH`, `DH` |
| Enticement | `ENTICEMENT`, `ENT` |
| Evaluating Intelligence | `EVALUATINGINTEL`, `EVALINT`, `EI` |
| Forensic Evaluation | `FORENSICS`, `FR` |
| Hiding | `HIDING`, `HIDE` |
| Inscription | `INSCRIPTION`, `INSCRIPT`, `INSCR` |
| Item Identification | `ITEMID`, `II` |
| Meditation | `MEDITATION`, `MED` |
| Peacemaking | `PEACEMAKING`, `PM` |
| Poisoning | `POISONING`, `POISON` |
| Provocation | `PROVOCATION`, `PROV` |
| Remove Trap | `REMOVETRAPS`, `RTRAP`, `REMOVET`, `RT` |
| Spirit Speak | `SPIRITSPEAK`, `SPIRITS`, `SPIRIT`, `SS` |
| Stealing | `STEALING`, `STEAL` |
| Stealth | `STEALTH`, `STLTH` |
| Taste Identification | `TASTEID`, `TASTE` |
| Tracking | `TRACKING`, `TRACK` |

## 収監時間とステータス

| コマンドまたはフレーズ | 用途 |
| --- | --- |
| `jail time left` | キャラクターが収監中の場合、残り時間を秒で表示します。 |
| `i want to be weakened` | 青い人型 NPC の近くで Strength を一点下げます。 |
| `i want to be slower` | 対応する NPC の近くで Dexterity を一点下げます。 |
| `i want to be stupid` | 対応する NPC の近くで Intelligence を一点下げます。 |
| `i want to lock my <str\|dex\|int>` | 選択したステータスの成長を固定します。 |
| `i want to unlock my <str\|dex\|int>` | 選択したステータスの成長固定を解除します。 |

サーバーは、繰り返されたステータス低下コマンドを遅れて複数処理することがあります。むやみに繰り返さないでください。五回繰り返すとステータスが五ポイント下がる場合があります。

## ペット操作

`<name>` をペットの名前に置き換えます。

| フレーズ | 用途 |
| --- | --- |
| `<name> come` | ペットを自分のところへ呼びます。 |
| `<name> kill` | 選択したターゲットを攻撃するようペットに命じます。 |
| `<name> follow` | 飼い主を追従するようペットに命じます。 |
| `<name> stop` | ペットを停止させます。 |
| `<name> release` | ペットを解放します。 |
| `<name> transfer` | ターゲットカーソルを使ってペットを別の飼い主へ譲渡します。 |

## 家屋操作

家の中で次のフレーズを発言し、表示されるターゲットカーソルで必要なオブジェクトを選択します。

| フレーズ | 用途 |
| --- | --- |
| `I wish to lock this down` | 家の中でアイテムを固定します。 |
| `I wish to secure this` | 所有者と友人だけが利用できる容器にします。 |
| `I wish to release this` | 固定または保護されたアイテムを解除します。 |
| `I wish to remove this` | サーバールールに従って選択した家屋アイテムを撤去します。 |

## 船の操作

| フレーズ | 用途 |
| --- | --- |
| `Forward` | 前進を開始します。 |
| `Backward` | 後退を開始します。 |
| `Turn left` | 左へ旋回します。 |
| `Turn right` | 右へ旋回します。 |
| `Turn around` | 船を 180 度反転させます。 |
| `One left` | 左へ一タイル移動します。 |
| `One right` | 右へ一タイル移動します。 |
| `Drop anchor` | 錨を下ろして船を停止します。 |
| `Raise anchor` | 錨を上げます。 |
| `Convert to deed` | 船を deed に戻します。 |

## 銀行口座

これらのコマンドはバンカーの近くで機能します。

| コマンド | 用途と条件 |
| --- | --- |
| `'bank add` | gold を選択して銀行口座へ預けます。手数料は 1% です。 |
| `'bank withdraw` | 口座から gold を引き出します。手数料は 4% です。 |
| `'bank balance` | 口座残高を表示します。 |
| `'bank bill <number>` | 指定額の小切手を作成します。費用は 250 gold です。 |

## ギルド

これらのコマンドは guild stone の近くで機能します。

| コマンド | 用途と条件 |
| --- | --- |
| `'guild cloak 1` | 通常のギルドクロークを購入します。価格は 1 000 gold で、50% が金庫へ入ります。 |
| `'guild cloak 2` | `+5` physical defence と全 magic resistances への `+5` を持つクロークを購入します。価格は 10 000 gold で、50% が金庫へ入ります。 |
| `'guild cloak 3` | variant 2 と同じ特性と価格です。 |
| `'guild cloak 4` | `+9` physical defence と全 magic resistances への `+9` を持つクロークを購入します。価格は 100 000 gold で、50% が金庫へ入ります。 |
| `'guild cloak 5` | variant 2 と同じ特性と価格です。 |
| `'guild pay` | ギルド税を支払います。 |
| `'guild pay 0` | 未払い残高をすべて支払います。 |
| `'guild pay <number>` | 指定額を支払います。 |
| `'guild balance` | ギルド金庫の残高を表示します。 |

### Guild Master のみ

| コマンド | 用途と条件 |
| --- | --- |
| `'guild tax` | 設定された税を全メンバーから徴収します。 |
| `'guild tax <number>` | 全メンバーの税額を設定します。 |
| `'guild tax <number> <serial>` | 一人のキャラクターの税額を設定します。 |
| `'guild showtax` | 未払い残高の表を表示します。 |
| `'guild withdraw <number>` | 金庫から小切手で資金を引き出します。最低額: 1 000 gold、小切手費用: 250 gold。 |

## その他のキャラクターコマンド

| コマンド | 用途 |
| --- | --- |
| `'pc status` | karma、fame、kills、満腹度、magic resistances を表示します。 |
| `'pc net` | サーバーメッセージとオブジェクトの表示設定を開きます。 |
| `'pc net all on` / `'pc net all off` | すべてのシステムメッセージを有効または無効にします。 |
| `'pc norrobe on` / `'pc norrobe off` | resurrection robe での蘇生を有効または無効にします。`norrobe` の表記は修正せず保持します。 |
| `'pc lock <password>` | キャラクターの銀行アクセスをロックします。Wiki やスクリプトにパスワードを書き込んだり保存したりしないでください。 |
| `'pc unlock <password>` | 銀行アクセスのロックを解除します。Wiki やスクリプトにパスワードを書き込んだり保存したりしないでください。 |

関連項目: [Age of Power](JA-Age-of-Power)、[クエスト](JA-Age-of-Power-Quests)、[クラフトとリソース](JA-Age-of-Power-Crafting)、[日本語ガイド](Manual-JA)。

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
