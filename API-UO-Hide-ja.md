# UO.Hide

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

ロードされたアイテムまたは他の文字を ClassicUO 画面から削除します。干渉する物体の除去に役立ちます。コンテナ内のアイテムと取引、paperdoll とその小さな装備スロットに装備されたアイテムを操作します。

## 正確な構文

```text
UO.Hide() -> Unit
UO.Hide(serial:Any) -> Unit
```

## パラメーター

- `serial` — 数値 serial またはその hex/10 進数文字列。これはtypeではありません。名前付きオブジェクトの場合は、まず GetSerial(name) を介して数値文字列を取得します。引数を指定しないと、ローカル ターゲットが表示されます。

## 戻り値

Unit - 戻り値はありません。結果を serial、graphic/type、数量、または true/false として割り当てることはできません。情報はスクリプトに返されるのではなく、インターフェイス/ログに出力されます。

## 動作

- Hide() はローカルサイトを開き、すぐに制御をスクリプトに返します。 paperdoll 上のアイテム、開いているコンテナ内のアイテム、またはワールド内のオブジェクトをクリックします。 Escape は選択をキャンセルします。
- Hide(serial) は、読み込まれた既知のオブジェクトに対して即座に動作します。 graphic/type ではなく、特定のスタック/アイテムの serial を渡します。選択したスタックは、Amount に関係なく完全に非表示になります。
- アイテムはコンテナー内に残ります。数量、所有者、内容、サーバーの状態は変わりません。 FindType/GetContent はまだ見つかります。非表示は、検索フィルター、引き継ぎ、削除、Hiding スキル、またはサーバーの非表示ではありません。
- 通常のコンテナ、取引ウィンドウ、および戦利品グリッドは、非表示のアイテムを描画せず、そのアイテムのクリック/ドラッグを受け入れません。このフラグは、ロードされた同じオブジェクトの使用中にウィンドウが再構築されて再度開かれた場合にも保持されます。
- 装備していたアイテムがpaperdoll、小スロット、キャラクター画像から消えます。装備されたままになります。サーバー上のレイヤー、アーマー、状態は変わりません。隠されたローブが下着と重ならなくなりました。マネージャー内のキャラクター画像は同じフラグを使用して更新されます。実際の機器のリストは引き続き利用可能です。
- Hide は自分のキャラクター、ランド、スタティックを隠しません。存在しない serial はメッセージを表示します。バッグ自体を非表示にしても、すでに開いている内容ウィンドウは閉じられません。また、含まれている各アイテムが自動的に非表示になることもありません。
- 現在の API には別のコマンド Unhide はありません。非表示はロードされたオブジェクト インスタンスに属します。クライアント ワールドからオブジェクト インスタンスを削除し、再ロードすると (たとえば、再接続するとき)、フラグがリセットされます。チェストを閉じたり開いたりするだけでは、アイテムの返品が保証されません。

### 内部関数: 実行シーケンス

このエンジンの実装については以下で説明します。内部メソッド名は追加の BASIC コマンドではありません。

#### 1. Hide

引数なしで RequestInteractiveHideTarget を呼び出します。 serial を使用すると ClientHide を呼び出します。

Unitを返します。このコマンドは Hiding スキルを呼び出しません。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `Hide`.

#### 2. ClientHide

ゲームスレッド上でオブジェクトの存在とselfの禁止を確認します。

IsLocallyHiddenByScriptを設定します。オブジェクトは World.Items/World.Mobiles に残ります。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `ClientHide`.

#### 3. RequestInteractiveHideTarget

選択ハンドラーを使用してローカル十字線を作成します。

選択後、オブジェクトをチェックし、同じフラグを設定します。呼び出し自体はスクリプトをブロックしません。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `RequestInteractiveHideTarget`.

#### 4. Contains

コンテナ ウィンドウは、マウス ヒットをチェックするときに現在のオブジェクトのフラグを読み取ります。

非表示の項目は選択されていません。個々のハンドラーも、遅い double ～ click を拒否してキャプチャします。

Исходник проекта: `src/ClassicUO.Client/Game/UI/Controls/ItemGump.cs`; функция `Contains`.

#### 5. AddToRenderLists

描画コマンドを生成する前に、ローカルの非表示をチェックします。

非表示の場合は、false を返します。ワールド クリッピング AllowedToDraw はコンテナ フィルターとして使用されません。

Исходник проекта: `src/ClassicUO.Client/Game/UI/Controls/ItemGump.cs`; функция `AddToRenderLists`.

#### 6. Contains

ルート グリッド アイテムは、同じフラグとアイテムの存在をチェックします。

非表示または削除されたオブジェクトはクリックを受け付けません。 AddToRenderLists はレンダリングに同じチェックを使用します。

Исходник проекта: `src/ClassicUO.Client/Game/UI/Gumps/GridLootGump.cs`; функция `Contains`.

#### 7. HideLocally

ローカルフラグを設定し、装備アイテムの所有者のpaperdollに更新を要求します。

非表示の項目はマウスで選択されなくなります。機器データおよびサーバーは変更されません。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `HideLocally`.

#### 8. AddToRenderLists

装備アイテムの画像は、マウスを描画および操作する前にローカル フラグをチェックします。

非表示の項目は描画、選択、またはドラッグされていません。小さなスロットでも同じチェックが使用されます。

Исходник проекта: `src/ClassicUO.Client/Game/UI/Controls/PaperDollInteractable.cs`; функция `AddToRenderLists`.

#### 9. IsCovered

どの衣類が一番下のレイヤーに重なるかを決定します。

ローカルに隠されたアイテムは、遮蔽されているとは見なされません。 FindItemByLayer は実際に装備されている機器を返します。

Исходник проекта: `src/ClassicUO.Client/Game/GameObjects/Views/MobileView.cs`; функция `IsCovered`.

Windows は、非表示の serial の個別の古いリストを維持しません。フラグは、オブジェクトがアクセスされるたびにオブジェクトから読み取られます。


## 使用例

### 開いたチェストにアイテムを隠す

```vb
# 開いたチェストにアイテムを隠す
#
# ロードされたアイテムまたは他の文字を ClassicUO 画面から削除します。散らかったものを取り除くのに役立ちます
# オブジェクト;コンテナ内のアイテムと取引、paperdoll との装備アイテムを操作します。
# 小さな機器スロット。
#
# Unit - 戻り値はありません。結果を serial、graphic/type、
# 数量または true/false。情報はスクリプトに返されるのではなく、インターフェイス/ログに出力されます。

SUB Main()
    # パラメータはありません。クリックすると、選択した項目のみが消えます。サーバー上のチェストの中身
    # 変わらない。

    # 宝箱を開けて、邪魔なスタックを 1 つ狙います。
    # 呼び出しはクリックを待機しません。次の行はすぐに実行されます。
    UO.Hide()
    UO.Print("Select an item to hide locally")
END SUB
```

**パラメーターと実行の説明:**

- パラメータはありません。クリックすると、選択した項目のみが消えます。サーバー上のチェストの内容は変わりません。

### 見つかったスタックをバックパックに隠す

```vb
# 見つかったスタックをバックパックに隠す
#
# ロードされたアイテムまたは他の文字を ClassicUO 画面から削除します。散らかったものを取り除くのに役立ちます
# オブジェクト;コンテナ内のアイテムと取引、paperdoll との装備アイテムを操作します。
# 小さな機器スロット。
#
# Unit - 戻り値はありません。結果を serial、graphic/type、
# 数量または true/false。情報はスクリプトに返されるのではなく、インターフェイス/ログに出力されます。

SUB Main()
    # Hide は、検索結果の 0x0EED ではなく、ID を取得します。結果がない場合、呼び出しは実行されません。
    # Hide の Unit を true/false と比較することはできません。

    # 0x0EED - graphic ゴールド; -1 - 任意の色。 backpack - 検索エリア。
    # FindType は serial を文字列として返します。空の文字列は「見つからない」ことを意味します。
    VAR item = UO.FindType(0x0EED, -1, "backpack")
    IF item = "" THEN
        UO.Print("No loaded matching item")
        RETURN
    END IF
    UO.Hide(item)
    # これはローカル表示です。金の量は減少していません。
    UO.Print("Stack amount: " + CStr(UO.GetQuantity(item)))
END SUB
```

**パラメーターと実行の説明:**

- Hide は、検索結果の 0x0EED ではなく、ID を取得します。結果がない場合、呼び出しは実行されません。 Hide の Unit を true/false と比較することはできません。

### 保存されたオブジェクトから特定の項目を非表示にする

```vb
# 保存されたオブジェクトから特定の項目を非表示にする
#
# ロードされたアイテムまたは他の文字を ClassicUO 画面から削除します。散らかったものを取り除くのに役立ちます
# オブジェクト;コンテナ内のアイテムと取引、paperdoll との装備アイテムを操作します。
# 小さな機器スロット。
#
# Unit - 戻り値はありません。結果を serial、graphic/type、
# 数量または true/false。情報はスクリプトに返されるのではなく、インターフェイス/ログに出力されます。

SUB Main()
    # 名前付きオブジェクトは、最初に GetSerial によって解決されます。 Exists にチェックを入れると、
    # 成功した隠蔽や転送可能性ではなく、記憶。

    # 開始する前に、オブジェクトを decoration ～ AddObject という名前で保存します。
    VAR item = UO.GetSerial("decoration")
    IF UO.Exists(item) AND item <> UO.GetSerial("self") THEN
        # GetSerial は数値文字列 hex を与えます。 Hide は serial として受け入れます。
        UO.Hide(item)
    ELSE
        UO.Print("Select a loaded object other than self")
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 名前付きオブジェクトは、最初に GetSerial によって解決されます。 Exists をチェックすると、メモリ内に存在し、非表示が成功していないか、移行が可能ではないことを意味します。

### 画像からローブを取り外し、着たままにします

```vb
# 画像からローブを取り外し、着たままにします
#
# ロードされたアイテムまたは他の文字を ClassicUO 画面から削除します。散らかったものを取り除くのに役立ちます
# オブジェクト;コンテナ内のアイテムと取引、paperdoll との装備アイテムを操作します。
# 小さな機器スロット。
#
# Unit - 戻り値はありません。結果を serial、graphic/type、
# 数量または true/false。情報はスクリプトに返されるのではなく、インターフェイス/ログに出力されます。

SUB Main()
    # 22 はレイヤー番号であり、serial や type ではありません。最初に ObjAtLayer が serial を取得し、次に Hide が非表示になります
    # まさにこれのイメージ。商品の撤去や譲渡は行っておりません。再開
    # paperdoll は非表示をキャンセルしません。

    # 22 (0x16) - キャラクターの Robe をレイヤー化します。
    # ObjAtLayer は、装備されているアイテムの serial を返すか、レイヤーが空の場合は 0 を返します。
    VAR robe = UO.ObjAtLayer(22)
    IF robe = 0 THEN
        UO.Print("No robe equipped")
        RETURN
    END IF
    # Hide は ID のものを受け取ります。キャラクター自身や装備はサーバー上で変化しません。
    UO.Hide(robe)
    # paperdoll では下着が見えるようになりました。ローブはレイヤー 22 に残ります。
END SUB
```

**パラメーターと実行の説明:**

- 22 はレイヤー番号であり、serial や type ではありません。最初に ObjAtLayer が serial を受け取り、次に Hide がこの特定のものの画像を非表示にします。商品の撤去や譲渡は行っておりません。 paperdoll を再度開いても、再表示されません。

---

[ru](API-UO-Hide) · [en](API-UO-Hide-en) · [uk](API-UO-Hide-uk) · [de](API-UO-Hide-de) · [fr](API-UO-Hide-fr) · [it](API-UO-Hide-it) · [es](API-UO-Hide-es) · [zh-tw](API-UO-Hide-zh-tw) · [ja](API-UO-Hide-ja) · [ko](API-UO-Hide-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
