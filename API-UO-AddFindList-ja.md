# UO.AddFindList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

ルール type/hue を UO.FindList の名前付きセットに追加します。このセットを使用すると、複数のタイプのオブジェクトまたはボディ mobiles を繰り返し検索し、追加順にタイプの優先順位を設定できます。

## 正確な構文

```text
UO.AddFindList(list:Any, type:Any) -> Unit
UO.AddFindList(list:Any, type:Any, color:Any) -> Unit
```

## パラメーター

- `list` — ルールセットの名前 (例: "loot")。 | を付けずに文字列を渡します。この文字はレコード内の区切り文字として使用されます。名前では大文字と小文字は区別されません。これは、serial コンテナーまたは見つかったアイテムの配列ではありません。
- `type` — アイテムの Graphic/type は、serial ではなく、body mobile のいずれかです。通常、Integer 0..65535 (0x0EED を含む)。 -1 または 0xFFFF は、検索時に任意の type を意味します。エントリごとに 1 つの値を指定します。いくつかのタイプは個別の呼び出しによって追加されます。
- `color` — RGB ではなく、オブジェクト/ボディの Hue。 Integer 0..65535; 0 - 通常の hue 0、-1 または 0xFFFF - 任意。 AddFindList では、color を省略すると、検索時に任意の hue を意味します。

## 戻り値

Unit: 戻り値はありません。呼び出しを変数に割り当てたり、TRUE/1 に対してテストしたりしないでください。定義の状態は、UO.InfoFindList() によって推論できます。検索自体は、UO.FindList() を介して個別に起動されます。

## 動作

- 定義は、指定されたスクリプト状態 runtime にあります。独立した他の runtime には独自のセットがあります。 IDE ウィンドウを閉じても、これらのルールはクリアされません。これは設定ファイルやグローバル ゲーム オブジェクトのリストではありません。
- AddFindList はエントリを最後に追加します。繰り返しは削除されません。セットを再プロビジョニングするには、まず ClearFindList("name") を呼び出します。定義を変更しても、受信済みの FindItem/FindCount/GetFoundItems はクリアされません。
- レコードにはテキスト フィールドが保存されます。数値リテラル 0x0EED は "3821" として保存され、文字列 "0x0EED" は "0x0EED" として保存されます。検索では両方のオプションが数値に変換され、DeleteFindList は保存されたテキストを正確に比較します。追加時も削除時も同じフォームを使用してください。
- FindList の不明な名前は空の登録セットではありません。エンジンはそれを数値型のリストとして解析しようとします。数値以外の名前を使用すると、変換エラーが発生します。最後のエントリを削除した後、その名前を検索する前に新しいセットを作成してください。
- 引数はすぐに保存されます。数値 type/hue は FindList でチェックされます。 AddFindList は、アイテムを検索したり、運んだり、serial を Ignore に追加したりしません。

### 内部関数: 実行シーケンス

このエンジンの実装については以下で説明します。内部メソッド名は追加の BASIC コマンドではありません。

#### 1. RegisterLegacyManualAliases

引数の名前と有効な数を登録します。

このコマンドのすべての形式は Unit を返します。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `RegisterLegacyManualAliases`.

#### 2. ExecuteLegacyManualAlias

ブランチ addfindlist では、転送されたフィールドを | 経由で接続します。そしてエントリをリストの最後に追加します。

現在の runtime の state.LegacyLists 内の AddFindList グループで動作します。ゲームパケットは送信しません。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

以下の例は、定義の実際の使用法を示しています。内部名 C# は、BASIC から呼び出されません。


## 使用例

### 独自の戦利品セットを準備して結果を得る

```vb
SUB BuildLoot()
    # セットのみをクリアすると、再度呼び出されたときに重複が防止されます。
    UO.ClearFindList("loot")
    UO.AddFindList("loot", 0x0EED, -1)
    UO.AddFindList("loot", 0x0F7A, -1)
END SUB

SUB Main()
    BuildLoot()
    # ground: ロードされたワールド オブジェクト。 2: 半径、-1: 任意の notoriety。
    # FALSE: 最初のゴールド、次に 2 番目の type。 maxZ=5; Ignoreは有効です。
    VAR first = UO.FindList("loot", ground, 2, -1, FALSE, 5, FALSE)
    IF first = "" THEN
        UO.Print("No matching loot nearby")
        RETURN
    END IF
    VAR items = UO.GetFoundItems()
    FOR EACH item IN items
        UO.Print(UO.GetName(item) + " | stack: " + CStr(UO.FindCount(item)))
    NEXT
END SUB
```

**パラメーターと実行の説明:**

- 0x0EED - ゴールド、0x0F7A - セットの 2 番目の graphic。サーバーデータが異なる場合は、graphicsを置き換えてください。完全な BuildLoot 手順は上に示しています。
- FindCount(item) は、特定のスタックのユニット数を読み取ります。 GetFoundItems には distinct serial が含まれます。この例では転送は実行されません。

### バックパックの中から希望の色のアイテムだけを探す

```vb
SUB Main()
    UO.ClearFindList("colored")
    # type と hue を項目の値に置き換えます。
    UO.AddFindList("colored", 0x0EED, 0x0044)
    VAR first = UO.FindList("colored", "backpack")
    IF first <> "" THEN
        UO.AddObject("colored_item", first)
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 0x0044 は hue をフィルタリングします。これはserialではありません。 backpack はバックパックの直接の中身を検索します。 AddObjectは選択したオブジェクトをこのruntimeに名前を付けて保存します。

### 体型と複数の値 notoriety

```vb
SUB Main()
    UO.ClearFindList("watch")
    UO.AddFindList("watch", 0x0190)
    UO.AddFindList("watch", 0x0191)
    # TRUE: 距離は 2 つの body の順序よりも重要です。
    VAR nearby = UO.FindList("watch", ground, 12, "5|6", TRUE, 10)
    IF nearby <> "" THEN
        UO.AddObject("watched_mobile", nearby)
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 各エントリで、欠落している color は、任意の hue を意味します。 "5|6" 行では 2 つのコード notoriety が許可されます。このフィルターでは通常の Item が除外されます。検索は Follow を攻撃したり起動したりしません。

---

[ru](API-UO-AddFindList) · [en](API-UO-AddFindList-en) · [uk](API-UO-AddFindList-uk) · [de](API-UO-AddFindList-de) · [fr](API-UO-AddFindList-fr) · [it](API-UO-AddFindList-it) · [es](API-UO-AddFindList-es) · [zh-tw](API-UO-AddFindList-zh-tw) · [ja](API-UO-AddFindList-ja) · [ko](API-UO-AddFindList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
