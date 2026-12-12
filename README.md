# 專案式 AI Agent 全域指令

*Adam's AI Instructions*

> 最新發布：`v1.3.0`。中英文完整指令已同步發布；[查看這版改動](docs/releases/v1.3.0.md)。

[English](README.en.md) · [繁中完整全域指令](prompts/02-claude-code-meta-instruction/prompt.md) · [中文使用指南](https://prompt-templates.github.io/Adam-AI-Instructions/prompts/02-claude-code-meta-instruction/guide.html) · [English complete instruction](prompts/02-claude-code-meta-instruction/prompt.en.md) · [English guide](https://prompt-templates.github.io/Adam-AI-Instructions/prompts/02-claude-code-meta-instruction/guide.en.html)

當 AI 可以進入你的專案或工作區，讀檔、改檔、執行工具，甚至準備發佈內容，問題不再只是它答得好不好。你需要知道它看過甚麼、為何這樣做，以及完成後怎樣核對。

這份**完整全域指令**是給這類 AI Agent 的工作守則。把它放進你已授權的專案或工作區後，AI 會先理解眼前任務和已有規則，再開始工作；小事直接做好，牽涉資料、機密、發佈或多處互相影響時，會把風險、結果和核對方法講清楚。

它適合 Claude Code、OpenAI Codex、Cursor、Antigravity，以及其他能在授權工作區內持續工作的 AI Agent。一般網頁版聊天工具不在本專案的使用範圍內。

## v1.3.0 為甚麼這樣改

多份 Anthropic 及 OpenAI 的官方資料，支持以下三點：

- **逐步指示和重複規則可能只增加成本**：對新一代 Claude 模型而言，重複核查和每次調用工具都審閱，現在往往只增加成本，固定的逐步流程亦往往不必要；OpenAI 的 GPT-5 指南亦記錄，舊有的加重指示常令模型做多餘的工作。不過，OpenAI 及 Google 的最新指南都沒有說自己的模型會自行核對，反而建議寫明驗證方法（OpenAI 指無人看管的任務）。v1.3.0 因此只刪去重複核查，仍保留完成前的一次核對，全文縮短約 24%。
- **對話以外保存的狀態仍然需要**：每個新對話都由空白開始，所以目標、偏好、界線，以及已決定和未完成的事，要寫在長期指示或檔案內；這份指令和 Agent Handoff Kit 負責的正是這部分。
- **授權和界線照樣保留**：不可逆或外部操作前仍要授權，機密照樣保護；重要的數字改用工具計算。

v1.3.0 的實際效果尚未量度，Anthropic、OpenAI 及 Google 都沒有審閱或認可這份指令。[看完整說明及參考資料](prompts/02-claude-code-meta-instruction/README.md#v130-為甚麼這樣改)

## 從常見口號，到有條件的規則

![常見 AI 口號如何收窄成專案式 AI Agent 全域指令的有條件規則](prompts/02-claude-code-meta-instruction/images/prompt-02-principles-zh-hant.png)

你可能已見過 `Follow YAGNI principles`、`Keep it simple`、`Verify before acting`、`Plan before execution` 或 `Human in the loop`。這些口號本身不足以指導 AI：照字面做，`Verify before acting` 和 `Plan before execution` 容易變成每一步都再檢查、事事先寫計劃。它們也沒有說明何時適用、何時不能套用。

專案式 AI Agent 全域指令不是要取代這些原則，也不聲稱獲任何公司或專家背書。這份指令把它們收窄成有條件、可執行的工作規則：

| 熟悉的提示方向 | 這份指令令 Agent 實際做到 |
|---|---|
| `Follow YAGNI principles` / `Keep it simple` | 在使用者目標與明示範圍內，按後果、未知與可回復性決定力度；只做最小但足夠完成驗收的必要改動，不因持久化、同步或治理自動擴張任務。 |
| `Verify before acting` | 讀原文，不憑記憶或摘要；分開事實、推論與未核實內容。只刪重複核查，完成前仍按完成標準核對一次。 |
| `Plan before execution` | 只有影響重大、相依複雜或使用者要求時，才先給計劃，講清終點、交付物、成功判斷及主要風險；小事直接做。 |
| `Human in the loop` | 安全的本地工作可直接完成；推送、發布、權限與費用等動作需要相應明確授權；有效授權不重問，符合條件的本次臨時產物可自行清理。 |
| `Manage context` | 先限制搜尋和閱讀範圍，保留高訊號內容，避免把長規則和無關資料一併塞進脈絡。 |

[查看這些原則如何對照這份指令的完整規則與公開來源](prompts/02-claude-code-meta-instruction/README.md#從熟悉原則到可執行規則)。

## 裝上後，你會看到甚麼不同

例如你叫 AI 改一份 README，它不會一看題目就改。它會先找現有寫法、相關規則和核對結果的方法，再只改需要改的地方。

如果你要它處理研究、資料整理或準備發佈，它會分開已核實的事實、仍未確定的內容和真正需要你決定的選擇。需要你決定的重大取捨，以及公開發佈、權限和費用等新增授權，才交回你確認；已獲准的工作不重問。

這不是要把每件小事做成流程。清楚而可回復的小修可以直接完成；真正容易出錯或影響較大的工作，才需要多一層核對。

## 開始使用

1. 先在你的 AI 工具中開啟正確的專案或工作區。不要一開始就讓它看到不相干的個人資料夾。
2. 選擇你要的回覆語言，然後複製一份完整指令： [繁中完整全域指令](prompts/02-claude-code-meta-instruction/prompt.md) 或 [English complete instruction](prompts/02-claude-code-meta-instruction/prompt.en.md)。它就是要長期套用給 AI Agent 的全域工作規則，不是範例文字。
3. 把全文放進該工具為這個專案或工作區長期套用的指令／規則位置，儲存後開一個新任務。
4. 先用一件小而真實的工作試它，例如：「先讀這個專案的規則與測試方式，再修正 README 的一處錯字並核對結果。」

這份 repo 只提供完整 meta instruction；各工具的設定檔、匯入方式和安裝位置，請依該工具或你的 Agent Handoff Kit 設定處理。

如果你想先看 AI 在常見情境下會怎樣回應，可直接看[中文使用指南](https://prompt-templates.github.io/Adam-AI-Instructions/prompts/02-claude-code-meta-instruction/guide.html)或 [English guide](https://prompt-templates.github.io/Adam-AI-Instructions/prompts/02-claude-code-meta-instruction/guide.en.html)。

## v1.3.0 更適合的任務

- **Workplace**：整理文件、查證資料、準備摘要或更新本地工作內容時，小事可直接完成；複雜工作先確認必要來源，獨立安全工作不會因局部缺口無故停下。
- **Creative**：創作、改稿、命名和視覺方向按題意、語氣、格式和禁忌驗收，不硬套工程流程；涉及真實聲稱仍會核對。
- **Coding agent**：讀待改位置與直接上下文，做最小足夠修改，工具卡住時先確認沒有半寫入，再用已授權的安全方案繼續處理。
- **Governance**：規則修補先找現有負責位置及受影響之處，沿用已確認的計劃；影響重大或相依複雜才先給計劃，獨立審閱只用於高後果操作及發布聲稱。
- **高風險把關**：可能造成重大資料或版本損失、機密外洩、難回復的外部影響或改變安全／權限界線的操作，執行或聲稱就緒前先經獨立審閱、機器驗證及證據核對，不把未核查的計劃包裝成完成品。

## 這份指令守住甚麼

- AI 改動前，先讀與任務有關的規則、檔案和直接上下文。
- 複雜工作先確認目標、範圍、不可破壞條件與完成標準；沿用已有計劃，只更新影響行動的差異。
- 做研究時，分清來源、日期、事實、推論和未核實內容。
- 完成前按完成標準核對一次；外部寫入、發布及狀態檔會讀回確認。不知道安全交付位置時，不會自作主張建立一套平行結構。
- 會交付或影響決定的計算用工具計算，不靠心算。
- 重要計劃會講清終點、交付物、怎樣判斷成功及主要風險；高後果操作執行前先經獨立審閱。
- 真正缺少核心資料或安全條件時，AI 會直接說明受阻，而不是交給你一份看似完整、其實不能安全採用的計劃。

## 它不會代你決定的事

這份指令不會取代工具本身的權限、沙盒、版本控制或備份，也不會把有一份 prompt 說成系統已經安全。

公開發佈、付款、推送、權限變更和其他不可逆操作，仍需要你清楚授權；有效授權會延續，不要求每一步重新確認。刪除等操作的授權要求與狹義臨時產物例外，見完整指令。它的作用是讓 AI 在你作決定前，把事情看得更清楚。

## 最新更新：v1.3.0

v1.3.0 刪去多餘的核查、審閱和固定流程，讓 AI 少做重複工夫，同時保留目標、授權與安全界線。會交付或影響決定的計算改用工具計算；一次明確授權可涵蓋同一目標的整條序列，例如整個版本發布。沙盒外執行的預先授權已移出公開版本，有需要可自行加入本機指令。[了解這版改動](docs/releases/v1.3.0.md)

## 更多資料

- [繁中使用說明](prompts/02-claude-code-meta-instruction/README.md)
- [English overview](prompts/02-claude-code-meta-instruction/README.en.md)
- [中文互動指南](https://prompt-templates.github.io/Adam-AI-Instructions/prompts/02-claude-code-meta-instruction/guide.html)
- [English interactive guide](https://prompt-templates.github.io/Adam-AI-Instructions/prompts/02-claude-code-meta-instruction/guide.en.html)
- [更新紀錄](CHANGELOG.md)

## 延伸閱讀：Agent Handoff Kit 與 Innovation Loop

這份指令本身已可單獨使用，負責 AI 在這一輪工作怎樣判斷、修改和核對。

如你的工作會跨很多次對話或換不同 Agent，可加用 [Agent Handoff Kit](https://adamchanadam.github.io/agent-handoff-kit/agent-handoff-kit-intro.html)，保存目前狀態、交接和收工資訊。長項目需要由想法走到研究、驗證和計劃時，可再了解 [Innovation Loop](https://github.com/Adamchanadam/agent-handoff-innovation-loop)。它們是按需要加入的延伸工具，不是開始使用這份指令的前提。

## 授權與回饋

本專案採 [MIT License](LICENSE)。如果實際使用情況和指南不同，歡迎回報工具名稱、指令放置位置和可重現情境；請不要貼出機密或私人檔案內容。
