# UO.Attack

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

攻撃リクエストを特定の serial に送信します。ターゲットがユーザーによってすでに選択されているか、別のチームによって見つかっている場合に適しています。ここでは、服装/距離による独立した検索はありません。

## 正確な構文

```text
UO.Attack(ObjID:Any) -> Unit
UO.Attack(id:Integer) -> Unit
UO.Attack(id:String) -> Unit
```

## パラメーター

- `id` — Serial mobile: Integer、10 進数/hex 文字列、または解決可能なオブジェクト名 (たとえば、lasttarget または名前 AddObject)。 graphic/type ではなく、クラス名でもありません。必須の引数。 0 は戦いを止めるコマンドではありません。 ID のないターゲットを選択するには、検索またはゲーム内 target を使用します。
- `ObjID` — Serial mobile: Integer、10 進数/hex 文字列、または解決可能なオブジェクト名 (たとえば、lasttarget または名前 AddObject)。 graphic/type ではなく、クラス名でもありません。必須の引数。 0 は戦いを止めるコマンドではありません。 ID のないターゲットを選択するには、検索またはゲーム内 target を使用します。

## 戻り値

Unit - 値なし。 VAR result=UO.Attack(...) ではなく、UO.Attack(enemy) を別の行に記述します。通話を終了しても、ヒット、損傷、サーバーの受け入れは確認されません。

## 動作

- チャレンジ自体は、死亡、遠隔、self、味方、空の serial、またはアイテムをノックバックしません。選択したターゲットを確認します。できれば GetMobiles/FindMan から mobile をフィルタリングします。
- 標準の GameActions.Attack が使用されます。EnabledCriminalActionQuery による犯罪攻撃に関する質問がある可能性があります。通常動作では、LastAttack/NewTargetSystemSerial が更新され、攻撃要求パケットが送信されます。
- このコマンドは、WarMode を個別にオンにしたり、マウスをダブルクリックしたり、ルートをプロットしたり、反復攻撃のサイクルを開始したりすることはありません。戦闘モードとその後の戦闘の処理はサーバーによって異なります。
- オブジェクト名が不明な文字列の場合、解決エラーが発生する可能性があります。 Exists をテストすると、オブジェクトの存在は証明されますが、それが mobile であることは証明されません。 GetMobiles は正確に mobiles を生成します。

### 内部関数: 実行シーケンス

このエンジンの実装については以下で説明します。内部メソッド名は追加の BASIC コマンドではありません。

#### 1. Attack

文字列形式は名前を serial に解決します。数値は ID をクライアントに送信します。

戻り値はありません。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `Attack`.

#### 2. Attack

ゲーム スレッドで GameActions.Attack を呼び出します。

標準的な犯罪確認と要請の提出が適用されます。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Attack`.

ユーザーの照準、分類、および機器の選択は、このコマンドの一部ではありません。


## 使用例

### 確認後、最後に選択した生きているターゲットを攻撃します

```vb
SUB Main()
    VAR selected = UO.LastTarget()
    # LastTarget returns an Integer, matching the IDs in the array below.
    # notoriety によって解決された、生きている可視 mobiles の中からこの ID を探しています。
    VAR allowed = UO.GetMobiles(10, "5|6", -1, 8, false, false, true, true)
    VAR i = 0
    WHILE i < GetArrayLength(allowed)
        IF allowed[i] = selected THEN
            UO.Attack(selected)
            RETURN
        END IF
        i += 1
    WEND
    UO.Print("Selected target does not pass the filters")
END SUB
```

**パラメーターと実行の説明:**

- lasttarget はアイテムまたはフレンドリーなキャラクターです。リスト allowed ではこれらのケースは除外されます。 Attack は最大 1 回呼び出されます。

### まずEnemyを見つけて、次に利用可能な高さで攻撃します

```vb
SUB Main()
    # FindMan: ステータス = 5、半径 = 6、nearest=true、maxZ=4、任意の body/hue。
    VAR enemy = UO.FindMan(5, 6, true, 4, -1, -1, false)
    IF enemy = 0 THEN
        RETURN
    END IF
    IF UO.IsDead(enemy) = 0 THEN
        UO.AddObject("enemy", enemy)
        UO.Attack(enemy)
    END IF
END SUB
```

**パラメーターと実行の説明:**

- FindMan は serial を返し、攻撃しません。 FindMan には aliveOnly がないため、IsDead チェックは別途追加されました。

### 個別のジオメトリ チェックによる最も近いターゲット

```vb
SUB Main()
    VAR targets = UO.GetMobiles(8, 5, -1, 10, true, false, true, true)
    VAR i = 0
    WHILE i < GetArrayLength(targets)
        VAR enemy = targets[i]
        # 7 つの引数すべて CheckLOS: from、to、カード番号。
        IF UO.CheckLOS(UO.GetX(self), UO.GetY(self), UO.GetZ(self), UO.GetX(enemy), UO.GetY(enemy), UO.GetZ(enemy), UO.WorldNum()) THEN
            UO.Attack(enemy)
            RETURN
        END IF
        i += 1
    WEND
END SUB
```

**パラメーターと実行の説明:**

- GetMobiles はすでに nearest=true によって注文されています。最初のターゲットの前に壁がある場合は、次のターゲットがチェックされます。 visibleOnly の存在自体が CheckLOS に置き換わるわけではありません。サーバーの検証は異なる場合があります。

---

[ru](API-UO-Attack) · [en](API-UO-Attack-en) · [uk](API-UO-Attack-uk) · [de](API-UO-Attack-de) · [fr](API-UO-Attack-fr) · [it](API-UO-Attack-it) · [es](API-UO-Attack-es) · [zh-tw](API-UO-Attack-zh-tw) · [ja](API-UO-Attack-ja) · [ko](API-UO-Attack-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
