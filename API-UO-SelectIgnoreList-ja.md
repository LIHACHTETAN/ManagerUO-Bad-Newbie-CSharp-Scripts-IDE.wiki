# UO.SelectIgnoreList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

アクティブな名前付き検索フィルターを切り替えます。保存されたルールを削除せずに、マイニング、ソート、ターゲティングの間で例外セットを変更すると便利です。このコマンドは検索自体を実行しません。

## 正確な構文

```text
UO.SelectIgnoreList(list:Any) -> Unit
```

## パラメーター

- `list` — 空ではない任意の名前 (例: "loot_skip")。名前では大文字と小文字は区別されません。これはアイテムの名前、コンテナの serial、FindList の名前ではありません。ここでは空の文字列も使用できます。 "": 名前付きルールを無効にします。

## 戻り値

Unit - 値なし。 VAR result = を指定せず、=True をチェックせずに別の行として使用します。このコマンドはローカル フィルターを変更します。アイテムの数を返さず、サーバーに何も送信しません。

## 動作

- 存在しない名前を指定すると、空のフィルターが選択されます。この名前の故 AddIgnoreList が次の検索で活動を開始します。通常の Ignore(serial) は、選択に関係なく動作し続けます。
- 名前付きリストにはルール graphic/type + hue が含まれ、通常のリスト Ignore には特定の serial が含まれます。これらは異なるフィルタです。検索でサポートされている場合は結合されます。オブジェクトは引き続き表示され、UseObject/MoveItem から直接アクセスできます。これはHideではなく、行為の禁止でもありません。
- リスト名では大文字と小文字が区別されません。エッジスペースが削除されます。 1 つの名前付きリストがアクティブで、最初は default です。 AddIgnoreList は自動的に選択しません。 SelectIgnoreList("") は、指定されたフィルターのみを無効にします。
- このルールは、追加後にアップロードされたアイテムを含む、新しい検索に適用されます。すでに受信した配列と前の結果 FindCount は、新たな検索が行われるまで再計算されません。すべてを除外する場合を除き、ルール -1、-1 を持つリストを選択しないでください。
- フィルターでは、FindType/FindTypeEx/FindTypesArrayEx、FindList、FindAtCoord、FindNotoriety、Count/CountEx、および拡張選択 GetMobiles、GetWorldItems、UseType、WaitTarget、 Attack/AttackNearest/FindMan。 includeIgnored=True が指定されている場合、serial と type/hue の両方がバイパスされます。引数のない完全な列挙型 GetContent/GetEquipment、GetWorldItems()、および口頭の FindMobile(human,near,...) では、これらのルールは使用されません。
- GetIgnoreList は、明示的に追加された serial のみを返します。名前付きリストの行はこの配列には含まれません。 IgnoreReset は serial フィルター全体をクリアし、IgnoreOff(serial) は 1 つの serial 例外をクリアします。名前付きルールは保持されます。引数なしの ClearIgnoreList() は両方のビューをクリアします。
- この状態は、クライアント プロファイル スクリプトの一般的な状態に属します。この変更は、この状態の他のスクリプトに影響します。設定は保存されたスナップショットに含まれます。ルールを変更した後、別のスクリプトは以前に取得したスナップショットを使用して検索を実行できます。次の検索では更新が表示されます。
- 通常のクライアント host では、この状態データは manager.GetPersistentState から取得し、同じ世界・プロファイルのスクリプト、チャット、マクロで共有します。単一スクリプト専用ではありません。別プロセスや明示的に独立した InjectionRuntimeState は別状態です。プロファイルの読み込み・消去で置き換わり、保存した serial は現在の世界で確認が必要です。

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

### ソートモードを切り替える

```vb
# ソートモードを切り替える
#
# アクティブな名前付き検索フィルターを切り替えます。プロダクション間で例外のセットを変更すると便利です。
# 保存されたルールを削除せずにターゲットを並べ替えて選択します。検索自体はそうではありません
# 実行します。
#
# Unit - 値なし。 VAR result = を指定せず、=True をチェックせずに別の行として使用します。
# このコマンドはローカル フィルターを変更します。項目数を返さず、何も送信しません
# サーバー。

SUB Main()
    # SORT と sort は 1 つのリストです。検索では、最初に許可されたバックパック オブジェクトが選択されます。保存名
    # 我慢できない。

    UO.AddIgnoreList("sort", 0x0EED)
    UO.SelectIgnoreList("SORT")
    VAR item = UO.FindType(-1, -1, "backpack")
    IF item <> "" THEN
        UO.AddObject("sort_candidate", item)
    END IF
END SUB
```

**パラメーターと実行の説明:**

- SORT と sort は 1 つのリストです。検索では、最初に許可されたバックパック オブジェクトが選択されます。名前を保存しても、名前は転送されません。

### ルール type を無効にし、セット自体を保存します

```vb
SUB Main()
    UO.SelectIgnoreList("")
    # serial が個別に無視されない限り、ゴールドも再び受け入れられます。
    VAR gold = UO.FindType(0x0EED, -1, "backpack")
    IF gold <> "" THEN
        UO.AddObject("gold_candidate", gold)
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 空の行は、指定されたフィルターのみを無効にします。後で復元するには、セット名を再度渡します。

### 名前を選択したらフィルターを準備します

```vb
# 名前を選択したらフィルターを準備します
#
# アクティブな名前付き検索フィルターを切り替えます。プロダクション間で例外のセットを変更すると便利です。
# 保存されたルールを削除せずにターゲットを並べ替えて選択します。検索自体はそうではありません
# 実行します。
#
# Unit - 値なし。 VAR result = を指定せず、=True をチェックせずに別の行として使用します。
# このコマンドはローカル フィルターを変更します。項目数を返さず、何も送信しません
# サーバー。

SUB Main()
    # ルールを追加する前は、later は空です。追加後、金のスタックは次のスタックを通過しません
    # たとえそれが登場したばかりであっても、検索してください。

    UO.SelectIgnoreList("later")
    UO.AddIgnoreList("later", 0x0EED)
    VAR item = UO.FindType(0x0EED, -1, "ground")
    IF item = "" THEN
        UO.Print("Gold is excluded by the selected rule")
    END IF
END SUB
```

**パラメーターと実行の説明:**

- ルールを追加する前は、later は空です。追加されたゴールドのスタックは、たとえ出現したばかりであっても、次の検索を通過しません。

---

[ru](API-UO-SelectIgnoreList) · [en](API-UO-SelectIgnoreList-en) · [uk](API-UO-SelectIgnoreList-uk) · [de](API-UO-SelectIgnoreList-de) · [fr](API-UO-SelectIgnoreList-fr) · [it](API-UO-SelectIgnoreList-it) · [es](API-UO-SelectIgnoreList-es) · [zh-tw](API-UO-SelectIgnoreList-zh-tw) · [ja](API-UO-SelectIgnoreList-ja) · [ko](API-UO-SelectIgnoreList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
