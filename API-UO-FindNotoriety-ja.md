# UO.FindNotoriety

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

別の mobile、1 つの body/type、および許可された notoriety を探します。正しい態度を備えた特定の種類のキャラクターが必要な場合に適しています。高度な形状を使用すると、半径、高さ、hue を制限できます。これは単なるオブジェクトの選択であり、攻撃ではありません。

## 正確な構文

```text
UO.FindNotoriety(type:Any, notoriety:Any) -> Any
UO.FindNotoriety(type:Any, notoriety:Any, distance:Any) -> Any
UO.FindNotoriety(type:Any, notoriety:Any, distance:Any, nearest:Any) -> Any
UO.FindNotoriety(type:Any, notoriety:Any, distance:Any, nearest:Any, maxZ:Any) -> Any
UO.FindNotoriety(type:Any, notoriety:Any, distance:Any, nearest:Any, maxZ:Any, color:Any) -> Any
UO.FindNotoriety(type:Any, notoriety:Any, distance:Any, nearest:Any, maxZ:Any, color:Any, container:Any) -> Any
```

## パラメーター

- `type` — 1 つの数値本体 graphic または hex 文字列。着用アイテムの serial、type ではなく、配列でもありません。 0x0190 (400) - 人間の男性、0x0191 (401) - 人間の女性。これらは異なる精度のフィルターです。 2 つの body には個別の呼び出し、またはマスク付きの GetMobiles が必要です。 -1 または 0xFFFF - 任意のボディ。
- `notoriety` — サーバーから受信したキャラクター関係ステータス: 0 - 不明、1 - Innocent、2 - Ally、3 - Gray、4 - Criminal、5 - Enemy、6 - Murderer、7～Invulnerable。数字は 1 つのステータスを意味します。 "5|6" または数値の配列 - 上記のいずれか。服の色やクラスではありません。負の数 (通常は -1)、0xFFFF、"any"、空の文字列、または空の配列は、このフィルターを個別に無効にします。有効な数値のない無効な文字列は誰も見つかりません。ステータスの順序によって優先度が設定されるわけではありません。 5 フィルターは Enemy を選択しますが、NPC/モンスターは自動的には選択されません。実際の値はサーバーによって異なります。複数の値は、OR (数値 5、文字列 "5|6"、または数値/数値文字列のフラット配列) として結合されます。フラット配列と個々の引数を混在させることができます。値の順序に優先順位はありません。数値以外のトークンは除外されます。完全に間違ったマスクでは何も検出されません。ネストされた配列は数値ではないため、無効な要素として無視されます。多次元マスクはサポートされていません。 2 つの引数を持つ数値形式の特徴: 負のコードのみがフィルターを無効にし、数値 0xFFFF はリテラル コードとみなされ、通常は誰も見つかりません。
- `distance` — セル内の水平半径: 5 では、距離 0..5 が許可されます。距離は max(abs(dx),abs(dy)) なので、隣接する対角線も 1 になります。デフォルトまたは数値が負の場合、無制限の検索ではなく UO.FindDistance() が使用されます。 0 は同じセル X/Y を残します。ルートの長さではありません。障害物と床はこのパラメータではチェックされません。
- `nearest` — FALSE/0 のデフォルト: 世界のリスト順で最初に一致します。最も近いまたは小さい ID が保証されるわけではありません。 TRUE/1: 等しい場合、より小さい serial に最も近い。
- `maxZ` — 最大 abs (Z ターゲット - キャラクターの Z) を含めた値 (Z ワールド単位)。これはフロアやセルの数 X/Y ではありません。 maxZ=4 と Z プレーヤー 10 は、Z が 6..14 をターゲットにすることを許可します。 0 はまったく同じ高さが必要です。デフォルトでは、負の数の場合、UO.FindVertical() が使用されます。階段上では、Z に相当するターゲットを排除できます。 Z の小さな違いであっても、床へのアクセスのしやすさを証明するものではありません。
- `color` — mobile 自体の Hue: Integer または数値/hex 文字列。負の数 (デフォルトでは -1) および 0xFFFF - 任意の hue。 0 は正確には hue 0 であり、値ではありません。 notoriety ストリップの色や衣服の色合いではありません。このパラメータは、着用されているアイテムの色をチェックしません。
- `container` — デフォルトでは存在しません: 世界。指定すると、ground/"ground"/UO.Ground()、数値 0/1、および -1/"my" は、この特定のコマンドで互換性のあるワールド指定として受け入れられます。明示的な serial コンテナーまたは "backpack" は 0 を返します。コンテナー内には mobiles がありません。物事の検索を追加しません。

## 戻り値

適切なものがない場合は、選択した mobile または 0 の Integer ～ serial。これは、graphic/type、見つかったオブジェクトの数、または TRUE/FALSE ではなく、ID です。found = TRUE ではなく、IF found <> 0 THEN を使用します。 ID が見つかると、UO.AddObject、UO.Attack、または UO.Follow に渡すことができますが、各ゲーム アクションは個別に呼び出されます。

## 動作

- 検索では、クライアントによって既にダウンロードされている mobiles のみが読み取られます。破壊されたレコードと Ignore は除外されます。呼び出し自体は、target を開いたり、攻撃したり、ターゲットに到達したり、サーバーにリモート オブジェクトを要求したりすることはありません。
- 距離は幾何学的な max(abs(dx),abs(dy)) であり、ルートの長さではありません。近接しているからといって、壁がないことや、別のフロアにアクセスできることは保証されません。返品時に状態が変わる場合がございます。
- ライフ、ステルス、視線は自動的にチェックされません。重要な場合は、GetMobiles を aliveOnly/visibleOnly または独自のチェックとともに使用してください。サーバーの Enemy ステータスは、NPC の対象にはなりません。
- 引数は 2 から 7 まで。 maxZ を転送するには、以前の distance および nearest を指定する必要があります。このコマンドで複数の notoriety を使用する場合は、2 番目の引数で単一の "5|6" マスクまたはフラット配列を使用します。 3 番目の引数は distance であり、2 番目のステータスではありません。
- 形式の重要な違い: 2 つの NUMERIC 引数 notoriety は bridge.FindNotoriety を呼び出し、古い FindItem/FindCount/GetFoundItems をリセットし、すべての一致を記録します。 2 つの STRING/ARAY 引数、および 3..7 引数を持つフォームは、以前の Find* フィールドを保持して、ID のみを返します。拡張クエリの結果として FindCount を読み取らないでください。
- すべてのフォームでは self と Ignore を除外し、制限 Z を使用します。ライブ/可視フィルターがあり、視線がありません。一致しない場合は、0 が返されます。 type/distance/maxZ/colorが読めない場合は変換エラーとなります。

### 内部関数: 実行シーケンス

このエンジンの実装については以下で説明します。内部メソッド名は追加の BASIC コマンドではありません。

#### 1. RegisterCompactSearchApi

引数とパラメータ名の正確な数を記録します。

オプションは、同様の名前を持つ別のコマンドのオプションにはなりません。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `RegisterCompactSearchApi`.

#### 2. CompactFindNotoriety

リクエストマスクと制約を準備します。

最初に一致した serial または Integer 0 を返します。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CompactFindNotoriety`.

#### 3. ParseIntMask

スカラーとフラット マスク要素を整数のセットに変換します。

完全に間違ったマスクは不一致マーカーを受け取ります。ネストされた配列は 0 にはなりません。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ParseIntMask`.

#### 4. FindNotoriety

2 つの数値引数の場合、notoriety は Find* をリセットし、一致するすべての mobiles を登録します。

最初に見つかった ID を返します。 FindDistance と FindVertical を考慮します。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `FindNotoriety`.

#### 5. FindFilteredMobileSerial

notoriety 文字列/配列または拡張形式は、FilterMobiles とオプションの照合順序を使用します。

全体的な Find* の結果を変更せずに、ID/0 を返します。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `FindFilteredMobileSerial`.

この例では、既成のプロシージャと完全なユーザー定義関数を示します。内部 C# メソッドは、BASIC とは別に呼び出されません。


## 使用例

### 評判の男性と女性を数える Enemy

```vb
SUB Main()
    # 数値 notoriety=5: 呼び出しごとに Find* が補充されます。
    VAR man = UO.FindNotoriety(0x0190, 5)
    VAR menCount = UO.FindCount()
    # 2 回目の検索の前に最初の数量を保存します。
    VAR woman = UO.FindNotoriety(0x0191, 5)
    VAR womenCount = UO.FindCount()
    UO.Print("Male humans: " + CStr(menCount))
    UO.Print("Female humans: " + CStr(womenCount))
    UO.Print("Total humans: " + CStr(menCount + womenCount))
END SUB
```

**パラメーターと実行の説明:**

- 0x0190 (400) は男性の人体、0x0191 (401) は女性の人体です。 5 - Enemy。各通話には 1 つの body が応答します。文字列 0x0190|0x0191 は、この位置ではサポートされていません。現行のFindDistance/FindVerticalを使用します。
- 2 回目の呼び出し以降、FindItem/FindCount/GetFoundItems は女性の身体のみを指します。最初の数量は menCount に格納されます。返された man/woman - 数量ではなく、最初の serial または 0。このようなボディを持つ NPC も結果に含めることができます。これら 2 つの body には、ゴーストやその他の種族は含まれません。

### 2 つの高さ制限ステータスのうち近い方

```vb
SUB Main()
    # 任意の body; Enemy/Murderer;半径12;最も近い; |dZ|<=4。
    VAR found = UO.FindNotoriety(-1, "5|6", 12, TRUE, 4, -1, ground)
    IF found <> 0 THEN
        UO.AddObject("near_enemy", found)
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 最初のパラメータの -1 は任意の本体です。 6 番目の -1 - 任意の hue。 ground - 平和。 FindCount はこのフォームの後は更新されていません。 foundを使用してください。

### 2 番目のパラメータのステータスの配列

```vb
SUB Main()
    DIM allowed[1]
    allowed[0] = 5
    allowed[1] = 6
    VAR found = UO.FindNotoriety(0x0191, allowed)
    # このオプションは ID を返しますが、汎用セット Find* を置き換えるものではありません。
    IF found <> 0 THEN
        UO.AddObject("allowed_mobile", found)
        UO.Print("Selected ID: " + CStr(found))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 配列には 2 つのコードが含まれています。末尾の引数が欠落している場合は、現在の半径/Z、nearest=FALSE、および任意の hue を意味します。これはエントリ UO.FindNotoriety(type,5,6) ではありません。そこでの 6 が半径になります。

---

[ru](API-UO-FindNotoriety) · [en](API-UO-FindNotoriety-en) · [uk](API-UO-FindNotoriety-uk) · [de](API-UO-FindNotoriety-de) · [fr](API-UO-FindNotoriety-fr) · [it](API-UO-FindNotoriety-it) · [es](API-UO-FindNotoriety-es) · [zh-tw](API-UO-FindNotoriety-zh-tw) · [ja](API-UO-FindNotoriety-ja) · [ko](API-UO-FindNotoriety-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
