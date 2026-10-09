# UO.ClearFindList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

1 つの名前付き検索セット、または現在の runtime のすべての AddFindList セットの定義を削除します。ルールが蓄積するのを防ぐためにフィルターを再構成する前に使用されます。

## 正確な構文

```text
UO.ClearFindList() -> Unit
UO.ClearFindList(list:Any) -> Unit
```

## パラメーター

- `list` — ルールセットの名前 (例: "loot")。 | を付けずに文字列を渡します。この文字はレコード内の区切り文字として使用されます。名前では大文字と小文字は区別されません。これは、serial コンテナーまたは見つかったアイテムの配列ではありません。引数が欠落している場合、その runtime 内のすべての AddFindList 定義が削除されます。

## 戻り値

Unit: 戻り値はありません。呼び出しを変数に割り当てたり、TRUE/1 に対してテストしたりしないでください。定義の状態は、UO.InfoFindList() によって推論できます。検索自体は、UO.FindList() を介して個別に起動されます。

## 動作

- 定義は、指定されたスクリプト状態 runtime にあります。独立した他の runtime には独自のセットがあります。 IDE ウィンドウを閉じても、これらのルールはクリアされません。これは設定ファイルやグローバル ゲーム オブジェクトのリストではありません。
- AddFindList はエントリを最後に追加します。繰り返しは削除されません。セットを再プロビジョニングするには、まず ClearFindList("name") を呼び出します。定義を変更しても、受信済みの FindItem/FindCount/GetFoundItems はクリアされません。
- レコードにはテキスト フィールドが保存されます。数値リテラル 0x0EED は "3821" として保存され、文字列 "0x0EED" は "0x0EED" として保存されます。検索では両方のオプションが数値に変換され、DeleteFindList は保存されたテキストを正確に比較します。追加時も削除時も同じフォームを使用してください。
- FindList の不明な名前は空の登録セットではありません。エンジンはそれを数値型のリストとして解析しようとします。数値以外の名前を使用すると、変換エラーが発生します。最後のエントリを削除した後、その名前を検索する前に新しいセットを作成してください。
- 存在しない名前は安全です。何も削除されません。このコマンドは、ゲーム アイテムの削除、Ignore のクリア、または移動のキャンセルを行いません。

### 内部関数: 実行シーケンス

このエンジンの実装については以下で説明します。内部メソッド名は追加の BASIC コマンドではありません。

#### 1. RegisterLegacyManualAliases

引数の名前と有効な数を登録します。

このコマンドのすべての形式は Unit を返します。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `RegisterLegacyManualAliases`.

#### 2. ExecuteLegacyManualAlias

引数を指定しないと、グループ全体の Clear を実行します。 with list は、一致する最初のフィールドを持つ行を削除します。

現在の runtime の state.LegacyLists 内の AddFindList グループで動作します。ゲームパケットは送信しません。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

以下の例は、定義の実際の使用法を示しています。内部名 C# は、BASIC から呼び出されません。


## 使用例

### 1 つのセットを再構成する

```vb
SUB BuildLoot()
    # セットのみをクリアすると、再度呼び出されたときに重複が防止されます。
    UO.ClearFindList("loot")
    UO.AddFindList("loot", 0x0EED, -1)
    UO.AddFindList("loot", 0x0F7A, -1)
END SUB

SUB Main()
    BuildLoot()
    # 2 回目の呼び出しでは、さらに 2 つ追加するのではなく、同じルールを置き換えます。
    BuildLoot()
    UO.InfoFindList()
END SUB
```

**パラメーターと実行の説明:**

- BuildLoot 内では、loot のみがクリアされます。このスクリプトの他の名前付きセットは保存されます。

### 季節限定セットを交換し、予備を保管してください

```vb
SUB Main()
    UO.AddFindList("reserve", 0x0EED)
    UO.AddFindList("season", 0x0F7A)
    # 名前は大文字と小文字を区別せずに比較されます。 reserve が保存されます。
    UO.ClearFindList("SEASON")
    UO.AddFindList("season", 0x0EED, 0x0044)
    UO.InfoFindList()
END SUB
```

**パラメーターと実行の説明:**

- SEASON レジスタは重要ではありません。 reserve は残ります。 season には、新しい type/hue のみが存在します。クリーニング後、最初にレコードが追加され、その後、名前による検索が許可されます。

### 新しいスクリプトモードの前に完全にリセット

```vb
SUB Main()
    UO.AddFindList("old_loot", 0x0EED)
    UO.AddFindList("old_watch", 0x0190)
    UO.AddFindList("old_watch", 0x0191)
    # 引数なし: 両方のセットを意図的に削除します。
    UO.ClearFindList()
    UO.AddFindList("current", 0x0F7A, -1)
    VAR found = UO.FindList("current", "backpack")
    IF found <> "" THEN
        UO.AddObject("current_supply", found)
    END IF
END SUB
```

**パラメーターと実行の説明:**

- ClearFindList() は現在の runtime のすべての定義に影響するため、ライブラリ プロシージャには通常、自己名前付きフォームの方が適しています。

---

[ru](API-UO-ClearFindList) · [en](API-UO-ClearFindList-en) · [uk](API-UO-ClearFindList-uk) · [de](API-UO-ClearFindList-de) · [fr](API-UO-ClearFindList-fr) · [it](API-UO-ClearFindList-it) · [es](API-UO-ClearFindList-es) · [zh-tw](API-UO-ClearFindList-zh-tw) · [ja](API-UO-ClearFindList-ja) · [ko](API-UO-ClearFindList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
