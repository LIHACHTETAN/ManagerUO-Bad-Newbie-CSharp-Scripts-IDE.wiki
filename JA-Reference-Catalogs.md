[Українська](Reference-Catalogs) · [Русский](RU-Reference-Catalogs) · [English](EN-Reference-Catalogs) · [Deutsch](DE-Reference-Catalogs) · [Français](FR-Reference-Catalogs) · [Italiano](IT-Reference-Catalogs) · [Español](ES-Reference-Catalogs) · [繁體中文](ZH-TW-Reference-Catalogs) · [日本語](JA-Reference-Catalogs) · [한국어](KO-Reference-Catalogs)

# カタログ：パラメータに指定できるもの

[ホーム](JA-Home) · [タスク別API](JA-UO-API-by-Topic) ​​· [すべてのコマンド A ～ Z](JA-Runtime-API-Alphabetical-Index)

やりたいことを選択してください。カタログには実際の名前と意味が含まれています。コマンドへのリンクをたどって、その構文、パラメーター、結果、および完全な例を参照してください。

|問題 |どこに行くか |何を見つけますか |
| --- | --- | --- |
|呪文を唱える | [全呪文](JA-Spell-Catalog) | 182 8 つの学校の記録、正確な名前、グローバル ID、単語、試薬、課題 Cast |
| 魔法学校を選択してください | [Magery](JA-Spells-Magery) · [Necromancy](JA-Spells-Necromancy) · [Chivalry](JA-Spells-Chivalry) · [Bushido](JA-Spells-Bushido) · [Ninjitsu](JA-Spells-Ninjitsu) · [Spellweaving](JA-Spells-Spellweaving) · [Mysticism](JA-Spells-Mysticism) · [Mastery](JA-Spells-Mastery) | 選択された学校の個別の最終候補者リスト |
|スキルを使用またはテストする | [スキル](JA-Skill-Catalog) |すべての UseSkill 辞書名、アクティベーションと読み方の違い、索引と例 |
| 商品を売買する | [ストアのリスト](JA-Shop-Lists) | ルールを設定し、ストアを開き、オファーを処理する方法。ルールはGetShopListとどう違うのですか？ |
|アイテムまたはコンテナを選択 | [アイテム](JA-UO-Topic-items) · [目標](JA-UO-Topic-targeting) ​​|シリアル、type、コンテナおよびターゲティングアクション |
|定数または層を理解する | [定数と特殊値](JA-Constants-and-Special-Values) |装備レイヤー、オブジェクト名、方向および特別な値|

## 理解できない状況がよくある

- **自分を隠したい:** [UseSkill("隠す")](JA-API-UO-UseSkill)。そのためには、self、距離、または知名度を追加しないでください。
- **スキルをキャラクターに指示したい:** [UseSkill](JA-API-UO-UseSkill) は 1 つの名前を受け取ります。ターゲットはWaitTargetObjectを別途用意します。
- **移動呪文を使いたいのですが、** [Cast](JA-API-UO-Cast) から名前を取ります [スペルカタログ](JA-Spell-Catalog);ルーンの場合は個別に設定 [ターゲット](JA-API-UO-WaitTargetObject).
- **フライトを確認したい:** [Flying](JA-API-UO-Flying) はステータスを読み取ります。 [ToggleFly](JA-API-UO-ToggleFly)は切り替えを要求します。
- **同時に複数の悪名が欲しいです:** [FindNotoriety](JA-API-UO-FindNotoriety) はマスク 5|6 について説明しています。 Cast はそのようなフィルターを受け入れません。


[ホーム](JA-Home) · [C#](JA-CSharp-Language-Manual) ​​· [IDE](JA-CSharp-IDE) · [API](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes)
