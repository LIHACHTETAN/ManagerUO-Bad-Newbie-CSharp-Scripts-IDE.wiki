[Українська](Age-of-Power-Console-Commands) · [Русский](RU-Age-of-Power-Console-Commands) · [English](EN-Age-of-Power-Console-Commands) · [Deutsch](DE-Age-of-Power-Console-Commands) · [Français](FR-Age-of-Power-Console-Commands) · [Italiano](IT-Age-of-Power-Console-Commands) · [Español](ES-Age-of-Power-Console-Commands) · [繁體中文](ZH-TW-Age-of-Power-Console-Commands) · [日本語](JA-Age-of-Power-Console-Commands) · [한국어](KO-Age-of-Power-Console-Commands)

# Age of Power - コンソールプレイヤーチーム

[Age of Power](JA-Age-of-Power) · [出典](JA-Age-of-Power-Sources)

[これらのコマンドは何ですか?](#これらのコマンドは何ですか) · [基本コマンド](#基本コマンド) · [商人](#商人) · [一般的なコマンド](#一般的なコマンド) · [コミュニケーション](#コミュニケーション) · [クラフト](#クラフト) · [性格とスキル](#性格とスキル) · [刑務所と統計](#刑務所と統計) · [動物管理](#動物管理) · [家の管理](#家の管理) · [船舶管理](#船舶管理) · [銀行口座](#銀行口座) · [ギルド](#ギルド) · [その他の文字コマンド](#その他の文字コマンド)


> このリストはコピー用に正規化されており、サーバーの内部実装については説明されていません。

## これらのコマンドは何ですか?

コマンド Age of Power は、ゲーム内でキャラクターが言うフレーズです。 ClassicUO はそれらを通常の音声パケットとしてサーバーに送信し、サーバーはその行がコマンドであるか通常の音声であるかを判断します。これらは Runtime API C# Scripts IDE には含まれていないため、[Runtime API マニュアル](JA-Runtime-API-Manual) に追加しないでください。

元のリストでは、活字文字 `‘` が接頭辞として使用されています。コピーの場合、ここでは通常の ASCII-アポストロフィ `'` が使用されます。

### 手動入力

ゲーム入力ラインを開き、コマンド全体を記述して、`Enter` を押します。

```text
'pc status
```


`UO.Say` を使用して、行が音声としてサーバーに送信されるようにします。




## 基本コマンド

|コマンド/フレーズ |目的地 |
| --- | --- |
| `bank` |銀行家の近くで、彼は個人の銀行の金庫を開けました。 |
| `guards` |都市のガードゾーンでは、殺人者や犯罪者に対して警備員を呼び出します。 |

## 商人

`<имя>` を NPC 販売者の正確な名前に置き換えます。

|コマンド/フレーズ |目的と条件 |
| --- | --- |
| `<имя> buy` |近くのNPC 製品のリストを開きます。 |
| `<имя> sell` | NPC が購入可能であることを示す backpack のアイテムを表示します。 |
| `<имя> balance` |自分の販売者の財務状況を調べてください。 |
| `<имя> gold` |自分の商人から獲得したゴールドを受け取ります。 |
| `<имя> deed` |自分の販売者を削除します。要件 40 000 ゴールドが銀行口座に指定され、売れ残ったアイテムが銀行に移動されます。 |
| `'pc allprice` |バッグ内のすべてのアイテムの価格を設定します。 |

## 一般的なコマンド

|チーム |目的地 |
| --- | --- |
| `'time` |現在の時刻を表示します。 |
| `'name` |番組名。 |
| `'where` |キャラクターの現在の座標を表示します。 |
| `'changepack` |メイン backpack を変更します。新しい backpack は現在のものに存在する必要があります。 |
| `'rstats <radius>` |指定された半径内にあるものの数を表示します。 |
| `'allnames` |コマンドはリストに存在しますが、その説明はリストには示されていません。 |
| `'resend` |画面を更新します。ヘルプではテクスチャ表示エラーに対して推奨されています。 |

## コミュニケーション

|コマンド/プレフィックス |目的地 |
| --- | --- |
| `! <текст>` |エール：叫ぶ。範囲 - `SumStat / 10` ステップ。 |
| `; <текст>` |ささやき：ささやきます。範囲 - 数ステップまたは `SumStat / 100`。 |
| `'asay <текст>` |同盟ギルドのメンバー全員へのメッセージ。 |
| `'gsay <текст>` |オンラインのギルドのメンバーにメッセージを送ります。 |
| `'rsay <текст>` |自分と同じ人種のメンバーへのメッセージ。ホビット、エルフ、ドワーフ、ドラウ、吸血鬼、オークがリストされています。 |

## クラフト

|チーム |目的地 |
| --- | --- |
| `'pc craft <число>` |試行が成功した後、選択したアイテムの生産を指定された回数繰り返します。 |
| `'craftcreate 0` |創造されたものを破壊する。説明では、これをトレーニング時のリソース節約モードとして定義しています。 |
| `'craftcreate 1` |作ったものをまた残す。 |
| `'pc craft pack` |作成したアイテムを入れるバッグを選択します。制限 - バッグあたり 241 アイテム。 |

## 性格とスキル

|チーム |目的地 |
| --- | --- |
| `'pc heal self` |包帯を巻いて治療しましょう。 |
| `'pc heal lt` |最後のターゲット包帯で治療します。 |
| `'pc quaf <тип>` |指定された種類のポーションを飲みます。利用可能なタイプ: `agile`、`cure`、`expl`、`heal`、`ns`、`posion`、`refresh`、`str`、`mana`、`lsd`。コマンドは `quaf` と正確に入力され、毒の種類は `posion` と入力されます。 |
| `'pc follow start` |従うべき目標を選択してください。繰り返しの呼び出しは追跡を停止します。 |
| `'pc recharge on` / `'pc recharge off` |マークのルーン再充電モードを有効または無効にします。示されているチャンスは30%です。 |
| `'pc repeat on` / `'pc repeat off` |自動繰り返しリソース抽出を有効または無効にします。 |
| `'pc autoarm on` / `'pc autoarm off` | `pc heal` および `pc quaf` 後の武器の自動装備を有効または無効にします。 |
| `'pc mine <направление>` |キャラクターに対して選択した方向に鉱石を採掘します。リストは `center\|n\|s\|e\|w\|ne\|se\|sw\|ne` と書かれます。オプション `nw` が指定されていないため、repeat `ne` は保持されます。 |
| `'pc <skill>` |スキルは、フルネームまたは次の表から指定された略称で使用してください。 |

### スキル名と略称

|スキル |有効なオプション |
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
|アイテムの識別 | `ITEMID`、`II` |
| Meditation | `MEDITATION`, `MED` |
| Peacemaking | `PEACEMAKING`, `PM` |
| Poisoning | `POISONING`, `POISON` |
| Provocation | `PROVOCATION`, `PROV` |
| Remove Trap | `REMOVETRAPS`, `RTRAP`, `REMOVET`, `RT` |
| Spirit Speak | `SPIRITSPEAK`, `SPIRITS`, `SPIRIT`, `SS` |
| Stealing | `STEALING`, `STEAL` |
| Stealth | `STEALTH`, `STLTH` |
|味の識別 | `TASTEID`、`TASTE` |
| Tracking | `TRACKING`, `TRACK` |

## 刑務所と統計

|コマンド/フレーズ |目的地 |
| --- | --- |
| `jail time left` |刑務所にいる間は、残り時間を秒単位で表示します。 |
| `i want to be weakened` |青いヒューマノイド NPC の近くで Strength を 1 つ減らします。 **重要:** ページにはオプション `weaked` が印刷され、説明には `weakened` が印刷されます。サーバーが受け入れた正確なバージョンはゲーム内で確認する必要があります。 |
| `i want to be slower` |適切な NPC 付近で Dexterity を 1 つ減らします。 |
| `i want to be stupid` |適切な NPC 付近で Intelligence を 1 つ減らします。 |
| `i want to lock my <str\|dex\|int>` |選択したステータスの成長をブロックします。 |
| `i want to unlock my <str\|dex\|int>` |選択したステータスの成長のロックを解除します。 |

サーバーは、ダウングレード コマンドの複数回の再試行を遅延して処理する場合があります。やみくもに繰り返さないでください。5 回繰り返すとステータスが 5 単位減少する可能性があるという警告があります。

## 動物管理

`<имя>` をペットの名前に置き換えます。

|フレーズ |目的地 |
| --- | --- |
| `<имя> come` |ペットに電話してください。 |
| `<имя> kill` |選択したターゲットへの攻撃を命令します。 |
| `<имя> follow` |飼い主に従うように命令する。 |
| `<имя> stop` |ペットをやめてください。 |
| `<имя> release` |ペットを解放します。 |
| `<имя> transfer` | target を通じてペットを別の飼い主に譲渡します。 |

## 家の管理

家の中でフレーズを発声し、表示されるターゲットから目的のオブジェクトを選択します。

|フレーズ |目的地 |
| --- | --- |
| `I wish to lock this down` |家の中に物品を固定します。 |
| `I wish to secure this` |所有者と友人のみがコンテナにアクセスできるようにします。 |
| `I wish to release this` |固定を解除するか固定します。 |
| `I wish to remove this` |サーバールールに従って、ハウス内の選択したアイテムを削除します。 |

## 船舶管理

|フレーズ |目的地 |
| --- | --- |
| `Forward` |前進を始めてください。 |
| `Backward` |後方へ移動を開始します。 |
| `Turn left` |左折してください。 |
| `Turn right` |右折。 |
| `Turn around` | 180 度方向転換します。 |
| `One left` | 1 セル左に移動します。 |
| `One right` | 1 セル右に移動します。 |
| `Drop anchor` |錨を降ろして停止します。 |
| `Raise anchor` |アンカーを上げます。 |
| `Convert to deed` |船を動かして行動します。 |

## 銀行口座

これらのチームは銀行家の近くで働いています。

|チーム |目的と条件 |
| --- | --- |
| `'bank add` |ゴールドを選択し、銀行口座に入金します。表示されている料金は 1% です。 |
| `'bank withdraw` |口座からゴールドを引き出します。表示されている料金は 4% です。 |
| `'bank balance` |口座残高を表示します。 |
| `'bank bill <число>` |指定された金額の小切手を作成します。表示価格は250 ゴールドです。 |

## ギルド

チームはギルドストーンの近くで作業します。

|チーム |目的と条件 |
| --- | --- |
| `'guild cloak 1` |通常のギルドマントを購入します。示された価格は1 000 金、50% - 財務省に納められます。 |
| `'guild cloak 2` | `+5` 物理防御力とすべての魔法耐性を持つ `+5` を持つマントを購入します。示されている価格は、10 000 金、50% - 財務省に納められます。 |
| `'guild cloak 3` |オプション2と同じ特性と価格です。 |
| `'guild cloak 4` | `+9` 物理防御力とすべての魔法耐性を持つ `+9` を持つマントを購入します。示されている価格は、100 000 金、50% - 財務省に納められます。 |
| `'guild cloak 5` |オプション2と同じ特性と価格です。 |
| `'guild pay` |ギルド税を支払います。 |
| `'guild pay 0` |すべての借金を返済します。 |
| `'guild pay <число>` |指定された金額を支払います。 |
| `'guild balance` |ギルドの金庫の状態を表示します。 |

### ギルドマスター専用

|チーム |目的と条件 |
| --- | --- |
| `'guild tax` |すべての参加者から確立された税金を取り除きます。 |
| `'guild tax <число>` |すべての参加者に対する税金を設定します。 |
| `'guild tax <число> <serial>` |特定のキャラクターの税金を設定します。 |
| `'guild showtax` |負債表を表示します。 |
| `'guild withdraw <число>` |小切手で国庫からお金を引き出します。最低 - 1 000 ゴールド;小切手の費用は 250 ゴールドです。 |

## その他の文字コマンド

|チーム |目的地 |
| --- | --- |
| `'pc status` |カルマ、名声、殺害、満腹感、魔法耐性を表示します。 |
| `'pc net` |サーバーメッセージとオブジェクトを表示するための一連の設定を開きます。 |
| `'pc net all on` / `'pc net all off` |すべてのシステム メッセージを有効または無効にします。 |
| `'pc norrobe on` / `'pc norrobe off` |復活のローブで復活を有効または無効にします。 `norrobe` のスペルは修正せずにそのまま残されました。 |
| `'pc lock <пароль>` |キャラクターの銀行へのアクセスをブロックします。パスワードを Wiki/スクリプトに公開したり保存したりすることはできません。 |
| `'pc unlock <пароль>` |銀行へのアクセスのブロックを解除します。パスワードを Wiki/スクリプトに公開したり保存したりすることはできません。 |

参照：[Age of Power](JA-Age-of-Power)、[Quest](JA-Age-of-Power-Quests)、[Crafting and Resources](JA-Age-of-Power-Crafting)、[Safety and Rules](JA-Security-and-Server-Rules)。

[ホーム](JA-Home) · [C#](JA-CSharp-Language-Manual) ​​· [IDE](JA-CSharp-IDE) · [API](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes)
