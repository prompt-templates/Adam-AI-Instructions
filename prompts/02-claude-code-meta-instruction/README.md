# 📖 使用說明

## v1.3.0 版本

`prompt.md` 與 `prompt.en.md` 是已發布的 v1.3.0 完整指令，取代 v1.2.0 成為最新公開基準。版本說明見 [v1.3.0 發布記錄](https://github.com/prompt-templates/Adam-AI-Instructions/releases/tag/v1.3.0)；上一版見 [v1.2.0 發布記錄](https://github.com/prompt-templates/Adam-AI-Instructions/releases/tag/v1.2.0)。

v1.3.0 刪去多餘的核查、審閱和固定流程，保留目標、授權與安全界線。本機改檔在工具明確報告成功後不必再讀回；需要計劃時只講清終點、交付物、成功判斷及主要風險；會交付或影響決定的計算改用工具；一次明確授權可涵蓋同一目標的整條序列。沙盒外執行的預先授權已移出公開版本。請使用 [繁中全文](prompt.md) 或 [英文全文](prompt.en.md)，不必拼接補充條文。

## v1.3.0 為甚麼這樣改

這次改動不是只跟一篇文章。多份 Anthropic 及 OpenAI 的官方資料支持下面三點；每點後面列出依據，完整清單見文末「參考資料」。

### 一、逐步指示和重複規則可能只增加成本

新一代 Claude 模型會自行核對工作。Anthropic 指出，為舊模型寫的規則，例如反覆要求再檢查、每次調用工具都加審閱、強制分派子代理，以及 IMPORTANT、MUST 之類的加重語氣，現在往往只增加成本，不令結果更好；固定的逐步流程亦往往不必要，模型常能自己找到更好的做法。它的提示指南亦建議刪去明確的再檢查指示，不要用子代理重複核對自己的工作。Anthropic 一直建議只用最少而有用的指令，由精簡的提示開始，只在確實改善結果時才加複雜度。這不只適用於 Claude：OpenAI 的 GPT-5 指南記錄，舊有的「Be THOROUGH」指示常令模型反覆搜尋；矛盾或含糊的指令，對 GPT-5 的傷害可能比其他模型更大。不過，OpenAI 及 Google 的最新指南都沒有說自己的模型會自行核對：OpenAI 最新的 GPT-6.3 指南沒有這樣說，反而建議為無人看管的任務先寫明怎樣驗證結果；Google Antigravity 的提示指南更建議在指示結尾加一個可以執行的檢查，並把代理說已完成、其實仍有問題的情況，歸因於缺少驗證步驟。所以 v1.3.0 只刪重複核查，仍保留完成前按完成標準核對一次。

依據：Unhobbling agent harnesses；Prompting Claude Opus 5；Effective context engineering for AI agents；Building effective agents；GPT-5 prompting guide；Using GPT-6.3；Prompting and instructions（Antigravity）。

v1.3.0 因此作出以下改動：

- 刪去重複核查：完成前按完成標準核對一次；工具已明確報告成功的本機改檔不再讀回，外部寫入、發布及狀態檔仍會讀回。
- 寫明獨立審閱不必用另一家公司的模型，只要審閱者沒有參與製作、也沒有接收作者的推論或結論；刪去「同模型隔離不算跨模型」等附加門檻。
- 需要計劃時只講清終點、交付物、成功判斷及主要風險，不再套用固定五格；重複的規則合併。中英文全文各縮短約 24%。
- 一次明確授權可涵蓋同一目標的整條序列，例如整個版本發布。

### 二、對話以外保存的狀態仍然需要

每個新對話都由空白開始。Anthropic 的長任務指南指出，單靠壓縮對話並不足夠，新的工作階段要從進度檔和 git 紀錄接手；其他 Anthropic 文章亦建議讓模型把筆記、待辦和任務清單寫進檔案，之後再讀。Claude Code 用 CLAUDE.md 跨對話保存指示，並指出指示愈具體精簡，模型愈一致地遵守；OpenAI 的 Codex 亦會在開工前先讀 AGENTS.md。這份指令正是放在這類位置的長期指示，寫的是只有你才能提供的目標、偏好和界線；[Agent Handoff Kit](https://github.com/Adamchanadam/agent-handoff-kit) 則保存已決定、未完成及被否決的事。這些不是教模型怎樣思考，而是新開的 AI，無論哪一家，都無法自己知道的資料。

依據：Effective harnesses for long-running agents；Effective context engineering for AI agents；Agent Harness Design: 3 Patterns for Harnessing Claude's Intelligence；Prompting Claude Opus 5.5；How Claude remembers your project；Custom instructions with AGENTS.md。

### 三、授權和界線照樣保留

同一批資料也主張保留界線：要保留必要的授權；難以撤回的操作，例如呼叫外部 API，可以先要求使用者確認；要設適當的防護，代理可以在檢查點暫停聽取人的意見；不同工具停下來問使用者的門檻應該不同，例如刪除檔案要比搜尋早得多停下來問。因此 v1.3.0 保留不可逆或外部操作前的授權、機密處理、把網頁／檔案／工具輸出當作資料而非指令，以及如實回報狀態；計算反而更嚴格，重要的數字用工具計算。這份指令也用於其他公司的模型，所以不假設每個模型都像 Claude。Claude Code 文件亦提醒，指令檔只是背景資料，不是強制設定；要真正攔住某個動作，仍要用 hooks 等工具機制。

依據：Unhobbling agent harnesses；Agent Harness Design: 3 Patterns for Harnessing Claude's Intelligence；Building effective agents；GPT-5 prompting guide；How Claude remembers your project。

**誠實說明**：v1.3.0 的實際效果尚未量度；Unhobbling agent harnesses 的數字（例如每次調用工具都加審閱令成本增加約 89%）來自作者自己稱為簡化示範（toy）的小型客服測試；OpenAI 的 GPT-5 指南已標為封存範例；Anthropic、OpenAI 及 Google 都沒有審閱或認可這份指令。

### 參考資料

- Anthropic：[Unhobbling agent harnesses](https://claude.dev/blog/unhobbling-agent-harnesses/)（2026-12-08）
- Anthropic：[Prompting Claude Opus 5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5)（官方文件）
- Anthropic：[Prompting Claude Opus 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5)（官方文件）
- Anthropic：[Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)（2025-09-29）
- Anthropic：[Building effective agents](https://www.anthropic.com/research/building-effective-agents)（2024-12-19）
- Anthropic：[Effective harnesses for long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)（2025-11-26）
- Anthropic：[Agent Harness Design: 3 Patterns for Harnessing Claude's Intelligence](https://claude.com/resources/articles/harnessing-claudes-intelligence)（2026-04-02）
- Anthropic：[How Claude remembers your project](https://code.claude.com/docs/en/memory)（Claude Code 文件）
- OpenAI：[GPT-5 prompting guide](https://developers.openai.com/cookbook/examples/gpt-5/gpt-5_prompting_guide)（已封存的 cookbook 範例）
- OpenAI：[Custom instructions with AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md)（Codex 文件）
- OpenAI：[Using GPT-6.3](https://developers.openai.com/api/docs/guides/latest-model)（官方文件）
- Google：[Prompting and instructions](https://antigravity.google/docs/learn/prompting/)（Antigravity 文件）

## 使用說明

[English overview](README.en.md) · [繁中指令](prompt.md) · [中文指南](https://prompt-templates.github.io/Adam-AI-Instructions/prompts/02-claude-code-meta-instruction/guide.html) · [English prompt](prompt.en.md) · [English guide](https://prompt-templates.github.io/Adam-AI-Instructions/prompts/02-claude-code-meta-instruction/guide.en.html) · [主 README](../../README.md)

當 AI 可以進入你的專案或資料夾，問題不再只是它答得好不好。它可能未看清規則便改檔，未核實資料便下結論，或者做了一半便說任務完成。

「專案式 AI Agent 全域指令」是給這類 AI 的工作守則。它會先看清楚專案和任務，再做需要做的事；小修不用兜圈，牽涉資料、機密、發佈或多處互相影響的改動，會先說清範圍和影響，完成後讓你有方法核對。工具的權限和每次真正公開或不可逆的決定，仍然在你手上。

## 從熟悉原則到可執行規則

![常見 AI 口號如何收窄成專案式 AI Agent 全域指令的有條件規則](images/prompt-02-principles-zh-hant.png)

這份指令不提供研究、程式、法規或任何行業的內置知識。它規定 Agent 怎樣使用使用者要求、專案檔案、工具、權限和可核對來源。

你可能已見過 `Follow YAGNI principles`、`Keep it simple`、`Verify before acting`、`Plan before execution` 或 `Human in the loop`。這些口號本身不足以指導 AI：照字面做，`Verify before acting` 和 `Plan before execution` 容易變成每一步都再檢查、事事先寫計劃；單獨使用時，也往往沒有說明適用條件、停止條件或例外。這份指令把它們收窄成下列有條件的工作規則：

| 熟悉的提示方向 | 單句口號未說清的事 | 這份指令的落地方式 |
|---|---|---|
| `Follow YAGNI principles` / `Keep it simple` | 甚麼可省略，甚麼仍是本次交付必需。 | 在使用者目標與明示範圍內，按後果、未知與可回復性決定力度；只處理阻礙驗收、由修改造成或令交付矛盾的問題；作最小足夠的相關修改，不因持久化、同步或治理自動擴張任務。 |
| `Verify before acting` | 核實甚麼、來源衝突怎樣處理。 | 讀原文，不憑記憶或摘要；區分來源、日期、事實、推論及未核實內容。只刪重複核查，完成前仍按完成標準核對一次。 |
| `Plan before execution` | 小事會否也被迫寫長計劃；計劃怎樣才算可靠。 | 複雜工作先在內部確認目標與完成標準；影響重大、相依複雜或使用者要求時，才先給計劃，講清終點、交付物、成功判斷及主要風險；小事直接做。 |
| `Human in the loop` | 哪些安全工作可自主做，哪些操作必須停下。 | 已授權、低風險、可回復、無外部副作用的步驟可直接執行；發布、權限、費用及其他外部動作取得相應明確授權；有效授權不重問，臨時產物例外見完整指令。 |
| `Manage context` | 怎樣避免長規則、搜尋結果和舊脈絡互相干擾。 | 來源明確便直接讀，未定位才搜尋／查索引；沿用有效證據，保存真實進度，恢復時不重啟已完成工作。 |

這些方向與 OpenAI、Anthropic、Google 的公開建議一致：規則要直接、有結構、避免重複，並保留完成工作所需的高訊號內容。這不是任何一方對這份指令的認證；它是把公開原則與實際 Agent 工作中的失敗模式整合成一份可使用的規則。參考：[OpenAI model guidance](https://developers.openai.com/api/docs/guides/latest-model)、[Anthropic context engineering](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)、[Google prompt design strategies](https://ai.google.dev/gemini-api/docs/prompting-strategies)。

## 它會怎樣幫你

v1.3.0 把技術判斷與執行責任交給 AI，保留必要安全保障；不重複核查，高風險工作才加獨立審閱，達到既定要求便交付並停止。

- **Workplace**：整理文件、查證資料、準備摘要或更新本地工作內容時，小事可直接完成；長任務先分清本輪真正產出。
- **Creative**：創作、改稿、命名和視覺方向按題意、語氣、格式和禁忌驗收，不硬套工程流程；涉及真實聲稱仍會核對。
- **Coding agent**：讀待改位置與直接上下文，做最小足夠修改，工具卡住時先確認沒有半寫入，再用已授權的安全方案繼續處理。
- **Governance**：規則修補先找現有負責位置及受影響之處，沿用已確認的計劃；影響重大或相依複雜才先給計劃，獨立審閱只用於高後果操作及發布聲稱。
- **高風險把關**：可能造成重大資料或版本損失、機密外洩、難回復的外部影響或改變安全／權限界線的操作，執行或聲稱就緒前先經獨立審閱、機器驗證及證據核對，不把未核查的計劃包裝成完成品。

這份 repo 只提供完整 meta instruction；各工具的設定檔、匯入方式和安裝位置，請依該工具或你的 Agent Handoff Kit 設定處理。不支援把一般網頁版 ChatGPT 或 Claude 對話當作可靠的專案代理工具。

## 貼入後，你會看到甚麼不同

- 改程式前，AI 先找相關檔案、既有規則與驗收方法。
- 研究不把估算寫成事實，會標出來源、日期、推論與未知。
- 新檔案不會擅自假定固定資料夾；先沿用專案或平台已指定的位置。
- 完成前按完成標準核對一次；外部寫入、發布及狀態檔會讀回確認。出錯、中斷或衝突不能假裝成功。
- 會交付或影響決定的計算用工具計算，不靠心算。
- 複雜工作先確認目標、範圍與完成標準；目標、來源或分支容易混淆時，用一句 🎯 講明現在對準甚麼。
- 工具、沙盒、補丁或測試受阻時，AI 先診斷並確認有否半寫入，再選已授權、安全且有依據的方案；只有無法自行補齊的必要條件才交回使用者。
- 外部寫入、發佈、權限及費用等操作需要相應明確授權，有效授權不重問；本次可重建臨時產物只在完整指令的狹義例外內自行清理，機密仍須保護。
- 單檔小修保持簡短；可能造成重大資料或版本損失、機密外洩或難回復外部影響的操作，執行前要先經沒有參與製作、也沒有接收作者推論或結論的另一個 AI 或人獨立審閱。
- 你不會先收到一份未查漏的半成品計劃；核心條件補不齊時，AI 會說明受阻部分及續行條件，並繼續獨立安全工作。

## 最短安裝方法

1. 複製 [prompt.md](prompt.md) 全文。
2. 先進入正確的專案／工作區。
3. 貼到你的工具用來長期套用專案指令或規則的位置，儲存後重新開任務。
4. 先用一個小工作確認：要求 AI 讀專案規則，再修正一處小錯並核對結果。

各工具的畫面、名稱和長期指令位置會更新，請以該工具的官方當前文件或你的 Agent Handoff Kit 設定為準。

## 不會令每件事變複雜

這份指令會按工作影響決定力度。明確的小修直接完成並核對；涉及資料、機密、公開發佈或多個互相影響的改動，才會多做必要的核對與確認。

你不需要了解背後規則怎樣整理。只要把全文貼到工具內，用一件小而真實的工作開始即可。
