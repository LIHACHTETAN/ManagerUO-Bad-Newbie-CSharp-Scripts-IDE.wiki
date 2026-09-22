# UO.GetFollowersMax

**ClassicUO / Basic IDE**

[Home](Home) · [Все команды](Runtime-API-Alphabetical-Index) · [Каталоги](Reference-Catalogs)

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

用於判斷角色是否還能控制下一隻馴服或召喚的生物。Followers 是已占用的控制欄位，FollowersMax 是總上限；不是附近動物的數量，也不是移動指令 Follow。

讀取目前玩家的狀態計數值：寵物控制欄位上限。

## 完整語法

```text
UO.GetFollowersMax() -> Integer
```

## 參數

沒有參數。

## 傳回值

Integer — 寵物控制欄位上限，模型範圍 0..255。0 可能是真實值、未知資料或 Player 不存在／已銷毀。這是數量，不是 Boolean、ID 或 type：1 表示一單位，不代表成功。不列舉物件，也不回傳陣列。

## 行為

- 占用 3／5 表示剩餘 2 個欄位。4 可能是四隻各占一格，也可能是一隻占四格。需要兩格時，必須滿足 maximum - current >= 2。成本與上限由伺服器決定，不要固定寫成 5。
- 零不能證明寵物遺失或死亡：狀態可能尚未更新。數值增加也不能確認是哪隻生物被馴服；請核對生物與伺服器訊息。這不是馬廄的存放數量。
- 本指令無參數。請使用上方精確語法。
- 在遊戲執行緒讀取 Player.FollowersMax；目前 Player 不存在或已銷毀時回傳 0。不搜尋裝備、不重算加成、不要求狀態封包，也不等待更新。仍存在的鬼魂不等於已銷毀的 Player。
- PetsMax/FollowersMax 讀取 status type >= 3 的伺服器允許總欄位數，不是剩餘欄位。目前使用量可超過上限。顯示剩餘容量時算 maximum - current，再將負數改為 0。不釋放、馴服或召喚任何生物。
- CharacterStatus 先驗證固定內容再更新。Weight 來自自身擴充狀態，控制欄位從 type 3、Luck 從 type 4、伺服器 WeightMax 從 type 5 開始提供。精簡／舊式封包沒有選用計數值時保留舊快取。新 Player 從零開始；呼叫不代表已取得最新狀態。
- RegisterCharacterGetterAliases 補上缺少的無參數函式與內建名稱；既有相容分支讀取同一欄位。名稱不區分大小寫；不帶括號的內建名稱在未被變數遮蔽時會重新讀取。
- 每次呼叫重新讀取本機資料。變數保存快照；不同呼叫可能讀到不同更新。非零結果不代表連線正常；零可能是實際數值或資料不存在。

### 內部函式：從呼叫到結果

以下是讀取狀態快取的原生步驟。範例完整定義的 CanCarry、LuckAtLeast 或 CanAddFollower 是使用者 BASIC 函式，不是隱藏的原生操作，不會修改背包或寵物。

#### 1. RegisterCharacterGetterAliases

RegisterCharacterGetterAliases 補上缺少的無參數函式與內建名稱；既有相容分支讀取同一欄位。名稱不區分大小寫；不帶括號的內建名稱在未被變數遮蔽時會重新讀取。

`PetsMax FollowersMax GetPetsMax GetFollowersMax`.

專案原始碼: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 函式 `RegisterCharacterGetterAliases`.

#### 2. Invoke

在遊戲執行緒讀取 Player.FollowersMax；目前 Player 不存在或已銷毀時回傳 0。不搜尋裝備、不重算加成、不要求狀態封包，也不等待更新。仍存在的鬼魂不等於已銷毀的 Player。

Invoke 在遊戲執行緒讀取，等待可隨腳本取消。不會請求 status、開啟 target、傳送封包、修改屬性或加入內建延遲。

專案原始碼: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 函式 `Invoke`.

#### 3. CharacterStatus

CharacterStatus 先驗證固定內容再更新。Weight 來自自身擴充狀態，控制欄位從 type 3、Luck 從 type 4、伺服器 WeightMax 從 type 5 開始提供。精簡／舊式封包沒有選用計數值時保留舊快取。新 Player 從零開始；呼叫不代表已取得最新狀態。

PetsMax/FollowersMax 讀取 status type >= 3 的伺服器允許總欄位數，不是剩餘欄位。目前使用量可超過上限。顯示剩餘容量時算 maximum - current，再將負數改為 0。不釋放、馴服或召喚任何生物。

專案原始碼: `src/ClassicUO.Client/Network/PacketHandlers.cs`; 函式 `CharacterStatus`.

#### 4. Clear

World.Clear 移除 Player。玩家及其資料重新可用之前回傳 0。重連後不能用舊值證明符合需求。

Integer — 寵物控制欄位上限，模型範圍 0..255。0 可能是真實值、未知資料或 Player 不存在／已銷毀。這是數量，不是 Boolean、ID 或 type：1 表示一單位，不代表成功。不列舉物件，也不回傳陣列。

專案原始碼: `src/ClassicUO.Client/Game/World.cs`; 函式 `Clear`.

每次呼叫重新讀取本機資料。變數保存快照；不同呼叫可能讀到不同更新。非零結果不代表連線正常；零可能是實際數值或資料不存在。


## 範例

### 計算剩餘控制欄位

```vb
# 計算剩餘控制欄位
#
# 用於判斷角色是否還能控制下一隻馴服或召喚的生物。Followers 是已占用的控制欄位，FollowersMax 是總上限；不是附近動物的數量，也不是移動指令 Follow。
#
# 讀取目前玩家的狀態計數值：寵物控制欄位上限。
#
# Integer — 寵物控制欄位上限，模型範圍 0..255。0 可能是真實值、未知資料或 Player 不存在／已銷毀。這是數量，不是 Boolean、ID 或 type：1
# 表示一單位，不代表成功。不列舉物件，也不回傳陣列。

SUB Main()
    # current 是占用量，maximum 是上限，freeSlots 是差值。上限未知或資料矛盾時停止。只讀取快取，不要求更新狀態。

    VAR current = UO.Followers()
    VAR maximum = UO.GetFollowersMax()
    IF UO.Self() = 0 OR maximum <= 0 OR current > maximum THEN
        UO.Print("Follower status is unavailable or inconsistent")
        RETURN
    END IF
    VAR freeSlots = maximum - current
    UO.Print("Control slots: " + CStr(current) + "/" + CStr(maximum))
    UO.Print("Free slots: " + CStr(freeSlots))
END SUB
```

**參數與執行說明:**

- current 是占用量，maximum 是上限，freeSlots 是差值。上限未知或資料矛盾時停止。只讀取快取，不要求更新狀態。

### Animal Taming 前檢查容量

```vb
# Animal Taming 前檢查容量
#
# 用於判斷角色是否還能控制下一隻馴服或召喚的生物。Followers 是已占用的控制欄位，FollowersMax 是總上限；不是附近動物的數量，也不是移動指令 Follow。
#
# 讀取目前玩家的狀態計數值：寵物控制欄位上限。
#
# Integer — 寵物控制欄位上限，模型範圍 0..255。0 可能是真實值、未知資料或 Player 不存在／已銷毀。這是數量，不是 Boolean、ID 或 type：1
# 表示一單位，不代表成功。不列舉物件，也不回傳陣列。

SUB Main()
    # 先選取動物，讓 lasttarget 保存其 ID。requiredSlots=2 只是範例，請改成伺服器上的實際成本。空間不足時不設定目標、不使用技能。先設定目標，再呼叫只有一個參數的
    # UseSkill("Animal Taming")。成功仍取決於技能、距離與伺服器。

    VAR requiredSlots = 2
    VAR current = UO.Followers()
    VAR maximum = UO.GetFollowersMax()
    IF UO.Self() = 0 OR maximum <= 0 OR maximum - current < requiredSlots THEN
        UO.Print("Not enough known control slots")
        RETURN
    END IF
    VAR animal = UO.LastTarget()
    IF animal = 0 THEN
        UO.Print("Select the animal first")
        RETURN
    END IF
    UO.WaitTargetObject(animal)
    UO.UseSkill("Animal Taming")
END SUB
```

**參數與執行說明:**

- 先選取動物，讓 lasttarget 保存其 ID。requiredSlots=2 只是範例，請改成伺服器上的實際成本。空間不足時不設定目標、不使用技能。先設定目標，再呼叫只有一個參數的 UseSkill("Animal Taming")。成功仍取決於技能、距離與伺服器。

### 重複使用不同成本的檢查

```vb
# 重複使用不同成本的檢查
#
# 用於判斷角色是否還能控制下一隻馴服或召喚的生物。Followers 是已占用的控制欄位，FollowersMax 是總上限；不是附近動物的數量，也不是移動指令 Follow。
#
# 讀取目前玩家的狀態計數值：寵物控制欄位上限。
#
# Integer — 寵物控制欄位上限，模型範圍 0..255。0 可能是真實值、未知資料或 Player 不存在／已銷毀。這是數量，不是 Boolean、ID 或 type：1
# 表示一單位，不代表成功。不列舉物件，也不回傳陣列。

SUB Main()
    # CanAddFollower 是範例完整定義的 BASIC 輔助函式。extraSlots 是新增生物所需欄位，不是 type/ID。依快取回傳 1/True 或
    # 0/False；不會馴服或召喚。實際行動前應再次檢查。

    IF CanAddFollower(2) THEN
        UO.Print("Capacity check passed; verify the creature cost before acting")
    ELSE
        UO.Print("Insufficient capacity or unavailable status")
    END IF
END SUB

SUB CanAddFollower(extraSlots)
    IF extraSlots < 0 OR UO.Self() = 0 THEN
        RETURN FALSE
    END IF
    VAR current = UO.PetsCurrent()
    VAR maximum = UO.GetFollowersMax()
    IF maximum <= 0 THEN
        RETURN FALSE
    END IF
    RETURN extraSlots <= maximum - current
END SUB
```

**參數與執行說明:**

- CanAddFollower 是範例完整定義的 BASIC 輔助函式。extraSlots 是新增生物所需欄位，不是 type/ID。依快取回傳 1/True 或 0/False；不會馴服或召喚。實際行動前應再次檢查。

[Русский](API-UO-GetFollowersMax) · [English](API-UO-GetFollowersMax-en) · [Українська](API-UO-GetFollowersMax-uk) · [Deutsch](API-UO-GetFollowersMax-de) · [Français](API-UO-GetFollowersMax-fr) · [Italiano](API-UO-GetFollowersMax-it) · [Español](API-UO-GetFollowersMax-es) · [繁體中文](API-UO-GetFollowersMax-zh-tw) · [日本語](API-UO-GetFollowersMax-ja) · [한국어](API-UO-GetFollowersMax-ko)
