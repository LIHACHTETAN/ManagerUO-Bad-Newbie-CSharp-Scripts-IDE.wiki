# UO.DeleteFindList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

指定されたプレフィックス list、list/type、または list/type/color に一致するすべての定義を削除します。残りの設定ルールを維持しながら、1 つのタイプのアイテムまたは特定の hue を削除できます。

## 正確な構文

```text
UO.DeleteFindList(list:Any) -> Unit
UO.DeleteFindList(list:Any, type:Any) -> Unit
UO.DeleteFindList(list:Any, type:Any, color:Any) -> Unit
```

## パラメーター

- `list` — ルールセットの名前 (例: "loot")。 | を付けずに文字列を渡します。この文字はレコード内の区切り文字として使用されます。名前では大文字と小文字は区別されません。これは、serial コンテナーまたは見つかったアイテムの配列ではありません。
- `type` — アイテムの Graphic/type は、serial ではなく、body mobile のいずれかです。通常、Integer 0..65535 (0x0EED を含む)。 -1 または 0xFFFF は、検索時に任意の type を意味します。エントリごとに 1 つの値を指定します。いくつかのタイプは個別の呼び出しによって追加されます。削除するには、フィールドのテキストが比較されます。スキップすると、すべての名前エントリが削除されます。
- `color` — RGB ではなく、オブジェクト/ボディの Hue。 Integer 0..65535; 0 - 通常の hue 0、-1 または 0xFFFF - 任意。 AddFindList では、color を省略すると、検索時に任意の hue を意味します。削除の場合、これは wildcard ではなくリテラル フィールドです。-1 は、明示的に保存された -1 を持つレコードのみを削除します。 color をスキップすると、hue に関係なく、すべての list/type エントリが削除されます。

## 戻り値

Unit: 戻り値はありません。呼び出しを変数に割り当てたり、TRUE/1 に対してテストしたりしないでください。定義の状態は、UO.InfoFindList() によって推論できます。検索自体は、UO.FindList() を介して個別に起動されます。

## 動作

- 定義は、指定されたスクリプト状態 runtime にあります。独立した他の runtime には独自のセットがあります。 IDE ウィンドウを閉じても、これらのルールはクリアされません。これは設定ファイルやグローバル ゲーム オブジェクトのリストではありません。
- AddFindList はエントリを最後に追加します。繰り返しは削除されません。セットを再プロビジョニングするには、まず ClearFindList("name") を呼び出します。定義を変更しても、受信済みの FindItem/FindCount/GetFoundItems はクリアされません。
- レコードにはテキスト フィールドが保存されます。数値リテラル 0x0EED は "3821" として保存され、文字列 "0x0EED" は "0x0EED" として保存されます。検索では両方のオプションが数値に変換され、DeleteFindList は保存されたテキストを正確に比較します。追加時も削除時も同じフォームを使用してください。
- FindList の不明な名前は空の登録セットではありません。エンジンはそれを数値型のリストとして解析しようとします。数値以外の名前を使用すると、変換エラーが発生します。最後のエントリを削除した後、その名前を検索する前に新しいセットを作成してください。
- DeleteFindList(list,type,-1) は、2 パラメーターのレコード AddFindList(list,type) を削除しません。これには 3 番目のフィールドがありません。一致した重複はすべて削除されます。一致が存在しない場合は何も変わりません。

### 内部関数: 実行シーケンス

このエンジンの実装については以下で説明します。内部メソッド名は追加の BASIC コマンドではありません。

#### 1. ExecuteLegacyManualAlias

ブランチ deletefindlist は、グループ AddFindList の RemoveAll を呼び出します。

最後の検索結果には影響しません。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. LegacyListEntryMatches

保存されたエントリを | で分割します。渡された引数と同じ数の最初のフィールドを比較します。

大文字と小文字を区別しない文字列比較。数値表現は正規化されません。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `LegacyListEntryMatches`.

ルールは削除されますが、オブジェクトは見つかりません。アイテムを移動するには別の呼び出しが必要です。


## 使用例

### 同じ種類の色をすべて消去します

```vb
SUB Main()
    UO.ClearFindList("loot")
    UO.AddFindList("loot", 0x0EED, -1)
    UO.AddFindList("loot", 0x0EED, 0x0044)
    UO.AddFindList("loot", 0x0F7A)
    UO.DeleteFindList("loot", 0x0EED)
    # loot は 0x0F7A のままです。名前による検索は引き続き有効です。
    VAR found = UO.FindList("loot", "backpack")
    IF found <> "" THEN
        UO.AddObject("remaining_supply", found)
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 2 つの引数により、両方のゴールド エントリ (hue および hue 0x0044) が削除されます。

### hue を 1 つだけ削除します

```vb
SUB Main()
    UO.ClearFindList("colors")
    UO.AddFindList("colors", 0x0EED, 0)
    UO.AddFindList("colors", 0x0EED, 0x0044)
    # ルール hue 0x0044 のみを削除し、ルール hue 0 は残します。
    UO.DeleteFindList("colors", 0x0EED, 0x0044)
    UO.InfoFindList()
END SUB
```

**パラメーターと実行の説明:**

- 3 つの引数: colors、graphic ゴールド、特定の hue。残るはhue 0のみ。他のセットでは、そのような graphic は削除されません。

### セット全体を削除して代替セットを作成する

```vb
SUB Main()
    UO.AddFindList("old", 0x0190)
    UO.AddFindList("old", 0x0191)
    UO.DeleteFindList("OLD")
    # FindList("old") とはもう呼ばれません。これはすでに不明な名前です。
    UO.AddFindList("new_watch", 0x0190, -1)
    UO.AddFindList("new_watch", 0x0191, -1)
    UO.InfoFindList()
END SUB
```

**パラメーターと実行の説明:**

- 1 つの引数により、すべての old エントリが削除されます。ルールが "0x0190" 行で指定されている場合は、同じ行でルールを削除するか、名前でセットを削除します。

---

[ru](API-UO-DeleteFindList) · [en](API-UO-DeleteFindList-en) · [uk](API-UO-DeleteFindList-uk) · [de](API-UO-DeleteFindList-de) · [fr](API-UO-DeleteFindList-fr) · [it](API-UO-DeleteFindList-it) · [es](API-UO-DeleteFindList-es) · [zh-tw](API-UO-DeleteFindList-zh-tw) · [ja](API-UO-DeleteFindList-ja) · [ko](API-UO-DeleteFindList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
