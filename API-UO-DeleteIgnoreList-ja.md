# UO.DeleteIgnoreList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

名前付きフィルター全体、またはそのフィルター内で選択されたルールを削除します。他の除外を維持しながら、特定の type または hue を検索に戻す必要がある場合に使用します。

## 正確な構文

```text
UO.DeleteIgnoreList(list:Any) -> Unit
UO.DeleteIgnoreList(list:Any, type:Any) -> Unit
UO.DeleteIgnoreList(list:Any, type:Any, color:Any) -> Unit
```

## パラメーター

- `list` — 空ではない任意の名前 (例: "loot_skip")。名前では大文字と小文字は区別されません。これはアイテムの名前、コンテナの serial、FindList の名前ではありません。
- `type` — Graphic/type アイテムまたは body mobile。たとえば、0x0EED は金、0x0191 は女性の人体です。数値または数値文字列 ("0x0EED"、"3821")。 -1/その他のマイナス/0xFFFF - 任意の type。 65535 より大きい値は許可されません。複数の type の場合は、複数のルールを追加します。転送されない場合は、リスト全体を削除します。 color なしで送信された場合 - この特定の type のすべてのルール。
- `color` — Hue: 0 - 未塗装のみ、0x0044 - 正確な色の例。負または 0xFFFF - 任意。 65535 より大きい値は許可されません。 Add では、デフォルトは -1 です。 1 つのルール内の Type と hue は AND 条件で接続されます。異なるルール - または。削除する場合は、正確なルール マスクを設定します。 -1 は、すべての個別の色ではなく、「任意の色」ルールを削除します。

## 戻り値

Unit - 値なし。 VAR result = を指定せず、=True をチェックせずに別の行として使用します。このコマンドはローカル フィルターを変更します。アイテムの数を返さず、サーバーに何も送信しません。

## 動作

- 数値 3821 と文字列 "0x0EED" は 1 つの type を表します。存在しないルールを削除しても何も変わりません。選択したリストの名前は、リスト自体が削除されても保持されます。それは空になります。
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

### セット全体を削除

```vb
SUB Main()
    UO.AddIgnoreList("temporary", 0x0EED)
    UO.SelectIgnoreList("temporary")
    UO.DeleteIgnoreList("temporary")
    VAR gold = UO.FindType(0x0EED, -1, "ground")
    # 現在、結果はワールドと通常の serial 例外によって異なります。
END SUB
```

**パラメーターと実行の説明:**

- temporary のみが削除されます。他のリストと Ignore(serial) は保持されます。

### 1 つの type のすべてのカラーリングを許可する

```vb
SUB Main()
    # 両方のローブ ルールは削除されましたが、ゴールド ルールは残ります。別のタイプの一般ルール -1、type ～ any が追加された場合、それ自体は削除されません。
    UO.AddIgnoreList("sort", 0x1F03, 0)
    UO.AddIgnoreList("sort", 0x1F03, 0x0044)
    UO.AddIgnoreList("sort", 0x0EED)
    UO.DeleteIgnoreList("sort", 0x1F03)
    UO.SelectIgnoreList("sort")
END SUB
```

**パラメーターと実行の説明:**

- 両方のローブ ルールは削除されましたが、ゴールド ルールは残ります。別のタイプの一般ルール -1、type ～ any が追加された場合、それ自体は削除されません。

### 正確な色のルールのみを削除します

```vb
SUB Main()
    # 68 = 0x0044: 数字の形式は同じです。染色されていないローブは引き続き除外されます。この type に hue=-1 を含むルールがある場合、引き続き色 68 が除外されます。
    UO.AddIgnoreList("robes", 0x1F03, 0)
    UO.AddIgnoreList("robes", 0x1F03, 0x0044)
    UO.DeleteIgnoreList("robes", "0x1F03", 68)
    UO.SelectIgnoreList("robes")
    VAR robe = UO.FindType(0x1F03, 0x0044, "backpack")
END SUB
```

**パラメーターと実行の説明:**

- 68 = 0x0044: 数字の形式は同じです。染色されていないローブは引き続き除外されます。この type に hue=-1 を含むルールがある場合、引き続き色 68 が除外されます。

---

[ru](API-UO-DeleteIgnoreList) · [en](API-UO-DeleteIgnoreList-en) · [uk](API-UO-DeleteIgnoreList-uk) · [de](API-UO-DeleteIgnoreList-de) · [fr](API-UO-DeleteIgnoreList-fr) · [it](API-UO-DeleteIgnoreList-it) · [es](API-UO-DeleteIgnoreList-es) · [zh-tw](API-UO-DeleteIgnoreList-zh-tw) · [ja](API-UO-DeleteIgnoreList-ja) · [ko](API-UO-DeleteIgnoreList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
