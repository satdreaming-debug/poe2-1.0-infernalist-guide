# 🔥 Path of Exile 2 (1.0) 煉獄使者 Infernalist 開荒全攻略

> **適用版本：** Path of Exile 2 Version **1.0.0 — Conquerors of Wraeclast（瓦爾克拉斯征服者）**
> **開服時間：** 2026-12-11 11:00 AM PST（**香港／台灣時間 2026-12-12 凌晨 3:00 UTC+8**）
> **主要追蹤來源：** [Mobalytics PoE 2](https://mobalytics.gg/poe-2)（[Infernalist Builds Hub](https://mobalytics.gg/poe-2/builds/infernalist)）｜**最後同步：** 2026-12-11
> **互動網頁版（GitHub Pages）：** 直接打開 `index.html`（零外部依賴，支援深淺色切換、自動儲檔 Act 1–6 Checklist 同商人 Regex 一鍵複製！）

---

## 目錄

0. [🎮 PS5 玩家專屬快速上手指南（手把鍵位／中文商店／同步過濾器）](#0--ps5-玩家專屬快速上手指南手把鍵位中文商店同步過濾器)
1. [1.0 煉獄使者昇華全面重製 & Undead 標籤改動](#1-10-煉獄使者昇華全面重製--undead-標籤改動)
2. [三大開荒流派：技能連線、昇華順序與操作循環](#2-三大開荒流派技能連線昇華順序與操作循環)
3. [Act 1–6 全章節永久獎勵 Checklist](#3-act-16-全章節永久獎勵-checklist)
4. [開荒商人 Regex、詞綴優先順序、通貨守則與 1.0 緋紅鐵鍛造](#4-開荒商人-regex詞綴優先順序通貨守則與-10-緋紅鐵鍛造)
5. [Conquerors of Wraeclast 攻城／陣營／NPC 指揮官 & 75 點異界圖譜](#5-conquerors-of-wraeclast-攻城陣營npc-指揮官--75-點異界圖譜)
6. [1.0 天賦樹點法路線 & 四階段裝備升級建議（拓荒 ➔ 畢業）](#6-10-天賦樹點法路線--四階段裝備升級建議拓荒--畢業)

---

## 0. 🎮 PS5 玩家專屬快速上手指南（手把鍵位／中文商店／同步過濾器）

* **手把最啱流派：** **流派 A（純召喚軍團）** 係 PS5 DualSense 開荒體驗最舒服嘅選擇——3 隻地獄犬＋骷髏＋惡魔大法師會自動鎖怪同自動丟詛咒，你只需推左菇走位＋按 `○` 翻滾閃招！
* **點開技能欄塞輔助寶石：** 按 PS5 手把 `Options` ➔ 揀「**技能**」，先裝主動技能，再喺右邊圓形插槽放入攻略入面嘅輔助寶石。
* **點睇永久獎勵地圖：** 按手把**觸控板**打開世界地圖，見到灰色未打剔嘅骷髏／加號就代表仲有精魂或天賦點未執。
* **PS5 同步 FilterBlade 掉落過濾器（3 步搞掂）：**
  1. 用手機或電腦去 `pathofexile.com`，揀 **PlayStation 帳號**登入。
  2. 去 **Item Filters**（或 FilterBlade）追蹤 **NeverSink** 嘅 PoE 2 過濾器（開荒揀 Semi-Strict，異界改 Strict）。
  3. 返 PS5 遊戲內「**設定 ➔ 遊戲 ➔ 物品過濾器**」揀番佢就會自動同步！
* **PS5 中文介面商店搜尋：** 玩繁體中文版時商店只認**中文詞**（英文 Regex 搜唔到），直接打 2–4 個字最快：`移動速度`、`精魂`、`召喚物`、`技能等級`、`最大魔力`、`抗性`、`品質`。屋企有 USB／藍牙鍵盤亦可以直接插 PS5 打字逛市集！

---

## 1. 1.0 煉獄使者昇華全面重製 & Undead 標籤改動

1.0 版本對女巫昇華 **煉獄使者（Infernalist）** 進行咗幾乎「打掉重練」級別嘅全面重製，同時引入嚴格嘅 `Undead`（不死生物）標籤分流，玩開 EA 嘅玩家**千祈唔好照搬舊版抄功課**！

### 1.1 昇華核心改動總覽

| 昇華節點 | 1.0 最新機制 | 實戰影響 & 注意位 |
| :--- | :--- | :--- |
| **Loyal Hellhound → Loyal Pack** | 先點出忠誠地獄犬，後續新節點 **Loyal Pack** 額外給予 **+2 隻 Infernal Hounds**（總計 3 隻）。地獄犬唔再當一般 Companion 處理，新增**手動衝鋒自爆指令**。 | 召喚流開荒前期戰力直接起飛！3 隻狗坦怪＋掛點燃＋手動引爆破精英防線，前期推圖爽到震。 |
| **Vassal of K'Tash** | 賦予全新技能 **Summon Demon Magus（召喚惡魔大法師）**，可自動復活，並能**直接施放你鑲嵌落去嘅法術**。 | 變相多一隻移動式自動法術炮台／工具人！可以幫你自動上詛咒、曝露、造屍或者補輔助傷害，極度解放操作。 |
| **Infernal Covenant（三選一契約光環）** | 持續消耗資源換取強力範圍增益：<br>• **Covenant of Beidat**：持續扣魔，施放時**獻祭全部 Undead 召喚物**換取 *Tribute of Beidat*（大幅法術增傷＋擊殺回魔）<br>• **Covenant of Ghorr**：持續扣血，定期召喚 Withering Bloatflies，提供 DoT 增傷＋範圍內擊殺回血<br>• **Covenant of K'Tash**：純強化召喚軍團輸出同兇猛度 | 睇清楚自己條路線揀契約！純招流千祈咪點錯 `Covenant of Beidat` 一鍵殺晒自己啲骷髏。 |
| **新版 Pyromantic Pact** | 徹底重製做**「火系大法師（Fire Archmage）」**！唔再將魔力條變成自爆 Infernal Flame；改為非引導法術按最大魔力額外耗魔，並按**當前魔力附加巨額額外火焰傷害**；處於 **High Mana（高魔力）** 狀態時，額外耗魔同額外火傷**雙倍**！ | 1.0 暴擊大砍後最吃香嘅法師核彈引擎！堆魔力＋回魔就可以穩定打爆紅圖同 Boss。 |
| **Beidat 三件套（33% 血量保留）** | `Beidat's Gaze`（血換最大魔力）、`Beidat's Hand`（血換最大 ES）、`Beidat's Will`（血換最大精魂）由以前保留 25% 血量**上調至每點保留 33% 最大生命**。 | • 點 1 個：剩 **67%** 血（穩健）<br>• 點 2 個：剩 **34%** 血（直接踩中 **Low Life 低血**門檻，但容錯率極低，必須配高 ES）<br>• 點 3 個：剩 **1%** 血（極限 ES 玩法，開荒切忌亂點！） |
| **Demonic Possession → Mastered Darkness** | 維持惡魔形態變身核心，點出 **Mastered Darkness** 後解除 Demonflame 層數上限，疊越高層數法傷同施法速度越誇張，但持續掉血亦會幾何級飆升。 | 配合高回血／Recoup 撐住掉血線，係目前天花板最高嘅法術刷圖引擎之一。 |
| **已移除舊節點** | ❌ **Bringer of Flame**（全員全域傷害均可點燃）<br>❌ **Grinning Immolation**<br>❌ **Seething Body** | 舊版「無腦冰／電／物傷靠 Bringer of Flame 全部變超高點燃」玩法**正式宣告完結**，1.0 玩點燃要乖乖回歸火傷＋異常狀態投資。 |

### 1.2 `Undead` 標籤大改動（必讀避坑！）
* **明確劃分不死族：** 1.0 起只有 **骷髏（Skeletons）、殭屍（Zombies）、幽魂（Spectres）、Unearth 造出嘅骨魔** 具備嚴格 `Undead` 標籤。
* **天賦與增益分流：** 天賦樹上大批舊有不死系大點（例如 *Archon of Undeath*）而家**只對 `Undead` 有效**。
* **惡魔系唔受誤祭：** **Infernal Hounds（地獄犬）** 同 **Demon Magus（惡魔大法師）** 並**唔係 `Undead`**！好處係開 `Covenant of Beidat` 獻祭唔會炸死佢哋；壞處係點天賦時要分清楚「全域召喚傷（Minion Damage）」同「不死族限定（Undead Minion）」嘅分別。

---

## 2. 三大開荒流派：技能連線、昇華順序與操作循環

> 💡 **1.0 大環境 & Mobalytics 1.0 即時風向（2026-12-11 同步）：**
> * **Mobalytics 1.0 開荒評價：** 煉獄使者（Infernalist）於 *Conquerors of Wraeclast* 開荒榜位列 **A-Tier**（劇情開荒極穩、終局上限優秀）。
> * **Mobalytics 熱門變體補充：**
>   * **惡魔形態植物流（FunkehChicken）：** 除咗 `Entangle` + `Thrashing Vines` 清圖，單體打王強烈推薦補串 **`Bonestorm（骨刺風暴）`** 補爆發！
>   * **純召喚軍團（GL1TCH3D / AaronActionRPG）：** 除咗縱火骷髏／冰法，**`Skeletal Snipers（骷髏狙擊手）`** 亦係 1.0 Mobalytics 熱門開荒起手之一。
>   * **其他進階變體：** **`Beira's Anguish` 正義之火（Righteous Fire）燃燒流**（刷密集圖極爽），以及終局高造價 **`Auto Spark CoA Comet`**（kingkongor）。
> * 天賦樹上幾乎所有通用「增加暴擊率」同 CoC 都被大砍，開荒優先行召喚、魔力直傷或無上限惡魔形態。

---

### 流派 A：純召喚軍團（Loyal Pack + Demon Magus）— ⭐ 最穩陣開荒首選

* **適合邊類人：** 新手、手殘黨、想一邊飲茶一邊過 Act 1–6 同開荒紅圖嘅玩家。
* **昇華順序：**
  1. `Loyal Hellhound`（Act 2 首昇，即時多隻坦怪點燃狗）
  2. `Loyal Pack`（Act 3／二昇，變 3 隻地獄犬＋手動衝鋒自爆，清圖質變）
  3. `Vassal of K'Tash`（三昇，招出惡魔大法師幫手甩輔助法術）
  4. `Infernal Covenant (K'Tash)`（強化全團召喚物）*或* `Beidat's Will`（保留 33% 血量換巨量精魂塞更多骷髏）

* **核心技能連線（中文＋英文對照）：**
  * **主力清圖／打王（三揀一）：** 骷髏縱火者 `Skeletal Arsonists` *或* 骷髏狙擊手 `Skeletal Snipers`（Mobalytics 1.0 熱門開荒起手）*或* 骷髏冰霜法師 `Skeletal Frost Mages` — 串 **散射** `Scattershot` / **武術節奏** `Martial Tempo` / **狂噬（豢養狂熱）** `Feeding Frenzy` / **火焰灌注** `Fire Infusion`（冰法改冰霜灌注）
  * **前排＋爆發：** 狂怒之靈 `Raging Spirits (SRS)` — 串 **狂噬** `Feeding Frenzy` / `Minion Instability`（後期可轉純直傷）
  * **觸發火牆：** 烈焰之牆 `Flame Wall` — 串 **堡壘** `Fortress`（圓環圍牆）/ `Spell Cascade`
  * **召喚大法師（Vassal of K'Tash）：** 鑲嵌 **易燃詛咒** `Flammability` + **挖掘** `Unearth`（造骨怪補兵）*或* 火焰曝露，完全自動化！
  * **地獄犬群（Loyal Pack）：** 串 **元素軍隊** `Elemental Army`（降抗）／**肉盾** `Meat Shield`／**點燃擴散** `Ignite Proliferation`
  * **增傷奉獻：** 苦痛奉獻 `Pain Offering` — 串 **持續時間延長** `Persistence` + `Font of Rage / Inspiration`

* **實戰操作循環：**
  1. 見怪即落 **`Flame Wall`**（同時自動叫出滿頭 SRS 並幫骷髏投射物附加點火傷）。
  2. **`Demon Magus`** 會自動幫手丟詛咒同輔助法術。
  3. 遇到精英／Boss 插 **`Pain Offering`** 幫全軍團暴增傷害。
  4. 按下**地獄犬衝鋒自爆指令**收割殘血或炸穿精英護盾，自己專心走位避招！

---

### 流派 B：無上限惡魔形態植物流（Mastered Darkness + Entangle / Thrashing Vines）— ⚡ 刷圖最快天花板極高

* **適合邊類人：** 鍾意極速施法、滿畫面藤蔓爆破、識得控血線同玩 Recoup 回血機制嘅進階玩家。
* **昇華順序：**
  1. `Demonic Possession`（開局體驗惡魔形態，配高移速閃避衝刺）
  2. `Mastered Darkness`（解除 Demonflame 層數上限，傷害開始無上限起飛）
  3. `Altered Flesh`（20% 冰／電傷轉火傷、20% 物理轉混沌，大幅減輕暴斃風險）
  4. `Beidat's Hand`（33% 血換海量 ES，配合 ES Recoup 撐住高層數）

* **核心技能連線：**
  * **核心變身：** `Demon Form` — 串 `Second Wind` / `Ingenuity`（減冷卻，萬一斷層即刻再開）
  * **控場鋪地：** `Entangle`（纏繞藤蔓）— 串 `Magnified Effect`（範圍）/ `Persistence`（持續時間）/ `Arcane Tempo`（施法速度）
  * **主力爆破：** `Thrashing Vines`（鞭笞藤蔓）— 串 `Unleash`（釋放）/ `Concentrated Effect`（打王換）/ `Controlled Destruction`（1.0 暴擊大砍，改行純法傷＋高層數倍增最穩！）
  * **單體打王補強（Mobalytics FunkehChicken 推薦）：** `Bonestorm`（骨刺風暴）— 配合高層 Demonflame 施法速度，專門針對多階段單體 Boss 灌爆傷！
  * **生存輔助：** `Grim Feast`（收集殘片補 ES）/ `Vitality`（固定回血）/ `Temporal Chains`（減速怪物保命）

* **實戰操作循環 & 續航核心：**
  1. 開 **`Demon Form`** 開始疊 Demonflame 層數（每層加大量 More 法術傷害同施法速度）。
  2. 一邊用惡魔形態超遠距離閃避飛圖，一邊落 **`Entangle`** 鎖住怪群，再接 **`Thrashing Vines`** 覆蓋全畫面重疊鞭爆。
  3. **續航關鍵：** 裝備同天賦必堆 **Life Regeneration（秒回）**、**Life / ES Recoup（承受傷害補償）**（終局神器胸甲如 *Sacrosanctum*）。
  4. 當層數高到掉血速度快過回復時，**果斷提早取消變身重置層數**，飲水回滿再重新變身，切忌貪心燒死自己！

---

### 流派 C：烈焰契約堆魔力流（新版 Pyromantic Pact「火系大法師」）— 💥 1.0 新版王道法術核彈

* **適合邊類人：** 想試 1.0 最新重製技能、鍾意暴力單發／連發大火傷、熟悉 PoE 魔力流（Archmage）嘅玩家。
* **昇華順序：**
  1. `Pyromantic Pact`（1.0 重製核心：按當前魔力附帶巨額額外火傷，**High Mana 時雙倍！**）
  2. `Beidat's Gaze`（保留 33% 最大生命 → 換取巨額最大魔力上限，直接放大火傷倍率）
  3. `Covenant of Beidat`（配少量便宜骷髏／Unearth 骨怪，一鍵獻祭換法傷＋**擊殺回魔**，完美維持 High Mana！）
  4. `Altered Flesh`（穩健防禦）*或* `Beidat's Hand`（再壓 33% 血轉 ES，走雙保留高 ES 低血流）

* **核心技能連線：**
  * **主力輸出（二選一）：**
    * `Ember Fusillade`（餘燼齊射）— 串 `Unleash` / `Wildshards` / `Fire Penetration` / `Inspiration`（必串降魔耗，保住 High Mana 雙倍增傷！）
    * `Fireball`（火球）*或* `Arc / Spark`（靠新版 Pyromantic Pact 附帶巨量點火傷）— 串 `Scattershot` / `Arcane Tempo` / `Inspiration`
  * **輔助破防：** `Solar Orb`（烈日寶珠，掛火曝露）+ `Flammability`（降火抗）
  * **獻祭燃料（若點 Covenant of Beidat）：** `Unearth`（隨手造骨魔畀契約獻祭）
  * **精魂光環：** `Archmage`（如精魂與回魔夠撐）/ `Clarity`（回魔必開！）/ `Grim Feast`

* **實戰操作循環：**
  1. **黃金法則：死守 High Mana 區間！** 魔力低過高魔力門檻傷害直接少一半，所以唔好按死法術唔放手，要配合節奏停頓或飲魔藥。
  2. 清圖時用 **`Covenant of Beidat`** 靠擊殺回魔無限永動；打王前先放 **`Solar Orb` + `Flammability`** 降抗，確保滿魔狀態傾瀉全套 **`Ember Fusillade`** 一波帶走。
  3. 記得 Act 3 `Venom Draught` **必揀 +25% 魔力回復速度**，Act 4 `Eye of Hinekora` **必攞 +5% 最大魔力**！

---

## 3. Act 1–6 全章節永久獎勵 Checklist

> ✅ 建議直接打開同 repo 入面嘅 **`index.html`**，可以逐格剔選並自動儲存在瀏覽器（`localStorage`），推劇情唔會漏任何一點精魂或抗性！
> ⚠️ **提醒：** 劇情跌出嚟嘅技能書、頭骨、獎勵物品好多要**打開背包手動右鍵使用**先會生效！世界地圖上面**灰色未打剔嘅骷髏／加號圖示**代表你仲有永久獎勵未執！

### Act 1（奧格姆 Ogham）
- [ ] **Clearfell（清林）** — 擊殺 *Beira of the Rotten Pack* ➔ **永久 +10% 冰冷抗性**
- [ ] **Hunting Grounds（狩獵場）** — 擊殺 *The Crowbell* ➔ **+2 武器套組天賦點**
- [ ] **Freythorn（弗雷索恩）** — 擊殺 *The King in the Mists（迷霧之王）* ➔ **永久 +30 最大精魂**（必打！召喚／光環核心）
- [ ] **Ogham Farmlands（奧格姆農地）** — 搵 *Una's Lute* 交任務 ➔ **+2 武器套組天賦點**
- [ ] **Ogham Manor（奧格姆莊園）** — 擊殺 *Candlemass, The Living Rite* ➔ **永久 +20 最大生命**
- [ ] **★ 新賽季必做（Act 1 早期）** — 救出 **Varric** 解鎖 *Conquerors of Wraeclast* 軍隊與攻城系統

### Act 2（瓦斯提里 Vastiri）
- [ ] **Keth（凱斯）** — 擊殺 *Kabala, Constrictor Queen* ➔ **+2 武器套組天賦點**
- [ ] **Valley of the Titans（泰坦山谷）** — 收集 *Kabala Clan Relic*（Keth）＋ *Sun Clan Relic*（Bone Pits）放入遺物祭壇 ➔ **永久 +1 護符欄** ＋ **可切換獎勵**（`+30% 護符充能獲取` 或 `+30% 護符持續時間`）
- [ ] **Deshar（德沙爾）** — 搵 *Final Letter* 交俾 Ardura Caravan 嘅 Shambrin（*Tradition's Toll*）➔ **+2 武器套組天賦點**
- [ ] **The Spires of Deshar（德沙爾尖塔）** — 互動 *Sisters of Garukhan* 祭壇 ➔ **永久 +10% 閃電抗性**

### Act 3（瓦爾叢林 Utzaal / Vaal）
- [ ] **Jungle Ruins（叢林遺跡）** — 擊殺 *Mighty Silverfist* ➔ **+2 武器套組天賦點**
- [ ] **The Azak Bog（阿扎克沼澤）** — 擊殺 *Ignagduk, the Bog Witch* ➔ **永久 +30 最大精魂**（必打！）
- [ ] **Venom Crypts（劇毒墓穴）— ⚠️ 不可逆選擇！** 交屍蛇毒液任務 `Venom Draught` 三選一：
  - `Venom Draught of Mana`：**+25% 魔力回復率**（👉 **烈焰契約魔力流必揀！**）
  - `Venom Draught of the Veil`：**+30% 元素異常門檻**（👉 **召喚流／惡魔形態防冰凍首選**）
  - `Venom Draught of Stone`：**+25% 暈眩門檻**（近戰／低血護甲流考慮）
- [ ] **Jiquani's Machinarium（吉卡尼機械廠）** — 擊殺 *Blackjaw, the Remnant* ➔ **永久 +10% 火焰抗性**
- [ ] **Aggorat（阿戈拉特）** — 搵 *Sacrificial Heart* 並喺祭壇獻祭 ➔ **+2 武器套組天賦點**

### Act 4（卡魯群島 Ngamakanui）
- [ ] **Isle of Kin（親族之島）** — 擊殺 *The Blind Beast（盲眼巨獸）* ➔ **+2 武器套組天賦點**
- [ ] **Whakapanu Island（瓦卡帕努島）** — 擊殺 *Great White One* 攞 *Shark Fin* 交俾 Ngakanu 嘅 Kaimana（*Tribal Medicine*）➔ **部落藥劑永久防禦 Buff**（按流派揀全域防禦／元素減傷）
- [ ] **Eye of Hinekora（海尼科拉之眼）** — 行到 *Silent Hall* 對 Navali 遺體致敬（Pay Respects）➔ **永久 +5% 最大魔力**（烈焰契約必執！）
- [ ] **Halls of the Dead（亡者大廳）— ⚠️ 三項不可逆紋身選擇！** 完成三神試煉（揀完冇得改）：
  - *Ngamahu's Test*：`+5 力量` 或 **`+5% 火焰抗性`**
  - *Tasalio's Test*：`+5 敏捷` 或 **`+5% 冰冷抗性`**
  - *Tawhoa's Test*：`+5 智慧` 或 **`+5% 閃電抗性`**
  - 👉 *煉獄使者建議：開荒唔夠抗性優先揀三元素抗性；若走魔力／ES 流唔缺抗性，Tawhoa 可考慮 +5 智慧。*
- [ ] **Abandoned Prison（廢棄監獄）** — 互動 *Goddess of Justice* 祭壇 ➔ **可隨時返嚟切換**：`+30% 生命藥劑回復量`（惡魔形態推）或 `+30% 魔力藥劑回復量`（烈焰契約推）

### Act 5–6（奧瑞亞斯 Oriath — 1.0 全新終章須知！）
- [ ] **過渡章節（Interludes）已完全移除：** 舊版過渡區獎勵已整合進 Act 5–6 與主線流程，正常推完 6 章即可湊齊全套 **+100 精魂** 與 **24 點武器套組天賦點**。
- [ ] **24 張新圖、18 隻多階段 Boss：** 奧瑞亞斯面對暮光教團（Twilight Order）同巨獸（The Beast），物理＋混沌＋混合元素爆發極痛。
- [ ] **進 Act 5 前防禦檢查線：**
  - 三元素抗性盡量貼近 **75%**（每推一章抗性懲罰更重，千祈唔好負抗硬撼王）。
  - 善用 1.0 擴充到最多 **6 格嘅護符（Charms）**，至少配齊 **解冰凍＋解流血＋防暈眩／混沌抗**。
  - 每次暴斃即刻打開 1.0 新功能 **死亡回放（Death Recap）** 睇清死因（係流血、火地面定混沌傷）。
- [ ] **地圖圖示掃盲：** 每清完一個大區都開大圖（`U`）檢查有冇漏打灰色骷髏／寶箱／支線 NPC，順手清埋沿途 Varric 軍隊戰役儲物資迎接終局！

---

## 4. 開荒商人 Regex、詞綴優先順序、通貨守則與 1.0 緋紅鐵鍛造

### 4.1 開荒商人快速篩選（PS5 繁中短詞 ＋ PC 英文 Regex）
> 💡 **PS5 繁中玩家**直接打「PS5 繁中短詞」嗰欄（只需 2–4 個中文字）；**PC／英文介面玩家**可直接用 `index.html` 一鍵複製 50 字元以內 Regex：

| 用途 | 🎮 PS5 繁中超短詞 | 💻 PC 英文 Regex | 搵緊乜？ |
| :--- | :--- | :--- | :--- |
| **通用開荒（移速鞋＋抗性／生命）** | `移動速度` / `最大生命` / `抗性` | `"movement speed\|maximum life\|resistance"` | 10%–30% 移速鞋、血量／抗性裝 |
| **純召喚（權杖精魂＋召喚等級）** | `精魂` / `召喚物` / `盟友` | `"minion\|spirit\|allies"` | 加召喚寶石等級權杖、額外精魂%、盟友傷 |
| **惡魔形態／魔力法師（法杖＋魔力）** | `技能等級` / `最大魔力` / `施法速度` | `"level of all\|maximum mana\|cast speed"` | +技能等級法杖／法器、施法速度、高魔力 |
| **保命防禦（ES＋血＋抗）** | `能量護盾` / `混沌抗性` | `"energy shield\|maximum life\|chaos res"` | 高護盾胸甲／頭盔、血量、混沌抗 |
| **執垃圾換通貨（插槽／品質分解）** | `品質`（或見帶孔白藍裝即買） | `"superior\|socket"` | 買品質裝／帶孔裝去分解拿磨刀石、護甲片、工匠石碎片 |

### 4.2 裝備詞綴優先順序對照表

| 部位 | 純召喚軍團 | 惡魔形態植物流 | 烈焰契約堆魔力流 |
| :--- | :--- | :--- | :--- |
| **主手／副手** | 權杖：`+召喚技能等級` > `%增加精魂` > `盟友傷害/攻速`；盾牌/法器補抗＋ES | 法杖/長杖：`+法術/物理/植物等級` > `法術傷害` > `施法速度`（注意變身時武器會暫時失效，但非變身過渡與屬性仍重要） | 法杖＋法器：`+火焰/全法術等級` > `最大魔力` > `魔力回復率` > `法術傷害` |
| **胸甲／頭／手** | 高 ES / 護甲基底 > 精魂（胸甲）> 最大生命 > 三元素抗性 | 高 ES＋**秒回 / Recoup** > 生命 > 三抗 > 混沌抗 | 高 ES＋**最大魔力** > 魔力回復率 > 三抗 > 混沌抗 |
| **鞋子** | **移動速度（必備！）** > 三抗 > 生命 / ES | **移動速度** > 秒回 > 三抗 > ES | **移動速度** > 最大魔力 > 三抗 > ES |
| **項鍊／戒指** | 項鍊必追 `+召喚等級` / `精魂`；戒指補三抗、屬性、稀有度 | 秒回、生命/ES Recoup、最大生命、抗性 | `+法術等級`、**最大魔力**、**魔力回復率**、三抗 |

### 4.3 開荒通貨守則（唔好亂燒錢！）
1. **蛻變石（Transmutation）＋增幅石（Augmentation）：** 劇情期大方用！見到好基底白裝（高移速鞋基底、高階權杖／法杖）即點，唔中直接賣店換金幣。
2. **富豪石（Regal）＋崇高石（Exalted）：** 劇情期**極度稀缺！** 只喺「已經有兩條神詞（例如 +2 技能等級＋高法傷，或者 20% 移速＋高抗）」先好點富豪／崇高；其餘一律留嚟去通貨交易所（Currency Exchange）直接買成品過渡裝！
3. **工匠石（Artificer's Orb）同符文：** 盡早喺主武器／高抗甲開孔插**抗性符文**補滿 75% 抗性，拆多餘帶孔藍黃裝就穩穩夠用。
4. **金幣（Gold）：** 開荒金幣用途優先順序：**洗點容錯（兜帽人） > 建設 Varric 軍隊／要塞 > 商店直買 Regex 篩出嚟嘅好黃裝 > 賭博武器／鞋子**。

### 4.4 1.0 緋紅鐵（Crimson Iron）鎖詞鍛造全解
1.0 *Conquerors of Wraeclast* 推出全新 **Forgemark（鍛印）重鑄系統**，係開荒期同半畢業期神級做裝工具！

* **三大鍛印材料（來自攻城要塞寶庫）：**
  * **緋紅鐵（Crimson Iron）：** 用於 **武器、箭袋**
  * **猩紅皮革（Scarlet Hide）：** 用於 **防具、腰帶**
  * **朱紅黃金（Vermilion Gold）：** 用於 **項鍊、戒指**
* **運作原理（精準洗垃圾詞＋永久鎖詞）：**
  1. 準備一件已經有好底子詞綴、但夾雜 1～2 條廢詞嘅黃裝（初階鍛印最高支援至 **物品等級 ilvl 64**，終局有更高階版本）。
  2. 右鍵使用 **Crimson Iron** 點落去，**指定標記（Forgemark）你想刪走嘅廢詞**。
  3. 攞去 **重鑄台（Reforging Bench）** 鍛造：系統會刪走被標記嘅廢詞，**隨機生成新詞綴，並即時永久破裂鎖定（Fractured）**！
* **⚠️ 必記鐵律與煉獄使者實戰策略：**
  * **每件裝備一世只可以 Forgemark 一次！** 鎖死咗就冇得再印，亦冇得用普通通貨洗走破裂詞。
  * **點用最抵？** 開荒執到把已經有 `+2/+3 技能等級` 但其他詞係垃圾（如近戰命中、物理偷血）嘅權杖／法杖，用緋紅鐵標走廢詞博中法傷／精魂／魔力並直接鎖詞，翻車都仲保留原條 `+技能等級` 唔會報廢！
  * **同血瓶（Bloodvials）分別：** 緋紅鐵係「隨機新詞＋永久鎖詞」；如果你想要特定陣營／職業專屬特效後綴，終局要農嘅係 **Bloodvials**（例如武器用 *Bloodvial of Komaki*）。

---

## 5. Conquerors of Wraeclast 攻城／陣營／NPC 指揮官 & 75 點異界圖譜

### 5.1 新賽季核心流程（由 Act 1 玩到終局）
1. **劇情期打底（Act 1–6）：** 救出 **Varric** 後，一路收集軍需物資（Supplies）同金幣，招募盾兵、弓手、騎士甚至戰象，打通 20+ 場賽季戰役，提前養好班底。
2. **終局揀陣營（三選一，可 8 小時冷卻切換）：**
   * **卡魯（Karui）：** 狂暴衝鋒、高爆發近戰突擊風格。
   * **艾茲麥（Ezomyte）：** 厚血防禦陣線、穩健城防工事風格。
   * **馬拉克斯（Maraketh）：** 沙漠機動戰術、高紀律遠程與騎兵風格。
   * 👉 *揀邊個？* 開荒初期最實際係**睇全服邊個陣營喺你想刷嘅圖區佔領最多城堡**，因為同陣營城堡直接係你嘅免費傳送出發點！
3. **建設個人要塞（Stronghold）：** 升級 20+ 種建築（兵營、軍需、科技等），提升兵種上限同個人終局收益。
4. **3 位 NPC 指揮官（Atlas Commanders — 掛機代刷神功能！）：**
   * 終局最多可以派 **3 位指揮官**，塞佢哋部隊同多餘嘅**換界石（Waystones）**，由系統即時幫你自動清異界地圖、推高塔同農資源！
   * 👉 *煉獄使者小貼士：* 自己專心推高階圖同打 Boss，把多出來嘅低中階換界石塞俾 3 位指揮官跑腿，資源同通貨收入直接多一截。
5. **全服 100 座城堡攻城戰：**
   * 全球同陣營玩家一齊打低敵對勢力城堡。**親手攻陷城堡**會獲得超高個人 **物品稀有度（IIR）加成** 同解鎖高收益特化地圖；同陣營全體亦會獲得被動光環＋開放該城堡做異界新起點。

### 5.2 1.0 全新 75 點異界圖譜（Atlas Passive Tree）
* **石板（Tablets）正式移除：** 唔使再煩邊張塔要插邊塊石板洗詞！所有地圖加料同收益權重已全面整合入新嘅 **75 點精簡異界天賦樹**、換界石詞綴同陣營城堡。
* **點樣攞點數？** 擊殺 **Precursor Fortress** 入面嘅地圖 Boss 並啟動 **Precursor Relays**，比舊版推進快得多、目標更清晰。
* **機制樞紐（Mechanic Hubs）：** 唔使再盲目開霧搵特定賽季機制，解鎖機制樞紐後可以直接傳送切入你鍾意嘅刷圖機制（例如裂痕、祭壇、探險等）。
* **可切換基石（Keystones）：** 核心基石支援彈性切換選項，隨時因應「拓荒缺圖（點換界石掉落率）」定「成型打寶（點稀有度／攻城寶庫／詞綴放大）」即時微調！
* **煉獄使者開荒 75 點分配建議：**
  1. **前 20 點：** 優先點滿**換界石（Waystones）掉落量＆階級提升**＋**陣營攻城物資／寶庫收益**（斷圖係開荒最大忌）。
  2. **21–50 點：** 按你流派強項直衝對應 **Mechanic Hub**（召喚／魔力流刷圖穩推 **Ritual / Breach / Conquerors 寶庫**，惡魔形態清圖快推 **Delirium / Breach**）。
  3. **51–75 點：** 補齊**地圖詞綴效果放大**、**Boss 掉落**與**高階鍛印／血瓶產出**，正式進入印鈔期！

---

## 6. 1.0 天賦樹點法路線 & 四階段裝備升級建議（拓荒 ➔ 畢業）

> ⚠️ **1.0 天賦樹三大必知前提：**
> 1. **珠寶插槽改位：** 1.0 起珠寶孔移咗去核心大點（Notables）後面，點珠寶孔前要先計過路點性價比。
> 2. **暴擊大砍：** 幾乎所有通用「增加暴擊率」天賦都被移除，開荒期**唔好強行行暴擊路線**。
> 3. **`Undead` 分流：** 純召喚要睇清節點係 `Minions`（全軍團含地獄犬／大法師都吃）定 `Undead Minions`（只吃骷髏／殭屍／幽魂／骨魔）。

### 6.1 三大流派天賦樹路線（女巫出門北區／左上為主）

| 階段 | ⭐ 純召喚軍團（Loyal Pack + Demon Magus） | ⚡ 無上限惡魔形態植物流（Mastered Darkness） | 💥 烈焰契約堆魔力流（新版 Pyromantic Pact） |
| :--- | :--- | :--- | :--- |
| **Lv 1–30<br>(Act 1–3)** | 女巫出門行純召喚傷＋召喚血量線，直衝 **`Relentless Fallen`**（召喚攻／施／跑速＋自己 +3% 移速）同復活加速圈。 | 出門行法術傷害＋施法速度＋範圍（AoE）線，用 Entangle + Thrashing Vines 順暢推圖。 | 出門行法術傷害＋火焰傷害＋最大魔力／回魔線，確保前期不斷藍。 |
| **Lv 31–65<br>(Act 4–6)** | 必點 **`Lord of Horrors`**（12% 召喚精魂保留效率）＋ **`Living Death`**（召喚物 +22% 全抗／+3% 最大抗），同步補北區大 ES 圈（**`Patient Barrier`**）。 | 拿到 `Mastered Darkness` 後全力轉點**續航與 Recoup**，必拿 **`Pliable Flesh`**（6% 受傷補償生命＋25% 補償加速）＋大量 ES 百分比與充能提前啟動。 | 拿到新版契約＋`Beidat's Gaze` 後，掃蕩全區**最大魔力 %、回魔率 %、智慧、降魔耗**節點，死守 **High Mana 雙倍火傷**。 |
| **Lv 66+<br>(異界終局)** | 補齊召喚攻速／傷害大點＋召喚珠寶；點 `Beidat's Will` 後全力衝高 ES 池（留意若轉 CI 唔好亂疊多點 Beidat 血保留）。 | 撐高 Life/ES Recoup、秒回、藥劑回復與技能持續／範圍，安全維持 80–150+ 層 Demonflame。 | 推薦走**高 ES＋雙保留流**（`Beidat's Hand`＋`Patient Barrier`＋`The Everlasting Gaze` 轉魔為 ES），魔力條留嚟維持 High Mana 核爆；若走 MoM 必須 5,000+ 魔力先考慮。 |
| **項鍊塗油<br>(Anoint)** | **恐懼領主** `Lord of Horrors`（孤立＋孤立＋怒意）或 **行屍走肉** `Living Death`（貪婪＋苦難＋厭惡） | **柔韌血肉** `Pliable Flesh`（貪婪＋厭惡＋孤立）或 **堅忍屏障** `Patient Barrier`（苦難＋孤立＋恐懼） | **堅忍屏障** `Patient Barrier`（苦難＋孤立＋恐懼）或高額魔力／回魔大點 |

---

### 6.2 四階段不同程度裝備建議

#### 階段 1：拓荒期（Act 1–6｜零成本／商店 Regex ＋ 自撿）
* **生存底線：** Act 5–6 前三元素抗貼近 **75%**、鞋子必帶 **15%–25% 移速**、開滿 **6 格護符**（解冰＋解流血＋防暈）。
* **純召喚：** 商店買任何 **`+1～+2 召喚等級`** 權杖＋高格擋／抗性盾；胸甲有精魂最好，否則高 ES／三抗。
* **惡魔植物：** **`+1～+2 法術／植物等級`** 法杖或長杖；首飾補血量、三抗與秒回。
* **烈焰契約：** **`+1～+2 火焰／全法術等級`** 法杖＋法器；全身見到 **最大魔力＋回魔率＋抗性** 即著。

#### 階段 2：初入異界期（白～黃圖 T1–T10｜低預算 1–20 Exalted ＋ 初階緋紅鐵 ilvl ≤ 64）
* **生存底線：** 滿三元素抗 75%、混沌抗 **≥ 0%**、有效血盾池 **3,000+**；善用攻城寶庫跌嘅初階鍛印鎖神詞！
* **純召喚：** **`+3～+4 召喚等級`** ＋ `%精魂` 黃權杖（或過渡用 **壕溝之音 `Trenchtimbre`** 鎚）；防禦神衣 **鬧鬼 殘破長袍 `Ghostwrithe`**（轉血為海量 ES＋混抗，前期極平又硬）或 **橡誓者 `Oaksworn`** 盾牌。
* **惡魔植物：** 過渡用 **鬧鬼 `Ghostwrithe`** 秒撐 ES，或高 ES＋秒回黃甲；戒指優先補秒回、血量、三抗。
* **烈焰契約：** 核心神項鍊 **永恆凝視 `The Everlasting Gaze`**（大量魔力＋回魔＋強化 ES 防禦）；配 **`+3～+4 火焰／法術等級`** ＋ 高魔力法杖。

#### 階段 3：紅圖成型期（T11–T15｜中預算：核心傳奇到位 ＋ 高階黃裝）
* **生存底線：** 三抗 75%（配 `Altered Flesh` 可拉高最大火抗）、混沌抗 **40%–75%**、有效血盾池 **6,000+**、雙 5 連／6 連齊全。
* **純召喚：** **`+4～+5 召喚等級`** ＋ `%精魂` ＋ 盟友光環權杖；換走鬧鬼改穿 **高 ES（600+）＋ 高精魂（50+）** 黃胸甲；頭盔追 **`+2 召喚等級`**、項鍊追 **`+2～+3 召喚等級`**＋精魂＋塗油 **恐懼領主**。
* **惡魔植物：** 核心成型傳奇胸甲 **神聖殿堂 烏鴉披肩 `Sacrosanctum`**（**Recoup 機制核心**，大幅推高安全 Demonflame 層數！）；頭手鞋追高 ES 底材＋30%–35% 移速＋混抗，戒指堆 Recoup 與秒回。
* **烈焰契約：** 法杖追 **`+4～+5 火焰／法術等級`＋高魔力＋法傷＋施速**；法器追 **`+2 法術等級`＋高 ES＋高魔力＋回魔**；防具全換純高 ES 底材（頭 350+ ES、甲 700+ ES）帶 T1–T2 魔力＋智慧，配合 **永恆凝視 `The Everlasting Gaze`** 輕鬆 8,000+ ES。

#### 階段 4：終局畢業期（T16＋攻城要塞王／終局 Boss｜高階鍛印 ＋ Bloodvials 血瓶）
* **生存底線：** 有效血盾池 **10,000+ ES**（或極限 Recoup 永動）、滿 75% 混抗／CI、全 6 連 20/20 寶石＋滿珠寶孔。
* **1.0 終局做裝公式：** 用高階 **Forgemark（緋紅鐵／猩紅皮革／朱紅黃金）** 破裂鎖定 T1 前綴（`+5 技能等級`、`T1 精魂%`、`T1 最大魔力`、`T1 ES%`），再刷陣營終局 **Bloodvials（血瓶，如武器用 *Bloodvial of Komaki*）** 換取專屬特效後綴！
* **各流派畢業目標：**
  * **純召喚：** `+5` 精魂光環權杖 ＋ `+3` 精魂項鍊 ＋ `+2` 高 ES 頭盔，全軍團無腦融化所有多階段王。
  * **惡魔植物：** 頂 roll **`Sacrosanctum`**（或極限高 ES＋Recoup 雙鎖詞黃甲）＋滿配 Recoup／法傷珠寶，穩定破百層 Demonflame 秒王。
  * **烈焰契約：** 5,000+ 最大魔力配極速回魔，全程 100% 覆蓋 **High Mana 雙倍火傷**，配頂級 **`The Everlasting Gaze`** 或 `+3` 魔力畢業黃項鍊一輪核爆收王。

---

## 🛠️ 本地預覽與 GitHub Pages 部署

本倉庫內建零外部依賴嘅互動網頁 [`index.html`](./index.html)：
- 支援 **深色／淺色模式** 切換（自動記憶偏好）
- 支援 **Act 1–6 永久獎勵 Checklist**（自動寫入瀏覽器 `localStorage`，支援進度條、篩選未完成項目及一鍵重設）
- 支援 **三大流派切換檢視**（昇華順序＋技能連線＋循環）
- 支援 **1.0 天賦樹點法路線 ＋ 四階段裝備升級表**（按流派／階段一鍵切換！）
- 支援 **商人 Regex 一鍵複製**（附 Toast 提示）
- 支援 **Beidat 33% 血量保留互動試算器**，即時睇清楚點 0／1／2／3 個 Beidat 節點會剩幾多血同有冇觸發低血！

只需於 GitHub Repository 的 **Settings → Pages → Build and deployment → Source: Deploy from a branch (`main` / `/ (root)`)** 啟用，即可零建置直接上線！
