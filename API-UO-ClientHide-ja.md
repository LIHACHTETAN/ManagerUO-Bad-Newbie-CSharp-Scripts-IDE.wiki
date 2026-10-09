# UO.ClientHide

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

serial によって、コンテナ、paperdoll、装備アイテムを含む、ClassicUO 表示内でのみロードされたアイテムまたはその他のキャラクターを非表示にします。

## 正確な構文

```text
UO.ClientHide(ObjID:Any) -> Any
```

## パラメーター

- `ObjID` — ロードされた特定のオブジェクトの Serial: Integer または hex/10 進数の文字列。これはgraphic/typeではありません。保存名にはGetSerial(name)を使用します。パラメータは必須です。光景は現れない。

## 戻り値

コマンド bridge を送信した後、Integer 1。履歴結果はオブジェクトの存在を確認しません。未知の serial または self の場合でも、bridge は失敗を出力し、runtime は 1 を返します。この値を、非表示が成功するかどうかのテストとして使用しないでください。互換性メタデータには Any がリストされています。

## 動作

- 引数は 1 つだけ必要です。マウスの選択には UO.Hide() を使用します。
- Hide(serial) は、読み込まれた既知のオブジェクトに対して即座に動作します。 graphic/type ではなく、特定のスタック/アイテムの serial を渡します。選択したスタックは、Amount に関係なく完全に非表示になります。
- アイテムはコンテナー内に残ります。数量、所有者、内容、サーバーの状態は変わりません。 FindType/GetContent はまだ見つかります。非表示は、検索フィルター、引き継ぎ、削除、Hiding スキル、またはサーバーの非表示ではありません。
- 通常のコンテナ、取引ウィンドウ、および戦利品グリッドは、非表示のアイテムを描画せず、そのアイテムのクリック/ドラッグを受け入れません。このフラグは、ロードされた同じオブジェクトの使用中にウィンドウが再構築されて再度開かれた場合にも保持されます。
- 装備していたアイテムがpaperdoll、小スロット、キャラクター画像から消えます。装備されたままになります。サーバー上のレイヤー、アーマー、状態は変わりません。隠されたローブが下着と重ならなくなりました。マネージャー内のキャラクター画像は同じフラグを使用して更新されます。実際の機器のリストは引き続き利用可能です。
- Hide は自分のキャラクター、ランド、スタティックを隠しません。存在しない serial はメッセージを表示します。バッグ自体を非表示にしても、すでに開いている内容ウィンドウは閉じられません。また、含まれている各アイテムが自動的に非表示になることもありません。
- 現在の API には別のコマンド Unhide はありません。非表示はロードされたオブジェクト インスタンスに属します。クライアント ワールドからオブジェクト インスタンスを削除し、再ロードすると (たとえば、再接続するとき)、フラグがリセットされます。チェストを閉じたり開いたりするだけでは、アイテムの返品が保証されません。

### 内部関数: 実行シーケンス

このエンジンの実装については以下で説明します。内部メソッド名は追加の BASIC コマンドではありません。

#### 1. ExecuteClientApiCompatibility

ブランチ clienthide は ObjID を変換し、bridge.ClientHide を呼び出します。

リクエストの送信後、bridge の失敗に関係なく、Integer 1 を返します。これは隠蔽を裏付けるものではありません。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. ClientHide

ロードされたオブジェクトをチェックし、自分のキャラクターを隠すことを禁止します。

一致するオブジェクトのローカル フラグを設定します。アイテムデータはクライアントの世界に残ります。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `ClientHide`.

#### 3. Contains

マウスで項目を選択するときにフラグをチェックします。

非表示の項目は、コンテナー内のクリックをインターセプトしません。

Исходник проекта: `src/ClassicUO.Client/Game/UI/Controls/ItemGump.cs`; функция `Contains`.

#### 4. AddToRenderLists

アイテムを描画する前にフラグを読み取ります。

非表示の項目は描画コマンドには追加されません。

Исходник проекта: `src/ClassicUO.Client/Game/UI/Controls/ItemGump.cs`; функция `AddToRenderLists`.

観察されるアクションは Hide(serial) と同じですが、戻り値のコントラクトが異なります。リクエストの送信後に、Hide は Unit を返し、ClientHide は Integer 1 を返します。


## 使用例

### 既知の ID によるアイテムを非表示にする

```vb
# 既知の ID によるアイテムを非表示にする
#
# serial によって、コンテナ、paperdoll、装備アイテムを含む、ClassicUO 表示内でのみロードされたアイテムまたはその他のキャラクターを非表示にします。
#
# コマンド bridge を送信した後、Integer 1。履歴結果はオブジェクトの存在を確認しません。未知の serial または self の場合でも、bridge
# は失敗を出力し、runtime は 1 を返します。この値を、非表示が成功するかどうかのテストとして使用しないでください。互換性メタデータには Any がリストされています。

SUB Main()
    # ObjID は特定のアイテムであり、彼の type ではありません。ディスプレイから消え、コンテナ内に残ります。

    # 0x40001234 を、ロードされた項目の実際の serial に置き換えます。
    VAR item = 0x40001234
    IF UO.Exists(item) THEN
        UO.ClientHide(item)
    END IF
END SUB
```

**パラメーターと実行の説明:**

- ObjID は特定のアイテムであり、彼の type ではありません。ディスプレイから消え、コンテナ内に残ります。

### 見つかったスタックを非表示にする

```vb
# 見つかったスタックを非表示にする
#
# serial によって、コンテナ、paperdoll、装備アイテムを含む、ClassicUO 表示内でのみロードされたアイテムまたはその他のキャラクターを非表示にします。
#
# コマンド bridge を送信した後、Integer 1。履歴結果はオブジェクトの存在を確認しません。未知の serial または self の場合でも、bridge
# は失敗を出力し、runtime は 1 を返します。この値を、非表示が成功するかどうかのテストとして使用しないでください。互換性メタデータには Any がリストされています。

SUB Main()
    # FindType は、backpack の任意の色の graphic 0x0EED を探しています。返された serial は ClientHide
    # に転送されます。スタック全体が完全に非表示になります。

    # FindType は、backpack の任意の色の graphic 0x0EED を探しています。返された serial は ClientHide に転送されます。スタック全体が完全に非表示になります。
    VAR item = UO.FindType(0x0EED, -1, "backpack")
    IF item <> "" THEN
        UO.ClientHide(item)
        UO.Print("Amount is still: " + CStr(UO.GetQuantity(item)))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- FindType は、backpack の任意の色の graphic 0x0EED を探しています。返された serial は ClientHide に転送されます。スタック全体が完全に非表示になります。

### 名前付きオブジェクトを使用する

```vb
# 名前付きオブジェクトを使用する
#
# serial によって、コンテナ、paperdoll、装備アイテムを含む、ClassicUO 表示内でのみロードされたアイテムまたはその他のキャラクターを非表示にします。
#
# コマンド bridge を送信した後、Integer 1。履歴結果はオブジェクトの存在を確認しません。未知の serial または self の場合でも、bridge
# は失敗を出力し、runtime は 1 を返します。この値を、非表示が成功するかどうかのテストとして使用しないでください。互換性メタデータには Any がリストされています。

SUB Main()
    # GetSerial は、以前に保存された名前 decoration を解決します。アイテムは、コンテナを開けるなど、最初にロードする必要があります。

    VAR item = UO.GetSerial("decoration")
    IF UO.Exists(item) AND item <> UO.GetSerial("self") THEN
        # ClientHide(...) = 1 はチェックしません。これはアクションの確認ではありません。
        UO.ClientHide(item)
    END IF
END SUB
```

**パラメーターと実行の説明:**

- GetSerial は、以前に保存された名前 decoration を解決します。アイテムは、コンテナを開けるなど、最初にロードする必要があります。

---

[ru](API-UO-ClientHide) · [en](API-UO-ClientHide-en) · [uk](API-UO-ClientHide-uk) · [de](API-UO-ClientHide-de) · [fr](API-UO-ClientHide-fr) · [it](API-UO-ClientHide-it) · [es](API-UO-ClientHide-es) · [zh-tw](API-UO-ClientHide-zh-tw) · [ja](API-UO-ClientHide-ja) · [ko](API-UO-ClientHide-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
