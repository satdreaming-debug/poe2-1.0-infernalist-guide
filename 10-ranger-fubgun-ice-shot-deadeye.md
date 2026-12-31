# Path of Exile 2 (POE2) 1.0 — 遊俠：銳眼 冰霜射擊 (Fubgun) 中文全攻略（開荒 → 異界製作）

> **資料來源**：Fubgun — *`[1.0] Ice Shot Deadeye Leveling Guide`*（12/18 更新）＋ *`[1.0] Fubgun Ice Shot Deadeye`*（12/20 更新，Hybrid Swap / Uber Endgame）
> **核心組合**：**遊俠 (`Ranger`) → 昇華 `銳眼 (Deadeye)`** ＋ **冰霜射擊 (`Ice Shot`)** 清圖控場 ＋ **彈幕 (`Barrage`) ＋ 完美時機狙擊 (`Snipe`)** 秒殺所有 Boss！
> **流派特色**：公認 1.0 最強弓系開荒與異界打寶流派｜極致跑速清圖＋全場凍結｜裝備達標後可直接棄用 `Snipe`，進化為**極致爽快單鍵 `冰霜射擊` 刷圖兼融王**！

---

## 一、開荒路線與章節關鍵節點（Act 1 → Act 6）

### 🧭 Act 1 必打王順序（順暢起手）
`吞噬者 Devourer (泥濘巢穴)` ＞ `貝拉 Beira (清風林)` ＞ **`阿蕾涅 Areagne (格雷林小屋 · 必打！固定掉輔助寶石)`** ＞ `鏽王 Rust King (赤谷)`
- 老手可跳過吞噬者，但 **阿蕾涅絕對唔好跳**，先拎埋輔助寶石先打鏽王！
- **Act 1 早期輔助順序**：`激勵 (Innervate)`（吞噬者後）＞ `元素武裝 I (Elemental Armament I)`（阿蕾涅後）＞ `集中效應 (Concentrated Area)` ＞ 第 2 粒 `元素武裝 I`。

### 🏹 開荒換弓與存貨時間表
- **Lv 5（赤谷打鏽王前）**：一定要升到 Lv 5 並入手 **`短弓 (Shortbow)`**，每次拎到新弓／箭袋即刻用蛻變石＋增幅石點藍！
- **Lv 11**：換高 DPS **`守望弓 (Warden Bow)`**（直接買商人或地上執高傷，**千萬唔好花通貨改造佢！**）。
- **Lv 16（關鍵質變！）**：把之前儲埋嘅**工匠石、崇高石、富豪石、點金石**全部投資落一把 **6 詞綴＋雙插槽 `反曲弓 (Recurve Bow)`**！
- **⚠️ Lv 24 小轉型存寶石警告**：Lv 24 會做一次技能小切換，**之前千祈唔好用掉任何 Lv 6 或 Lv 7 未雕琢技能原石**！
- **藥劑升級節點**：每到 **Lv 10 / 16 / 23 / 30 / 40 / 50 / 60** 即刻去商人買新一階血瓶／藍瓶！
  - **血瓶首選詞綴**：**`#% 回復量立即套用 (% recovery applied instantly)`**（連按秒補救命神詞）。
  - **藍瓶首選詞綴**：回復量提升 ＋ `每秒獲得充能 (gain charges per second)`（打長線王防斷藍）。

### 🔍 Fubgun 專屬商人篩選 Regex（直接複製貼上商人搜尋欄！）
- **Act 1 Regex**：
```text
"!Mace|Staff|Spear|Cross|Plate|Cuira|Robe|Raime|Vest|Mantl|Raise|Parry" "s: (am|ri|be|bow)|movem|[edgl] to.att|[3-9]\d% to.*Bow Skill|[2-4]\d% to.*res|[5-9]\d to.*life|to.*(int|str)"
```
- **Act 2+ Regex**：
```text
"!Mace|Staff|Spear|Cross|Plate|Cuira|Greathe|Mitts|Greav|Robe|Raime|Circle|Tiara|Vest|Mantl|Crown|Cuffs|Raise|Parry" "s: (am|ri|be|bow)|movem|to.*(int|str)|[edgl] to.att|[3-9]\d% to.*Bow Skill|[2-4]\d% to.*res|[5-9]\d to.*life"
```
- **官方開荒過濾器（登入官網按 Follow 即入遊戲同步）**：https://www.pathofexile.com/item-filter/orPBmkto

---

## 二、分階段操作連招循環（開荒 → 異界融王）

| 階段 | 實戰連招順序與重點 |
| :--- | :--- |
| **Lv 1–13（閃電箭過渡）** | 冰霜射擊要 **Lv 14** 先解鎖！前期用 **`閃電箭矢 (Lightning Arrow)`** 清怪；打王先插 3–4 支 **`避雷針 (Lightning Rod)`** ＋ 補 **`寒霜爆 (Frost Bomb)`**（每 8 秒按一次減 -20% 元素抗，Act 2 中棄用）→ 開 **`彈幕 (Barrage)`** 狂射 `閃電箭矢` 連鎖引爆避雷針！<br>*(前期缺輔助時，打王要把 `元素武裝 I` 從閃電箭換去避雷針；精魂 30 先開 **`閃電之捷`**；可選副手帶低力法器用 `猛撲 Pounce` 跑圖)* |
| **Lv 14+ / Lv 31+（冰霜射擊＋狙擊）** | 正式轉 **`冰霜射擊 (Ice Shot)`** 清圖＋上凍結（配 **`冰霜齊射 Freezing Salvo`** 速凍）＋ Lv 31 換 **`冰霜之捷 (Herald of Ice)`** ＋ **`戰鬥狂怒 (Combat Frenzy)`**（凍結即拿狂怒球，每球 +20% 狙擊傷害！）。<br>**打王**：掛 **`冰凍印記 (Freezing Mark)`**（後續串 `充能印記 Charged Mark` 掛高額感電！）→ 凍住隻王 → **`彈幕 (Barrage)` ＋ 完美時機 `狙擊 (Snipe)`**（蓄力約 3 秒見閃光特效即放開，彈幕會複製完美時機直接秒王！）。 |
| **異界 Hybrid Swap / 終局** | **日常清圖**：保持 **`冰凍印記`** 20 秒增益長駐，全程 **`冰霜射擊`** 配合 `冰霜之捷`＋`幻影弓手`＋`幻影銳眼` 全屏冰爆清場；只有地圖王先出 `狙擊`。<br>**異界大王連招**：預先用 **Set 2** 放 **`龍捲風射擊`**（或換 **`希望之焰 The Flame of Hope`** 放 **`熾熱漩渦 Blazing Vortex`**）＋ 掛 **`冰凍印記 (Set 2)`** → 切 Set 1 開 **`冰尖箭矢 (Ice-Tipped Arrows)`** → 連射 **`冰霜射擊`** 直到王被**凍結** → 確認場上仍有龍捲風/熾熱漩渦 → **`彈幕` → 完美 `狙擊`** 一箭帶走！<br>*(Uber 終局神裝後可直接拎走 `狙擊`，進化成**單鍵 `冰霜射擊` 刷圖兼秒王**！)* |

---

## 三、異界技能寶石連線與優先次序（Fubgun Hybrid Swap · 120 精魂）

> ⚠️ **硬性提醒**：
> - **6 連優先次序**：`狙擊 (Snipe)` ＞ `冰霜射擊 (Ice Shot)` ＞ `冰霜之捷 (Herald of Ice)`
> - **品質 (20% Quality) 優先次序**：`冰凍印記` ＞ `冰霜之捷` ＞ `狙擊` ＞ `冰霜射擊`（另 **`鬼魂之舞 (Ghost Dance)` 必須 20% 品質！**）
> - **千萬唔好用 `元素武裝 III (Elemental Armament III)`，只用 Level II (`元素武裝 II`)！**
> - 打巔峰大王 (Pinnacle Boss) 時，把 `冰霜射擊` 嘅 `分裂 (Fork)` 換成 **`凍結 (Freeze)`**！
> - **精魂配置（預設 120 精魂，項鍊至少需要 +30 精魂）**：`冰霜之捷 (30)` ＋ `鬼魂之舞 (30)` ＋ `幻影弓手 (60)`。若你有 **150 精魂**，可把 `冰尖箭矢`（或 `幻影弓手`）換成 **`風舞者 (Wind Dancer)`** 增防或 **`戰鬥狂怒 (Combat Frenzy)`** 補 1 粒狂怒球 (+20% 狙擊傷)。

| # | 技能名稱 | 武器組 / 精魂 | 核心輔助連線（按優先順序排列，未滿 6 連刪最後一粒！） |
| :---: | :--- | :---: | :--- |
| 1 | **冰霜射擊 (Ice Shot)** | **Set 1** | `元素武裝 II`、`寒冰咬噬 II (Ice Bite II)`、`疾速攻擊 II`、`分裂 (Fork)` *(打王換 `凍結 Freeze`)*、`重型投射物 II (Heavy Projectiles II)` |
| 2 | **狙擊 (Snipe)** | **Set 1** | `元素武裝 II`、`集中效應 (Concentrated Area)`、`元素專注 (Elemental Focus)`、`機會之窗 II (Window of Opportunity II)`、`重型投射物 II` |
| 3 | **熾熱漩渦 (Blazing Vortex)** *(由 `希望之焰` 賦予)* | **Set 2** | `多重射擊 II (Multishot II)`、`冷卻恢復 II`、`耐久 II (Durability II)`、`集中效應` *(前期未有希望之焰前用 `龍捲風射擊 Tornado Shot`)* |
| 4 | **冰尖箭矢 (Ice-Tipped Arrows)** | **Set 1** | `範圍擴大 II (Magnified Area II)`、`元素武裝 II`、`短引信 I (Short Fuse I)`、`遠射 II (Longshot II)` |
| 5 | **冰凍印記 (Freezing Mark)** | **Set 2** | `激勵 (Innervate)`、`充能印記 (Charged Mark)`、`永恆印記 (Eternal Mark)`、`延長持續時間 II` |
| 6 | **彈幕 (Barrage)** | **Set 1** | `冷卻恢復 II`、`永續充能 (Perpetual Charge)`、`快速施法 II (Rapid Casting II)` |
| 7 | **冰霜之捷 (Herald of Ice)** | **精魂 30** | `範圍擴大 II`、`元素武裝 II`、`遠射 II`、`冰冷調諧 (Cold Attunement)`、`元素專注` |
| 8 | **鬼魂之舞 (Ghost Dance)** *(必 20%Q)* | **精魂 30** | `冷卻恢復 II` |
| 9 | **幻影弓手 (Mirage Archer)** | **精魂 60** | `冰霜射擊`、`元素武裝 II`、`審慎 (Deliberation)`、`重型投射物 II`、`冷卻恢復 II` |
| 10 | **幻影銳眼 (Mirage Deadeye)** | **4 昇自帶** | `冰霜射擊`、`元素武裝 II`、`重型投射物 II`、`審慎`、`冷卻恢復 II` |

---

## 四、昇華順序、Hybrid 防禦轉型與回藍方案

### 🏛️ 銳眼 (Deadeye) 4 試煉昇華順序
1. **`近距投射物專精 (Projectile Proximity Specialisation · Point Blank)`** — 近中距離海量更多傷害，開荒秒王必先點。
2. **`無盡彈藥 (Endless Munitions)`** — 額外投射物，清圖覆蓋與冰爆連鎖大幅質變。
3. **`聚風 (Gathering Winds)`** — 順風 (Tailwind) 疊滿提供極致跑速、攻速與閃避手感。
4. **`幻影銳眼 (Mirage Deadeye)`** — 異界終局多一隻 6 連冰霜射擊分身同步轟炸！

### 🛡️ 異界防禦核心：Hybrid Swap（高 ES 頭 ＋ 高閃避胸 ＋ 鬼魂之舞）
- **頭盔 (`450–500+ ES`)**：配合天賦大點 **`詭計面具 (Subterfuge Mask)`**（頭盔 ES 轉海量閃避），單件撐起半條防禦線（順手補智慧 `INT`）。
- **胸甲 (`極致純閃避`)**：配合天賦 **`野獸之皮 (Beastial Skin)`** ＋ 插 **`高階鋼鐵符文 (Greater Iron Rune)`**，最大化閃避率。
- **護盾回復**：**`鬼魂之舞 (Ghost Dance)`（務必 20% 品質）** 係你唯一嘅 ES 回復引擎，閃避愈高＋頭盔 ES 愈高就愈硬！
- **基礎門檻**：火冰電抗 **75% 滿**、混沌抗 **30–50%**、**敏捷到 `161 Dex` 後剩餘屬性點全改點力量 (`STR`) 撐血**；箭袋有投射物速度時必點 **`羽箭 (Feathered Fletching)`**；有餘力可堆 **100% 稀有度 (Rarity)** 提升打寶效率。
- **項鍊塗油 (Anoint)**：輸出揀 **`磨利之刃 (Honed Blade)`**（終局想多 1 個珠寶孔可改塗 `Zarokh's Gift`）。

### 💧 弓手回藍 3 大對策（必讀！）
> ⚠️ **先插 1 粒帶 `擊殺回復 2% 魔力 (2% Mana on Kill)` 嘅珠寶！**（因為冰霜射擊主玩元素傷，**物理偷魔係廢詞**！）
1. **最省點法**：一枝洗出「回復量提升」嘅普通藍水 ＋ 1 粒 `2% 擊殺回魔` 珠寶，日常刷圖打王完全夠用。
2. **天賦補救**：花 3 點天賦點出 **`保守施法 (Conservative Casting)`**。
3. **精魂永動機**：把 `風舞者` 換成 **`魔力痕跡 (Mana Remnants)`**（串 `和諧痕跡 II` ＋ `痕跡效能 III` ＋ `卡塔爾的恢復 Khatal's Rejuvenation`；用卡塔爾需搭 `Dialla's Desire` 或點 1 點捷保留）。

---

## 五、異界裝備詞綴、核心暗金與 4 大部位手工製作教學

### 🎯 裝備優先詞綴與核心暗金
- **主手弓 (`Set 1`)**：最高元素／物理總 DPS 弓，插 **`高階鋼鐵符文 (Greater Iron Rune)`**（開荒順位：`%物理` ＞ 冰火電/物理點傷 ＞ 攻速 ＞ `+投射物等級`；開荒期暴擊係廢詞）。
- **副手弓 (`Set 2`)**：**`希望之焰 (The Flame of Hope)`**（Lv 50 暗金，取代 `龍捲風射擊`，專放 `熾熱漩渦` ＋ `冰凍印記`）。
- **箭袋**：`+投射物技能等級` ＋ 冰/電/火點傷 ＋ 弓傷／投射物速度 ＋ 攻速（理想湊齊 3–4 條）。
- **項鍊**：**至少 +30 精魂** ＋ `+投射物等級` ＋（轉暴擊後補雙暴）＋ 屬性/抗性。
- **戒指 / 手套**：高**冰冷／物理攻擊點傷** ＋ 攻速（手套）＋ 血量/抗性（記得**偷取詞係廢詞**）。
- **腰帶 / 鞋子**：鞋必追**最高移動速度**（開荒期藍裝跑速鞋都贏無跑速黃鞋！）＋ 血抗；腰帶補血/力/抗，終局換 **`獵首 (Headhunter)`**！
- **珠寶**：攻擊傷、元素傷、跑速、箭袋加成、投射物傷、攻速、**必備 1 條 `2% 擊殺回魔`**；終局必插雙「獲得額外傷害」嘅 **`井之心 (Heart of the Well)`**。

### 🛠️ Fubgun 1.0 四大部位手工製作 SOP
1. **🏹 做弓（ilvl 75 `Obliterator Bow` 或 `Warmonger Bow`）**：
   - ① 買或蛻變/增幅洗出**高 `% 物理傷害`**底材（記得先增幅滿 2 詞）。
   - ② 用 **`高階磨損精髓 (Greater Essence of Abrasion)`** 鎖定 T3 物理點傷。
   - ③ 用 **`左旋死靈預兆 (Sinistral Necromancy)` ＋ `顎骨 (Jawbone)`** 揭露前綴高階元素點傷（**冰冷最佳**；視市價可搭深淵迴響）。
   - ④ 用 **`高階/完美崇高石` ＋ `高階崇高預兆 (Omen of Greater Exaltation)`** 補滿最後 2 條詞綴。
2. **🎯 做箭袋（ilvl 75）**：
   - **平價版**：完美蛻變/增幅出 2 條好詞（前綴點傷/弓傷 ＋ 後綴 +1/暴/攻速）→ 完美富豪賭第 3 詞（壞詞可用高階混沌賭 1/3 救）→ **`右旋死靈 (Dextral Necromancy)` ＋ 顎骨**（3 GG 詞再配深淵迴響）→ 完美崇高＋雙崇高預兆收尾。
   - **頂配破裂版**：中 `+2等級/暴`＋`T1 點傷` 後顎骨後綴拼 1/3 **破裂 (Fracture)** → 若裂中點傷，前綴崇高 1 詞後用 **`歇斯底里精髓 + 左旋結晶精髓`** 100% 必出弓傷前綴 → 完美崇高賭最後前綴唔中命中 → 5 GG 詞後用迴響＋光明預兆洗最後一條後綴出暴/攻速。
3. **📿 做項鍊（ilvl 80 或 ilvl 82 出 T1 抗性 · 穩定但偏貴）**：
   - ① 買或自己破裂一條 **`+3 投射物等級`** 項鍊 → 剝離到只剩 2 詞（破裂＋隨機）。
   - ② 混沌石洗到出 **T1 或 T2 精魂 (Spirit)**。
   - ③ `右旋崇高 (Dextral Exaltation)` ＋ 1 崇高加一條後綴 → 用 **`右旋結晶 (Dextral Crystallisation)` ＋ `強化精髓 (Essence of Enhancement)`**。
   - ④ 塗滿 20% 想要嘅元素催化劑 (`Tul / Xoph / Esh`) → 用 **`完美崇高` ＋ `右旋崇高` ＋ `催化崇高 (Catalysing Exaltation)`** 高機率中抗性（中咗就重複一次！唔中好詞就剝離或鎖骨＋右旋死靈＋光明預兆清走再嚟）。
   - ⑤ 最後用 `鎖骨 (Collarbone) + 深淵迴響 + 光明預兆` 揭出最後一條理想前綴。
4. **🪖 做高 ES 頭盔（ilvl 78 · 詭計面具核心）**：
   - **平價穩陣法**：洗出 **T1 `+最大 ES`** → 用 **`高階強化精髓 (Greater Essence of Enhancement)`** → **`左旋死靈` ＋ `保存肋骨 (Preserved Rib)`** 揭出任何複合 `%ES` → 用完美/高階崇高補滿後綴 → **先打好插槽**，最後用 **`瓦爾灌注器 (Vaal Infusers)`** 提上限（有機會腐化但唔會變廢！）。
   - **拚三 T1 前綴法**：洗出 T1 `%ES` 或 `+ES` → 若另一詞好（抗/暴/稀有度）用抗性或稀有度精髓 → `左旋死靈 + 保存肋骨` → 中 T1–T3 複合前綴用深淵迴響拚高階 → 瓦爾灌注器收尾。

---

## 六、Fubgun 指定章節永久任務獎勵

| 章節任務 | 推薦選擇 |
| :--- | :--- |
| **Act 2 泰坦山谷獎章 (Medallion)** | **30% 護符充能獲得 ＋ +1 護符欄位** |
| **Act 3 毒液墓穴藥劑 (Venom Draught)** | **★ 25% 暈眩門檻 (`Stun Threshold`)** |
| **Act 4 鯊魚鰭 (Great White One)** | **+30% 全域護甲、閃避與能量護盾** |
| **Act 4 亡者大廳 (Halls of the Dead)** | **Tawhoa +5 敏｜Tasalio +5% 冰抗｜Ngamahu +5% 火抗｜部落醫藥 +30% 全域防禦** |
| **Act 4 廢棄監獄正義女神** | **30% 藥劑生命回復 (`Life Recovery from Flasks`)** |
