# Lily Skills — Palantir Foundry 的簡單小幫手

9 個小型 Claude Code Skills,涵蓋 Palantir Foundry 專案的規劃、建置、檢查、測試與文件。每個 skill 只做一件事,名稱一看就懂,內容一分鐘內讀得完,而且都能單獨使用。

[English](./README.md) | **繁體中文**

---

## 前置需求

- 適用於 AI FDE 環境
- 已安裝 [Claude Code](https://claude.ai/code) CLI
- 一個 Palantir Foundry 環境
- 對 Foundry 有基本認識(知道 dataset 與 Object Type 是什麼)

---

## 安裝

**安裝或更新——一行指令，不會問任何問題**（隨時再執行一次即可更新到最新版）：

```bash
npx skills add github:q0015300153/lily-skills -g -a claude-code -s '*' -y
```

為 Claude Code 安裝全部 Skill（`-g` 使用者層級、`-y` 免確認）。

**分步操作**:

```bash
npx skills add github:q0015300153/lily-skills
```

**確認**安裝結果:

```bash
npx skills list
```

輸出中應該會出現全部 9 個 `lily-*` skills。

**更新**到最新版本:

```bash
npx skills update lily-skills
```

**移除:**

```bash
npx skills remove lily-skills
```

**替代方式 — 手動 clone:**

```bash
git clone https://github.com/q0015300153/lily-skills.git
```

接著把任一個 `skills/<skill-name>/SKILL.md` 的內容貼到 Foundry AIP Logic / Chatbot Studio 的 system prompt 設定中。

---

## Skills

| Skill | 名稱 | 什麼時候用 | 它做什麼 |
|---|---|---|---|
| `lily-plan` | Plan(規劃) | 想法還很模糊,要變成做得出來的東西 | 先讀專案,只問真正卡住工作的少數問題,最後給一份雙方同意的簡短計畫。 |
| `lily-status` | Status(狀態) | 想知道專案現在進行到哪 | 說明哪些完成、哪些進行中、哪些壞了,並依順序列出下一步。也會說明 bug 出在資料、程式還是畫面。 |
| `lily-build` | Build(建置) | 要把東西做出來 | 在 branch 上建立 dataset、transform、Ontology、function、action 與應用程式,並列出只有你能做的少數步驟。 |
| `lily-data` | Data(資料) | 想確定資料可以信任 | 找出壞資料、加上擋住壞資料的檢查,並說明敏感欄位該讓誰看。 |
| `lily-review` | Review(審查) | 想改善程式碼 | 只回報值得修的問題,最嚴重的排前面,每個都附一個小修正。 |
| `lily-ui` | UI(畫面) | 要建立或修正畫面 | 建立 Workshop、Slate 與 OSDK 畫面,包含沒資料、載入中與錯誤三種情況。 |
| `lily-test` | Test(測試) | 想知道能不能安全上線 | 寫出試圖把成品弄壞的測試並執行,然後告訴你可以上線或還不行。 |
| `lily-check` | Check(複查) | 想讓另外的 AI 幫手先把成品複查一遍 | 先寫下「完成」的定義,讓全新的幫手 agent 依此審查與測試成品,修正它們找到的問題,再告訴你可以了或還不行。 |
| `lily-docs` | Docs(文件) | 要說明或交接專案 | 寫出簡短的文件、圖表或使用者指南,並記錄已修好的 bug。 |

---

## 我該用哪一個?

```mermaid
flowchart TD
    S["Status<br/>現在進行到哪?"] --> P["Plan<br/>要做什麼?"]
    P --> B["Build<br/>動手做"]

    B --> D["Data<br/>資料乾淨且安全嗎?"]
    B --> R["Review<br/>程式碼好嗎?"]
    B --> U["UI<br/>畫面對嗎?"]

    D --> C["Check<br/>獨立的第二意見"]
    R --> C
    U --> C
    C --> T["Test<br/>試著弄壞它"]

    T --> O["Docs<br/>寫下來"]
```

不知道從哪開始?用 `lily-status`。

想一次完成「建置 → 獨立複查 → 修正」?用 `lily-check`:它會自己跑完整個流程,再告訴你成果是否可以了。

---

## 東西壞掉的時候

```mermaid
flowchart TD
    S["Status<br/>哪個部分壞了?"] -->|資料| D["Data"]
    S -->|程式碼| R["Review"]
    S -->|畫面| U["UI"]
    D --> T["Test<br/>確認已修好"]
    R --> T
    U --> T
    T --> O["Docs<br/>記錄壞了什麼、為什麼"]
```

---

## 每個 skill 的共同行為

- **先看再說。** 先讀真實的專案,才發言或動手修改,絕不憑記憶回答。
- **需要時自己查。** Skill 裡沒有塞 Foundry 手冊。AI 需要知道某個功能怎麼運作時,會去查 Palantir 官方文件或平台本身;查不到就說「未驗證」,不會亂猜。
- **保持安全。** 修改都在 branch 上進行。要 merge、publish、刪除或變更權限之前會先問你;處理資料或畫面時,要使用或顯示看起來敏感的欄位之前也會先問。
- **回覆簡單。** 用你的語言和白話:最多 2 句說明發生了什麼,再給最多 3 個編號的下一步。問題依嚴重度排序、最多列 5 項,其餘以「另有 N 項,可再問」帶過。只有在失敗、有風險或你要求時才補細節。
- **只建議,不自動接續。** Skill 可以建議下一個該用的 skill,但不會自己啟動它。只有 `lily-check` 會自己啟動幫手;幫手只閱讀和執行檢查,不做任何修改,`lily-check` 本身則可以建置與修正。

---

## Lily 與 EVE

Lily 是 **[EVE Skills](https://github.com/q0015300153/eve-skills)** 的精簡版:同樣 9 項工作,規則少很多。

| | Lily | EVE |
|---|---|---|
| 命名 | 白話單字(`lily-build`) | 代號(`eve-genesis`) |
| 大小 | 9 個 skills 合計約 15 KB | 9 個 skills 合計約 155 KB |
| Foundry 知識 | 需要時才查 | 寫在每個 skill 裡 |
| 回報 | 純文字,沒有固定標籤 | 固定標籤的段落與書面紀錄 |
| 適合 | 日常工作、新手、低 token 消耗 | 嚴謹、可稽核的交付 |

| Lily | EVE |
|---|---|
| `lily-plan` | `eve-interrogator` |
| `lily-status` | `eve-overseer` |
| `lily-build` | `eve-genesis` |
| `lily-data` | `eve-purifier` |
| `lily-review` | `eve-inquisitor` |
| `lily-ui` | `eve-weaver` |
| `lily-test` | `eve-validator` |
| `lily-check` | `eve-tribunal` |
| `lily-docs` | `eve-archivist` |

---

## 貢獻

歡迎 Pull request。每個 skill 只有一個檔案 `skills/<skill-name>/SKILL.md`,而且必須保持簡短:只做一件事、用白話、不放 Foundry 手冊。

---

## 授權

[MIT](./LICENSE)
