# Lily Skill Suite — Light Instruction Library for You,Palantir Foundry 專用

9 個小型 Agent Skills,涵蓋 Foundry 專案的完整生命週期——規劃、狀態、建置、資料品質、程式碼審查、UI、測試、獨立複查與文件。每個 Skill 均為自包含設計,可獨立使用,執行階段不存在跨 Skill 的依賴關係。

[English](./README.md) | **繁體中文**

---

## 使用前提

- 適用於 AI FDE 環境
- 支援 Skills 的 AI coding agent（例如 [Claude Code](https://claude.ai/code)）與 Node.js（用於 `npx`）
- 具備 Palantir Foundry 環境(用於實際部署所生成的資源)
- 對 Foundry 基本概念有基礎認識(Dataset、Object Type、Action Type、Workshop 等)

---

## 安裝

**安裝或更新——一行指令，不會問任何問題**（隨時再執行一次即可更新到最新版）：

```bash
npx skills add github:q0015300153/lily-skills -g -s '*' -y
```

為本機偵測到的 AI agent（Claude Code、Codex、Cursor 等）安裝全部 Skill（`-g` 使用者層級、`-y` 免確認）。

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

## 每個 Skill 寫入的位置

| Skill | 寫入位置 |
|---|---|
| `lily-build` | dataset、transform、Ontology、function、action 與應用程式 → branch |
| `lily-data` | 資料檢查 → branch |
| `lily-review` | 小幅修正 → branch |
| `lily-ui` | Workshop、Slate 與 OSDK 畫面 → branch |
| `lily-test` | 測試 → repository |
| `lily-check` | 修正 → branch · 可以了/還不行的結論 → 回覆 |
| `lily-docs` | 文件、圖表與 bug 紀錄 → 團隊找得到的地方 |
| `lily-plan` | 不直接寫入 — 雙方同意的計畫留在回覆中 |
| `lily-status` | 無 — 唯讀 |

---

## 生命週期流程

```mermaid
flowchart TD
    S0["Docs<br/>說明專案"] --> S["Status<br/>現在進行到哪?"]
    S --> P["Plan<br/>要做什麼?"]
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

---

## 自動把關流程(Harnessed Workflow)

`lily-check` 跑一個固定迴圈,內建獨立複查,你打開的是已經被審過的成果。

```mermaid
flowchart LR
    C["Contract<br/>「完成」的定義"] --> W["Work<br/>在 branch 上建置"]
    W --> J["Judges<br/>全新幫手 agent,唯讀"]
    J --> R{"Rule<br/>逐項查證"}
    R -->|確認有問題| X["修正"]
    X --> J
    R -->|沒有剩下的| V["Verdict<br/>可以了或還不行"]
```

不知道從哪開始?用 `lily-status`。

---

## Debug 工作流

```mermaid
flowchart TD
    S["Status<br/>分流:哪個部分壞了?"] -->|太模糊| P["Plan<br/>釐清症狀"]
    P --> S
    S -->|資料| D["Data<br/>找出根本原因"]
    S -->|程式碼| R["Review<br/>找出根本原因"]
    S -->|畫面| U["UI<br/>找出根本原因"]
    D --> G{"需要重建嗎?"}
    R --> G
    U --> G
    G -->|需要| B["Build<br/>重建,記錄起因"]
    G -->|否,原地修正| T["Test<br/>回歸測試"]
    B --> T
    T --> O["Docs<br/>記錄壞了什麼、為什麼"]
```

---

## 設計原則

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
