# UO.ClearIgnoreList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

検索例外をリセットします。名前付き - type/hue 1 セットのみ。引数なし - すべての名前付きセットと、Ignore 経由で追加されたすべての serial。クリーンなルールで新しい並べ替えを開始すると便利です。

## 正確な構文

```text
UO.ClearIgnoreList() -> Unit
UO.ClearIgnoreList(list:Any) -> Unit
```

## パラメーター

- `list` — 空ではない任意の名前 (例: "loot_skip")。名前では大文字と小文字は区別されません。これはアイテムの名前、コンテナの serial、FindList の名前ではありません。オプション。これが存在しないということは、アクティブ リストだけでなく、全体的なリセットを意味します。

## 戻り値

Unit - 値なし。 VAR result = を指定せず、=True をチェックせずに別の行として使用します。このコマンドはローカル フィルターを変更します。アイテムの数を返さず、サーバーに何も送信しません。

## 動作

- ClearIgnoreList("name") は、結果として DeleteIgnoreList("name") と同等です。ここでは空の文字列は許可されません。削除せずに無効にするには、SelectIgnoreList("") を使用します。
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

### 残りを保持したまま一時セットをクリアします

```vb
SUB Main()
    # temporary は削除されましたが、keep では引き続きローブが除外されます。通常のリスト serial はクリアされません。
    UO.AddIgnoreList("temporary", 0x0EED)
    UO.AddIgnoreList("keep", 0x1F03)
    UO.ClearIgnoreList("temporary")
    UO.SelectIgnoreList("keep")
END SUB
```

**パラメーターと実行の説明:**

- temporary は削除されましたが、keep では引き続きローブが除外されます。通常のリスト serial はクリアされません。

### 以前の例外を除いて検索を開始します

```vb
SUB Main()
    # 引数を指定しないと、両方のタイプの例外がスローされます。古い変数/配列はクリアされません。新しい FindType は結果を再生成します。
    UO.ClearIgnoreList()
    VAR item = UO.FindType(0x0EED, -1, "ground")
    IF item <> "" THEN
        UO.AddObject("fresh_gold", item)
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 引数を指定しないと、両方のタイプの例外がスローされます。古い変数/配列はクリアされません。新しい FindType は結果を再生成します。

### セットの内容を置き換える

```vb
SUB Main()
    # 古い sorting ルールは、新しいルールが追加される前に削除されました。ローブはすべて金色で、0x0044 のカラーリングのみです。個別のコマンド間で、別のスクリプトが中間状態を参照する場合があります。
    UO.ClearIgnoreList("sorting")
    UO.AddIgnoreList("sorting", 0x0EED)
    UO.AddIgnoreList("sorting", 0x1F03, 0x0044)
    UO.SelectIgnoreList("sorting")
END SUB
```

**パラメーターと実行の説明:**

- 古い sorting ルールは、新しいルールが追加される前に削除されました。ローブはすべて金色で、0x0044 のカラーリングのみです。個別のコマンド間で、別のスクリプトが中間状態を参照する場合があります。

---

[ru](API-UO-ClearIgnoreList) · [en](API-UO-ClearIgnoreList-en) · [uk](API-UO-ClearIgnoreList-uk) · [de](API-UO-ClearIgnoreList-de) · [fr](API-UO-ClearIgnoreList-fr) · [it](API-UO-ClearIgnoreList-it) · [es](API-UO-ClearIgnoreList-es) · [zh-tw](API-UO-ClearIgnoreList-zh-tw) · [ja](API-UO-ClearIgnoreList-ja) · [ko](API-UO-ClearIgnoreList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
