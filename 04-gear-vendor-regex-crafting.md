# 04 — 開荒商人 Regex、裝備詞綴優先順序與 1.0 製作守則

每次升級返城都記得掃一次商人！POE2 商人嘅藍裝/黃裝係開荒最大戰力來源。

---

## 🔍 一、開荒商人篩選字串 (Vendor Regex) — 一鍵複製

打開城鎮商人介面，將下面成串字（**必須連同前後雙引號 `"`**）貼落搜尋欄，合用嘅裝就會自動發光！

### 1. 召喚軍團流 (Minion Army) 專用
```text
"level of all minion|spirit|movement speed|minion.*damage|to maximum life|to maximum energy|resist"
```
*(精簡版，如果遊戲搜尋欄有字數上限)*：
```text
"minion|spirit|ent spee|es to elem|all elem"
```

### 2. 惡魔形態植物流 / 物理法術流 (Demon Form Plants) 專用
```text
"spell damage|spell phys|level of all|ent spee|Life per enemy|ies to elem|life regen|to armour$|ed armour$|from Mana when used"
```

### 3. 烈焰契約堆魔力流 (Pyromantic Pact Mana) 專用
```text
"level of all|spell damage|cast speed|to maximum mana|mana regen|ent spee|es to elem"
```

---

## 🛡️ 二、各部位裝備詞綴優先順序

### A. 召喚軍團流 (Minion Army)
> **鐵則**：`+所有召喚技能等級 (+# Level of all Minion Skills)` 同 `精魂 (Spirit)` 遠比其他所有詞綴重要！寧願用一把白板詞綴但有 `+2 召喚等級` 嘅普通權杖，都好過一把靚詞綴但冇 `+等級` 嘅 Rattling Sceptre！

| 部位 | 優先詞綴順序 |
| :--- | :--- |
| **權杖 (Sceptre)** | `+# 所有召喚技能等級` > `% 增加精魂` / `+# 精魂` > `友軍造成增加傷害` > 攻速/施法速光環 |
| **頭盔 (Helmet)** | `+# 所有召喚技能等級`（**全遊戲最大單件增傷來源！**） > 能量護盾 (ES) / 生命 > 元素抗性 |
| **項鍊 (Amulet)** | `+# 所有召喚技能等級` > `+# 精魂` > 生命 / ES > 抗性 / 屬性 |
| **胸甲 (Body Armour)** | `+# 精魂`（或暗金 `Enfolding Dawn`） > 高能量護盾 (ES) / 生命 > 元素抗性 |
| **鞋子 (Boots)** | **`移動速度 (Movement Speed)`**（開荒必備！） > 生命 / ES > 抗性（終局換 `Bones of Ullr` 減精魂保留） |
| **副手 (Shield / Focus)** | 開荒推高格擋盾牌（生命/抗性/格擋）；後期可換 `Prism Guardian` 或 `+2 召喚等級` 高 ES 法器 |
| **戒指 / 手套 / 腰帶** | 補滿三元素抗性 (75%) > 生命 / ES > 力量/敏捷/智慧需求 > 召喚物詞綴 |

### B. 惡魔形態植物流 (Demon Form + Plants)
> **鐵則**：1.0 雖然將法杖最高等級由 `+6` 砍到 `+4`，但武器上嘅 `+# 法術/物理法術等級` 依然係最強增傷詞綴；開荒期記得留幾條 **每秒生命回復 (`Life Regeneration`)** 維持惡魔形態！

| 部位 | 優先詞綴順序 |
| :--- | :--- |
| **法杖 / 魔杖 + 法器** | `+# 所有法術 / 物理法術技能等級` > `% 法術/物理傷害` > `獲得額外元素傷` > 施法速度 |
| **項鍊 (Amulet)** | `+# 所有法術技能等級` > 力量/智慧 > 最大生命 > 生命回復 > 抗性 |
| **鞋子 (Boots)** | `移動速度` > 護甲 / ES > 最大生命 > 抗性 |
| **頭 / 胸 / 手 / 腰帶 / 戒指** | 補滿三抗 > 最大生命 > **生命回復 (`Life Regen`)** > 高護甲（終局胸甲換 `Reverie`，腰帶換高藥水回復 `Rawhide Belt`） |

---

## 🍷 三、藥水與符文開荒技巧

- **藥水升級**：每升 10–15 級記得檢查並更換高階血瓶/魔瓶。
- **⚠️ 藥水避坑詞綴**：千萬唔好洗到 / 用到 `"Removes 15% of Life/Mana Recovered from Mana/Life when used"`（飲血扣魔 / 飲魔扣血），極易害死自己！
- **符文 (Runes)**：
  - **防具插槽**：開荒有洞就直接插 **低階抗性符文**（例如 `Lesser Desert Rune` 補火抗、冰抗、電抗）過章節王，唔使慳！
  - **法術武器**：插 `Storm Rune` 等增傷符文。
  - **召喚權杖**：中後期插 `Primate Talisman`。
  - **終局調抗性神器**：利用 `Blazing / Chilling / Crackling / Void Flux` 幫高抗裝備轉換抗性類型，輕鬆湊滿 75% 三抗。

---

## ⚒️ 四、開荒通貨使用守則（邊啲隨便用？邊啲一定要留？）

| 通貨名稱 | 開荒期用法建議 |
| :--- | :--- |
| **蛻變石 (`Orb of Transmutation`)**<br>**增幅石 (`Orb of Augmentation`)** | **隨便用！** 執到好基底藍裝（權杖/魔杖/鞋/戒指/藥水）即刻點，追 `+技能等級`、`精魂`、`移速`、`抗性`。 |
| **富豪石 (`Regal Orb`)**<br>**精華 (`Essences`)** | **留少少做武器！** 永遠留最少 1 粒富豪石俾下把 `+等級` 藍武器升級；法術流記得儲 `Essence of Sorcery / Alacrity / Seeking`。 |
| **點金石 (`Orb of Alchemy`)** | **放心用！** 適合點低級白底戒指/項鍊補抗性同屬性，或者缺武器時搏一搏。 |
| **工匠石 (`Artificer's Orb`)** | 優先幫當前裝備緊嘅武器開洞；防具只有差少少抗性打王時先幫靚黃裝開洞。記得拆解有洞白/藍裝賺碎片！ |
| **崇高石 (`Exalted Orb`)** | **半留半用**。開荒打到 1–2 粒崇高石，喺市集直接買 `+2 召喚頭盔`、`Enfolding Dawn`、`Bones of Ullr` 或 `Reverie`，回報遠高過自己亂點裝備！ |
| **混沌石 (`Chaos Orb`)**<br>**神聖石 (`Divine Orb`)**<br>**剝離石 (`Orb of Annulment`)** | **章節絕對唔好用！** 全部儲起去交易市集買核心裝，1 粒 Divine 通常足夠幫你買齊整套 T15 起手裝。 |
| **機會石 (`Orb of Chance`)** | **留起佢！** 惡魔形態流專門留嚟點白色 **`Shaman Mantle`** 賭暗金胸甲 `Reverie`。 |
| **玻璃彈珠 (`Glassblower's Bauble`)** | 惡魔流留到終局換 `Reverie` 砌終極血瓶時用。 |

---

## 🩸 五、1.0 新賽季專屬製作：緋紅鐵 (`Crimson Iron`) & 血瓶 (`Blood Vials`)

1. **緋紅鐵重鑄 (`Crimson Iron` + `Reforging Bench`)**：
   - 喺 Act 3 解鎖重鑄台後，可以用新賽季掉落嘅 **緋紅鐵** 揀選裝備上**一條垃圾詞綴替換成一條隨機新詞綴**。
   - **重要機制**：替換出嚟嘅新詞綴會變成 **鎖定詞綴 (`Fractured`)**，永久固定唔會再被洗走，而且**每件裝備只可以緋紅鐵重鑄一次**！
   - **開荒神用法**：搵到一件已經有 2–3 條靚詞綴（例如 `+等級` + `精魂`）但夾雜一條廢詞綴嘅裝，拎去重鑄把廢詞綴換走兼搏鎖一條好詞綴！
2. **終局血瓶 (`Blood Vials`)**：
   - 異界終局掉落嘅新賽季製作通貨，可以**定向將特定詞綴重鑄落指定部位裝備**上（例如定向做極品戒指/防具）。
