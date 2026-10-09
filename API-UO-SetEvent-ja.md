# UO.SetEvent

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

キャラクターの状態の変化の監視を有効または無効にし、1 回限りの反応または繰り返しの反応を選択できるようにします。たとえば、死亡後に残りのtargetを1回キャンセルしたり、スタミナ低下の警告を受けることができます。ハンドラーは条件とは別に指定されます。メイン スクリプトは UO.Wait を実行し続ける必要があります。

## 正確な構文

```text
UO.SetEvent(name:Any, stateValue:Any) -> Unit
UO.SetEvent(name:Any, stateValue:Any, repeatOrHandler:Any) -> Unit
UO.SetEvent(nameValue:Any, stateValue:Any, repeatValue:Any, subNameValue:Any) -> Unit
```

## パラメーター

- `name` — 5 つの名前のいずれかの文字列: ChangeHitPoints、ChangeMana、ChangeStamina、Death、SeeNewPlayer。大文字と小文字は重要ではありません。接頭辞 ev を使用できます (例: evChangeMana)。端の周りの空白が削除されます。イベントの数値カタログはありません。任意の名前では新しいイベントは作成されません。
- `nameValue` — name と同じイベント名。これは、4 つの引数形式の最初のパラメータの名前であり、オプションの値ではありません。
- `stateValue` — True/1 は監視をオンにし、False/0 は購読を解除します。ブール値を引用符なしで渡します。数値変換では、ゼロ以外の整数には観測値が含まれます。無効にしても、すでに実行中のハンドラーを待機したり停止したりすることはありません。
- `repeatOrHandler` — 3 番目の引数には 2 つの目的があります。 "OnManaChanged" などの数値以外の空でない文字列は、自動繰り返しハンドラーを指定します。 Number/Boolean は繰り返しのみを指定します。 False/0 — 1 回の操作、True/1 — 繰り返し。このフォームではハンドラーは割り当てられません。文字列 "1" も数値であり、プロシージャの名前ではありません。 1 回限りのハンドラーの場合は、4 つの引数を使用します。
- `repeatValue` — 4 つの引数を持つフォーム: False/0 — 最初に検出された遷移後にサブスクリプションを削除します。 True/1 — 次の変更のために残しておきます。ワンタイムサブスクリプションは、ハンドラーが見つからない場合、またはマネージャーがハンドラーの起動を拒否した場合にもキャンセルされます。イベントの検出と手順の正常な完了を混同しないでください。
- `subNameValue` — この文字列は、ロードされたアクセス可能なプロシージャ SUB の名前であり、必要な引数はありません (例: "OnHealthChanged")。括弧付きの呼び出しではなく、名前が渡されます。 stateValue=True の空/空白文字列を使用すると、ハンドラーなしで監視が可能になります。無効にするには、stateValue=False を渡します。有効な互換性のあるプレフィックス "exec " および "_exec " は削除されます。シンプルな名前が望ましいです。プロシージャはロードされたスクリプト内に存在し、Private ではなく、テストに正常に合格する必要があります。

## 戻り値

Unit - 値なし。 VAR result = なし、および True/1 との比較なしで、別の行として呼び出します。登録を完了しても、ハンドラーが見つかったこと、開始されたこと、またはサーバーがアクションを実行したことは確認されません。プロシージャ名がイベントで見つからない場合、呼び出しは発生しません。

## 動作

- 2 つの引数: False はイベントを無効にします。 True を使用すると、ハンドラーなしで反復可能な観測が可能になります。名前が一致するプロシージャは自動的に置き換えられません。このフォームは所見を返さず、HP/Mana/Dead チェックに代わるものではありません。
- 3 つの引数: 空ではない文字列。整数として認識されず、プロシージャ名として扱われ、繰り返しも含まれます。数値/Boolean は、ハンドラーなしの repeat を指定します。明確に動作するシナリオの場合は、名前 SUB を渡すか、4 つの引数すべてを使用します。
- 4 つの引数は、イベント名、イネーブル、リピート、およびハンドラーを明示的に指定します。どちらのブール値パラメータも引用符なしで記述されます。 FALSE/0 = one-shot: サブスクリプションは、ハンドラーの終了後ではなく、最初の遷移が検出された後にサブスクライブ解除されます。
- 1 つのイベントを再登録すると、以前の設定が置き換えられ、現在の状態が新しい参照ポイントとして記憶されます。 1 つのスクリプト内の 1 つの正規化された名前に対する SetEvent および SetEventProc のサブスクリプションは 1 つのレコードを使用し、蓄積されません。
- ChangeHitPoints は、現在の HP self を前のスナップショットと比較します。健康を失ったときと回復したときの両方でトリガーされます。 ChangeMana と ChangeStamina は両方向で同様に反応します。それはダメージ、マナ消費、疲労だけではありません。
- Death は、生存状態から死亡状態に移行するときにトリガーされます。すでに死亡したキャラクターを登録しても、ハンドラーはすぐには呼び出されません。復活後に再び死ぬと、再びトリガーされる可能性があります。
- SeeNewPlayer は、0 と self を除く、ロードされた mobiles のセットを比較します。この名前は、実際のプレイヤーをテストすることを意味するものではありません。これには、NPC とクリーチャーが含まれます。チェックごとに 1 つ以上の新しい serial により、起動が 1 回試行されます。ロードされたセットから離脱した mobile が戻ってくることも、新たな登場と考えることができます。 ID はハンドラーに渡されません。必要なオブジェクトは個別に見つける必要があります。
- UO.Wait は待機を最大 25 ミリ秒の間隔に分割し、それぞれの間隔後にイベントをチェックします。 Wait(0) もチェックを実行します。これは、すべてのネットワーク パケットをインターセプトするのではなく、利用可能な状態をポーリングします。チェック間の高速な変更や戻りが見逃される可能性があります。 UO.Wait のない計算サイクル、または Main の完了後の計算サイクルでは、常時監視は行われません。
- ハンドラーは、待機中の Main とは別に、プロシージャ マネージャーを通じて起動されます。同期的に完了したり、ローカルの VAR を共有したりすることは期待しないでください。すでに実行中のプロシージャを再起動し、重複するプロシージャを禁止するようにプロシージャを設定すると、起動がブロックされる可能性があります。ハンドラーは短くしてください。並列プロシージャの禁止が有効な場合、メインループで直接ステータスを確認します。
- サブスクリプションとは、実行中のスクリプトのインスタンスを指します。作成者である Main で実行してください。別個に起動されたハンドラー内の同じ名前のコマンドは、自身のサブスクリプションを変更します。登録を解除しても、すでに実行中のハンドラーは停止されません。通常の出力または処理可能なエラーには TRY/FINALLY を使用します。強制停止は、このスクリプトのそれ以降のポーリングも停止します。
- 不明な空ではないイベント名は、登録時にシステム メッセージとともに拒否されます。空の名前は何もしません。ハンドラーの存在は、トリガーされた場合にのみチェックされます。 SubExists と IDE のスクリプトをチェックすることで、名前のエラーを事前に検出することをお勧めします。

### 内部関数: 実行シーケンス

このエンジンの実装については以下で説明します。内部メソッド名は追加の BASIC コマンドではありません。

#### 1. SetEvent

名前を正規化し、CaptureLegacyEventSnapshot 経由で初期スナップショットを保存します。

サポートされていないイベントはアクティブのままではありません。新しいハンドラーは、この名前の古いハンドラーを置き換えます。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `SetEvent`.

#### 2. CaptureLegacyEventSnapshot

HP、mana、stamina、dead、およびロードされた mobiles (self と 0 を除く) を読み取ります。

その後の変更を検出するために初期値を作成します。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CaptureLegacyEventSnapshot`.

#### 3. WaitWithEvents

待機を最大 25 ミリ秒の間隔に分割します。各呼び出し後、DispatchLegacyEvents;ゼロ待機でもチェックが実行されます。

このスクリプトにより、クライアントは状態を更新し、キャンセルを処理できるようになります。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `WaitWithEvents`.

#### 4. DispatchLegacyEvents

新しいイメージを前のイメージと比較します。新しい mobiles のグループの場合、新しい serial 1 つで十分です。スナップショットを更新し、プロシージャの存在を確認します。

変化が検出されると、bridge.Exec(handler)を呼び出します。イベントパラメータは渡されません。定期購読は残ります。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `DispatchLegacyEvents`.

#### 5. Exec

ロードされたプロシージャを見つけてマネージャーに渡します。

プロシージャが見つからない場合、起動は行われません。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Exec`.

#### 6. RunProcedure

可用性、オプション、キャンセル、同時起動制限を確認します。

非同期で起動します。 Unit は、ハンドラーが完了したことを確認するものではありません。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; функция `RunProcedure`.

2 つまたは 3 つの引数を持つフォームは、SetEvent(name、state、repeat、handler) に縮小されます。以下の例にはすべてのハンドラーが含まれており、終了時にサブスクリプションを無効にします。


## 使用例

### 未完成のtargetを死亡後に一度キャンセル

```vb
SUB OnFirstDeath()
    # ハンドラーは個別に実行され、引数を受け取りません。
    IF UO.Targeting() THEN
        UO.CancelTarget()
        UO.Print("Death detected: active targeting cancelled")
    ELSE
        UO.Print("Death detected: no active target")
    END IF
END SUB

SUB Main()
    # True - 有効化します。 False - 最初の変更のみが生きています -> 死んでいます。
    UO.SetEvent("Death", True, False, "OnFirstDeath")
    TRY
        UO.Wait(8000)
    FINALLY
        # これは、死亡がなかった場合にも役立ちます。サブスクリプションをアクティブなままにしません。
        UO.SetEvent("Death", False)
    END TRY
END SUB
```

**パラメーターと実行の説明:**

- 観察は 8 秒間続きます。 Death は、すでに死亡したキャラクターのハンドラーをすぐには呼び出しません。この例では、復活後の 2 番目の死亡イベントは処理されなくなりました。
- ハンドラーは実行時にターゲットのアクティブ カーソルをチェックし、その後でのみ CancelTarget を呼び出します。この例では、アクティブなカーソルのない準備済みキューはキャンセルされません。このスクリプトはキャラクターを復活させたり、すべてのスクリプトを停止したり、Main を終了したりしません。ターゲットをアクティブなままにしておく場合は、この例を実行しないでください。

### スタミナ警告の繰り返し: 短い形式

```vb
SUB OnFatigue()
    # イベントはあらゆる変化を意味し、IF は低い値を選択します。
    VAR staminaNow = UO.Stamina()
    IF staminaNow < 10 THEN
        UO.Print("Stamina is " + CStr(staminaNow) + ": consider resting")
    END IF
END SUB

SUB Main()
    # 3 番目の引数の文字列は SUB を指定します。リピートが有効になっています。
    UO.SetEvent("evChangeStamina", True, "OnFatigue")
    TRY
        FOR tick = 1 TO 24
            UO.Wait(250)
        NEXT
    FINALLY
        # evChangeStamina と ChangeStamina は 1 つの正規化された名前です。
        UO.SetEvent("ChangeStamina", False)
    END TRY
END SUB
```

**パラメーターと実行の説明:**

- 24 × 250 ミリ秒 - 6 秒。 10 はハンドラー内のしきい値であり、追加の引数 SetEvent ではありません。耐久性の増加はハンドラーによっても引き起こされますが、10 の値ではメッセージは表示されません。
- True、"OnFatigue" は、True、True とは異なります。後者のオプションは、手順なしで繰り返しを指定します。このスクリプトは耐久性を向上させたり、サーバーの速度を変更したりすることはありません。

### サブスクリプションを蓄積せずにマナ ハンドラーを切り替える

```vb
SUB OnManaLog()
    UO.Print("Mana now: " + CStr(UO.Mana()))
END SUB

SUB OnLowMana()
    # 第 2 フェーズでは、低い値についてのみ警告します。
    IF UO.Mana() < 20 THEN
        UO.Print("Mana below 20: check the cost before casting")
    END IF
END SUB

SUB Main()
    UO.SetEvent("ChangeMana", True, True, "OnManaLog")
    TRY
        UO.Wait(2000)
        # ハンドラーを置き換えます。 OnManaLog は起動しなくなりました。
        UO.SetEvent("ChangeMana", True, True, "OnLowMana")
        UO.Wait(3000)
    FINALLY
        UO.SetEvent("ChangeMana", False)
    END TRY
END SUB
```

**パラメーターと実行の説明:**

- 最初の 2 秒間、検出された変化ごとに OnManaLog がトリガーされます。次の 3 秒間、OnLowMana が使用されます。 2 番目のハンドラーを登録しても、それ自体はトリガーされません。
- 置き換えによって、すでに実行されている古いプロシージャが中断されることはありません。これらの短いハンドラーは、ローカル変数 Main を使用しません。手順の強制が禁止されている場合、管理者は起動を拒否できます。このモードでは、Main で Mana を直接確認します。

---

[ru](API-UO-SetEvent) · [en](API-UO-SetEvent-en) · [uk](API-UO-SetEvent-uk) · [de](API-UO-SetEvent-de) · [fr](API-UO-SetEvent-fr) · [it](API-UO-SetEvent-it) · [es](API-UO-SetEvent-es) · [zh-tw](API-UO-SetEvent-zh-tw) · [ja](API-UO-SetEvent-ja) · [ko](API-UO-SetEvent-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
