# UO.AddIgnoreList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

検索時にスキップする必要があるものの名前付きセットを準備します。たとえば、金を選択しない、または特定の色のものを選択しないでください。このルールは type と hue によって設定されるため、後で出現したオブジェクトを含むすべての適切なオブジェクトに適用されます。セットアップ後、SelectIgnoreList 経由のダイヤルを有効にします。

## 正確な構文

```text
UO.AddIgnoreList(list:Any, type:Any) -> Unit
UO.AddIgnoreList(list:Any, type:Any, color:Any) -> Unit
```

## パラメーター

- `list` — 空ではない任意の名前 (例: "loot_skip")。名前では大文字と小文字は区別されません。これはアイテムの名前、コンテナの serial、FindList の名前ではありません。
- `type` — Graphic/type アイテムまたは body mobile。たとえば、0x0EED は金、0x0191 は女性の人体です。数値または数値文字列 ("0x0EED"、"3821")。 -1/その他のマイナス/0xFFFF - 任意の type。 65535 より大きい値は許可されません。複数の type の場合は、複数のルールを追加します。
- `color` — Hue: 0 - 未塗装のみ、0x0044 - 正確な色の例。負または 0xFFFF - 任意。 65535 より大きい値は許可されません。 Add では、デフォルトは -1 です。 1 つのルール内の Type と hue は AND 条件で接続されます。異なるルール - または。

## 戻り値

Unit - 値なし。 VAR result = を指定せず、=True をチェックせずに別の行として使用します。このコマンドはローカル フィルターを変更します。アイテムの数を返さず、サーバーに何も送信しません。

## 動作

- 現在選択されているリストに関係なく、FIRST 引数で指定されたリストに追加します。数値的に同一のペアが繰り返される場合、重複することはありません。
- 名前付きリストにはルール graphic/type + hue が含まれ、通常のリスト Ignore には特定の serial が含まれます。これらは異なるフィルタです。検索でサポートされている場合は結合されます。オブジェクトは引き続き表示され、UseObject/MoveItem から直接アクセスできます。これはHideではなく、行為の禁止でもありません。
- リスト名では大文字と小文字が区別されません。エッジスペースが削除されます。 1 つの名前付きリストがアクティブで、最初は default です。 AddIgnoreList は自動的に選択しません。 SelectIgnoreList("") は、指定されたフィルターのみを無効にします。
- このルールは、追加後にアップロードされたアイテムを含む、新しい検索に適用されます。すでに受信した配列と前の結果 FindCount は、新たな検索が行われるまで再計算されません。すべてを除外する場合を除き、ルール -1、-1 を持つリストを選択しないでください。
- フィルターでは、FindType/FindTypeEx/FindTypesArrayEx、FindList、FindAtCoord、FindNotoriety、Count/CountEx、および拡張選択 GetMobiles、GetWorldItems、UseType、WaitTarget、 Attack/AttackNearest/FindMan。 includeIgnored=True が指定されている場合、serial と type/hue の両方がバイパスされます。引数のない完全な列挙型 GetContent/GetEquipment、GetWorldItems()、および口頭の FindMobile(human,near,...) では、これらのルールは使用されません。
- GetIgnoreList は、明示的に追加された serial のみを返します。名前付きリストの行はこの配列には含まれません。 IgnoreReset は serial フィルター全体をクリアし、IgnoreOff(serial) は 1 つの serial 例外をクリアします。名前付きルールは保持されます。引数なしの ClearIgnoreList() は両方のビューをクリアします。
- この状態は、クライアント プロファイル スクリプトの一般的な状態に属します。この変更は、この状態の他のスクリプトに影響します。設定は保存されたスナップショットに含まれます。ルールを変更した後、別のスクリプトは以前に取得したスナップショットを使用して検索を実行できます。次の検索では更新が表示されます。

### 内部関数: 実行シーケンス

このエンジンの実装については以下で説明します。内部メソッド名は追加の BASIC コマンドではありません。

#### 1. ExecuteLegacyManualAlias

リスト名と数値引数を解析します。 Add/Remove/Clearを呼び出すか、SelectedIgnoreListを変更します。

Unit: 値がありません。サーバーにクエリを実行したり、アイテムを移動したりしません。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. FilterFor

検索は、選択されたリストの不変のスナップショットを 1 回取得します。

serial セットは、新しい項目がロードされても拡張されません。名前を空にすると、名前付きフィルターが無効になります。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/State/NamedIgnoreLists.cs`; функция `FilterFor`.

#### 3. Matches

正確な type/hue と type/hue のマスクをチェックします。

数値ペアは、各オブジェクトの文字列を解析せずにチェックされます。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/State/NamedIgnoreLists.cs`; функция `Matches`.

#### 4. FindType

選択したリストのルールを serial フィルターおよびその他の検索条件と組み合わせます。

除外されたオブジェクトは、新しい結果/カウンターには含まれません。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `FindType`.

#### 5. FindList

同じ名前のフィルターのスナップショットを、選択した FindList の行に適用します。

includeIgnored モードは、名前付きルールと serial 例外の両方をバイパスします。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `FindList`.

この例では、リストの構成とリストの組み込みおよび検索を分離しています。リストの名前は任意です。 0x0EED はゴールドの graphic であり、別のスタックの ID ではありません。


## 使用例

### 地面を探索するときにすべてのゴールドスタックをスキップします

```vb
SUB Main()
    UO.AddIgnoreList("loot_skip", 0x0EED)
    UO.SelectIgnoreList("loot_skip")
    # 私たちは特定のゴールドではなく、残りの type を探しています。
    VAR item = UO.FindType(-1, -1, "ground")
    IF item = "" THEN
        UO.Print("No unignored ground object found")
        RETURN
    END IF
    UO.AddObject("next_loot", item)
END SUB
```

**パラメーターと実行の説明:**

- loot_skip はセットの名前です。省略された color は、任意の hue を意味します。 FindType は、hex (文字列 ID または空の文字列) を返します。ここでは、結果は next_loot の下に保存され、項目は移動されません。土地を探すとmobileも見つかります。

### ローブの一色のみを除外する

```vb
SUB Main()
    # 0x1F03 - graphic ローブ; 0x0044 は保護された色の例です。 Robu 別の hue 検索が可能になります。これは、フィルタリング検索による選択からの保護であり、よく知られている ID を介した直接 MoveItem からの保護ではありません。
    UO.AddIgnoreList("keep_colored", 0x1F03, 0x0044)
    UO.SelectIgnoreList("keep_colored")
    VAR robe = UO.FindType(0x1F03, -1, "backpack")
    IF robe <> "" THEN
        UO.AddObject("candidate_robe", robe)
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 0x1F03 - graphic ローブ; 0x0044 は保護された色の例です。 Robu 別の hue 検索が可能になります。これは、フィルタリング検索による選択からの保護であり、よく知られている ID を介した直接 MoveItem からの保護ではありません。

### 2 つの独立したセットを作成し、1 つを含めます

```vb
SUB Main()
    UO.AddIgnoreList("skip_gold", 0x0EED)
    UO.AddIgnoreList("skip_robes", 0x1F03)
    UO.SelectIgnoreList("skip_gold")
    # 今のところ、金のみが除外されています。これは 2 つのリストの結合ではありません。
    UO.SelectIgnoreList("skip_robes")
    # ローブは除外されました。ゴールドフィルターはもうアクティブではありません。
END SUB
```

**パラメーターと実行の説明:**

- ルールは両方のリストに保存されます。ゴールドとローブの両方を同時に除外するには、両方の type を 1 つのリストに追加します。

---

[ru](API-UO-AddIgnoreList) · [en](API-UO-AddIgnoreList-en) · [uk](API-UO-AddIgnoreList-uk) · [de](API-UO-AddIgnoreList-de) · [fr](API-UO-AddIgnoreList-fr) · [it](API-UO-AddIgnoreList-it) · [es](API-UO-AddIgnoreList-es) · [zh-tw](API-UO-AddIgnoreList-zh-tw) · [ja](API-UO-AddIgnoreList-ja) · [ko](API-UO-AddIgnoreList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
