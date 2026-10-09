# UO.AddType

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

オブジェクトまたはボディのグラフィック タイプのフレンドリ名 mobile を格納します。たとえば、UO.AddType("bandage", 0x0E21) の後で、各行で数値 type を繰り返さなくても、名前 "bandage" を通じて包帯を検索または使用できます。これは名前→Graphicのマッピング設定であり、項目を作成したり、特定のIDを記憶したりするものではありません。

## 正確な構文

```text
UO.AddType(name:Any) -> Unit
UO.AddType(name:Any, type:Any) -> Unit
```

## パラメーター

- `name` — 引用符で囲まれた必須の文字列はタイプ名です。エッジ スペースは削除されます。大文字と小文字は重要ではありません。"Bandage" と "bandage" は 1 つのエントリです。空の文字列、数値名、単語 any、文字 |および制御文字は禁止されています。これはパラメータ値であり、新しい変数や UO コマンドではありません。後続の呼び出しにも引用符が必要です。
- `type` — オプションの Integer 0..65535: Graphic/type、たとえば、0x0E21 または 3617。 10 進数/16 進数の文字列、またはすでに保存されている型の名前を使用できます。後者は現在の番号をコピーしますが、名前間の接続は作成されません。 0x40001001 形式の ID、負の数、分数、不明な名前は受け入れられません。引数がない場合は、選択カーソルが表示されます。コンテナ内を含むロードされた項目をクリックするか、mobile をクリックします。選択したオブジェクトの Graphic が保存されます。地面や静止タイルには適しません。

## 戻り値

Unit - 戻り値はありません。 VAR result = および True/1 との比較をせずに、別の行に記述します。このコマンドは、選択された type、serial、または成功フラグを返しません。マウスでキャンセルすると、古いエントリが保持されます。以前に名前がなかった場合は、未定義のままになります。スクリプトの次の行は通常のキャンセルの後に実行されるため、ユーザーが確実に新しい項目を選択したと仮定してアクションを自動的にトリガーしないでください。

## 動作

- AddType(name, type) の形式は、カーソルやネットワーク アクションを使用せずに、番号を即座に保存します。同じ名前の繰り返しにより、そのタイプが置き換えられます。値が間違っていても、前のエントリは破壊されません。フォーム AddType(name) が選択されるのを待っています。 Esc、カーソルを別のアクションに置き換えるか、不適切なターゲットを使用すると、エントリは変更されないままになります。スクリプトを強制的に停止すると、待機が中断され、それに属するカーソルのみが解放されます。
- タイプ名は AddObject とは別に保持されます。同じ単語で FindType の type と UseObject の serial を表すことができます。 AddType("supply", 0x0E21) は、それだけでは UseObject("supply") を有効にしません。特定のアイテムには、AddObject/GetSerial を使用します。項目ファミリー - AddType およびパラメータ type の場合。
- 名前は、FindType (すべての形式)、FindTypeEx、FindTypesArrayEx、FindList、FindNotoriety、GetWorldItems、UseType、UseFromGround、Count、CountGround、CountEx のパラメーター type で解決されます。 EquipT、WaitTargetType、WaitTargetGround、WaitTargetObjectType。 GetMobiles/FindAnyType/WaitTarget タイプのマスクでは、 | を使用して名前を組み合わせることができます。または配列。 notoriety ルールは別個のままです。単語 human/near およびその他の FindMobile フィルターはオーバーライドされません。
- グラフィック オプション MassMove、MassPriceMove、AllPrice、MoveItems、AddIgnoreList/DeleteIgnoreList、SetBadObject、WaitTargetTile、フル Target、GetStaticArt、Morph もサポートされています。これは数値引数の代替ではありません: 数量、価格、色、レイヤー、座標、距離、serial および Basic GetType はこのテーブルを読み取りません。検索コマンドの Wildcard -1 および 0xFFFF は、それぞれ独自の意味を保持します。 AddTypeは検索条件を変更しません。
- Graphic のみが保存され、色、数量、コンテナ、アイテム名、レイヤー、プロパティは保存されません。同じ種類の色違いの 2 つのアイテムを検索するには、別の color が必要です。このエントリは、アイテムが現在存在すること、利用可能であること、またはサーバーがアクションを許可することを確認するものではありません。
- クライアントでは、テーブルはこのプロファイルの現在の状態 Basic を参照し、プロファイルの通常の保存に含まれます。新しいクリーンなプロファイルには、他の人の名前は含まれません。名前は、この状態を使用するスクリプトで使用できます。辞書は、同時読み取りおよび書き込み中に保護されます。番号付きの古いエントリ AddType を修正すると、自動的に転送されます。古い名前のみのエントリには選択した type が含まれていなかったため、復元できません。

### 内部関数: 実行シーケンス

このエンジンの実装については以下で説明します。内部メソッド名は追加の BASIC コマンドではありません。

#### 1. ExecuteLegacyManualAlias

AddType の 1 つまたは 2 つの位置を正確に処理し、それらを AddType に転送します。

コマンドは Unit を返します。未使用の行を共通リストに追加しなくなりました。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. AddType

文字列 name をチェックします。 2 番目の形式では、番号/既製の名前を使用できます。最初のものは IApiTypeSelectionBridge.SelectType を要求します。

正しい値または選択を行った後でのみエントリを保存します。キャンセルしても以前の Graphic は消去されません。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `AddType`.

#### 3. SelectType

リクエストに属するカーソルで SelectObject を使用します。ゲーム ストリーム上で選択されたライブ オブジェクト Entity の Graphic を読み取ります。

nullable Integer: Graphic または選択なしを返します。これは内部結果であり、UO.AddType の結果ではありません。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `SelectType`.

#### 4. ResolveType

特定のパラメーターでは、type はまず state.Types で文字列名を検索します。それ以外の場合は、数値変換を使用します。

Graphicを返します。数値の一般的な変換、serial および Basic 関数は変更されません。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ResolveType`.

#### 5. ParseTypeMask

| を使用した文字列内に名前を含めることができます。および配列の場合は、既存のマスク解析が適用されます。

タイプ テーブルと notoriety を混合しません。不明なマスクはすべてのオブジェクトの検索にはなりません。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ParseTypeMask`.

名前はグラフィックス オプションで解決され、対応するコマンドの通常の規則が適用されます。名前を作成してもゲームのアクションは実行されません。


## 使用例

### 見つかった金の山を 1 つ拾う

```vb
SUB Main()
    # この名前は、1 つの ID だけではなく、そのようなすべてのスタックのタイプを指します。
    UO.AddType("gold_stack", 0x0EED)
    VAR item = UO.FindType("gold_stack", -1, "ground", 2)
    IF item = "" THEN
        UO.Print("No loaded gold stack within 2 tiles")
        RETURN
    END IF
    # 0 はスタック全体を意味します。検索結果は特定の serial です。
    VAR moved = UO.MoveItem(item, 0, "backpack")
    IF moved = 0 THEN
        UO.Print("Move request failed")
    END IF
END SUB
```

**パラメーターと実行の説明:**

- gold_stack - 名前; 0x0EED - Graphic ゴールド。 FindType: -1 - 任意の色、ground - 地球、2 - 検索範囲。文字列 serial または空の文字列が返されます。
- MoveItem は、見つかった serial、スタック全体の 0、および宛先として backpack を受け取ります。これは 1 つのスタックであり、半径内のすべてのスタックではありません。転送の可用性と実際の結果はサーバーによって異なります。型定義自体は何も持ちません。

### 体力が低下している場合にのみ包帯を使用してください

```vb
SUB Main()
    UO.AddType("bandage", "0x0E21")
    IF UO.Life() >= UO.MaxHP() THEN
        RETURN
    END IF
    VAR bandage = UO.FindType("bandage", -1, "backpack", -1, TRUE)
    IF bandage = "" THEN
        UO.Print("No loaded bandages in backpack")
        RETURN
    END IF
    # 最初は self の番で、次に見つけたアイテムを使用します。
    UO.WaitTargetObject("self")
    UO.UseObject(bandage)
END SUB
```

**パラメーターと実行の説明:**

- 文字列番号 0x0E21 は、Integer Graphic として保存されます。 Life/MaxHP は HP 文字を比較します。 FindType はバックパック内の任意の色を再帰的に検索します。 -1 から distance は標準の検索動作を使用します。
- selfは適用目的、FindType以降のbandageはserialとの変数です。ターゲットのキューはアイテムを使用する前に準備されます。スクリプトは使用状況を送信しますが、処理がすでに完了していることを表明しません。タイマー/処理ルールはサーバーによって異なります。

### ツールをマウスに割り当て、別の手順として適用します

```vb
SUB Main()
    # ここでの唯一の設定は、コンテナ内のツールをクリックすることです。
    # Esc は同じ割り当てを保持します。自動アクションはありません。
    UO.AddType("my_tool")
END SUB

SUB UseSavedTool()
    # my_tool を正常にセットアップした後、個別に実行します。
    VAR used = UO.UseType("my_tool", -1, "backpack")
    IF used = 0 THEN
        UO.Print("No matching loaded tool in backpack")
    END IF
END SUB
```

**パラメーターと実行の説明:**

- Main には name のみがリストされるため、カーソルが開きます。 ID や色ではなく、ツール タイプが保存されます。 UseSavedTool は、組み込みコマンドではなく、通常のスタンドアロン プロシージャ BASIC です。
- UseType は、バックパック内の任意の色の保存済みタイプのインスタンスを検索し、それを使用します。欠落している場合は、Integer serial または 0 を返します。名前が定義されていない場合、それは 0 の結果ではなく、引数エラーです。割り当て解除後、Main は UseSavedTool を呼び出しません。

---

[ru](API-UO-AddType) · [en](API-UO-AddType-en) · [uk](API-UO-AddType-uk) · [de](API-UO-AddType-de) · [fr](API-UO-AddType-fr) · [it](API-UO-AddType-it) · [es](API-UO-AddType-es) · [zh-tw](API-UO-AddType-zh-tw) · [ja](API-UO-AddType-ja) · [ko](API-UO-AddType-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
