# AGENTS.md：給 AI 助理的施工手冊

> 這個檔是寫給 **AI 編碼助理（Codex / Claude Code / 任何能讀檔、開 code 的 agent）** 看的。
> 你（AI）打開這個 repo，就照這份把使用者的「LINE AI 分身」從頭架到能跑，並能依需求擴充。
> 人類使用者的白話說明在 `使用手冊.md`，技術說明在 `README.md`。

---

## 這個專案是什麼

`line-persona`（暱稱「LINE 影分身」）= 一個最小可跑的 **LINE 原生 AI 分身框架**。
使用者餵自己的資料（人格 + 知識），接雲端或本地 LLM，就能在 LINE 上自動回覆。
核心設計：**低門檻**。一般人不寫 code，靠你（AI）幫他架。

技術棧：Node.js + Express + `@line/bot-sdk` + `dotenv`，LLM 走 OpenAI-compatible `/chat/completions`。

## 架構地圖（你動手前先讀懂）

```
src/server.js        ── LINE webhook 入口：簽章驗證、event 路由、reply、群組存 groupId(供日後主動 push)、1:1 私訊「輸入中」動畫(LINE_LOADING_SECONDS，0＝關；對方要開著聊天室、用 LINE iOS/Android 13.16.0+ 才看得到，LINE 不回報有沒有顯示)
src/brain.js         ── 「大腦插孔」：handleMessage(ctx) -> string。預設組 persona prompt 後呼 llm
src/adapters/llm.js  ── 單一 LLM adapter，OpenAI-compatible，全參數走 .env
src/persona.js       ── 開機讀 persona/*.md 組成 system prompt
src/escalation.js    ── 【選配·預設關閉】轉真人閉環。沒開時 brain.js 與 server.js（私訊媒體）的呼叫直接返回
src/history.js       ── 【選配·預設關閉】多輪對話記憶（只在記憶體）。沒開時 brain.js 只送當句
persona/profile.md   ── 分身人格（誰、口吻、邊界）  ← 使用者要改的
persona/knowledge.md ── 分身知識（FAQ、基本資訊）    ← 使用者要改的
.env.example         ── 設定範本（複製成 .env 填）
data/                ── 執行期資料（groups.json 等），已 gitignore
```

---

## 🛠️ 標準施工流程（使用者說「幫我架 / 設定 / 弄好」時，照這跑）

1. **先問使用者拿 3 樣東西**（缺哪個就問哪個，別自己編）：
   - LINE `Channel access token` 和 `Channel secret`（到 https://developers.line.biz 申請 Messaging API）
   - 大腦選哪個：雲端（OpenAI / Gemini / Claude 的 API key）或本地（Ollama，免 key）
   - 分身的人設與知識：他是誰、做什麼、講話風格、要能回答哪些常見問題
2. **建 `.env`**：`cp .env.example .env`（Windows：`Copy-Item .env.example .env`），填入上面拿到的值。
   - 雲端範例：`LLM_BASE_URL=https://api.openai.com/v1`、`LLM_MODEL=gpt-4.1-mini`
   - 本地範例：`LLM_BASE_URL=http://localhost:11434/v1`、`LLM_API_KEY` 留空、`LLM_MODEL=llama3.1`
3. **改人設**：把使用者給的內容寫進 `persona/profile.md`（人格 + 邊界，務必含「不確定就說轉真人、不要亂編」）和 `persona/knowledge.md`（FAQ / 基本資訊）。
4. **安裝啟動**：`npm install` → `npm start`。
5. **自驗**：`curl http://localhost:3000/` 應回 `line-persona is running`（port 被占就改 `.env` 的 `PORT`）。
6. **開對外網址**：用 `tailscale funnel 3000`（免費固定）或 `ngrok http 3000`，取得 HTTPS 網址。
7. **告訴使用者**：把 `<那個網址>/webhook` 貼到 LINE 後台的 Webhook URL，按驗證。**注意結尾要有 `/webhook`**。
8. 請使用者用 LINE 傳訊息實測，回報結果。

---

## 🛡️ Webhook 防護（`src/limits.js`）：預設開著

`/webhook` 不設任何變數也有兩道防護。要調整才在 `.env` 填值（`.env.example` 已列出，留空＝用預設；不是數字或小於 0 也用預設）：

| 變數 | 預設 | 說明 |
|---|---|---|
| `WEBHOOK_MAX_BODY_BYTES` | `262144`（256 KB） | 請求的 `Content-Length` 超過這個數就回 413，在驗簽章之前就擋掉。`0`＝不限。 |
| `WEBHOOK_RATE_LIMIT_MAX` | `20` | 同一個 LINE userId 在一個時間窗內最多幾則訊息（私訊、群組合計）；超過的不叫模型、不回覆、群組收集也不記，只寫一條 warn。`0`＝不限。限流按 userId 不按 IP，因為 webhook 全都從 LINE 的 IP 打進來。 |
| `WEBHOOK_RATE_LIMIT_WINDOW_SEC` | `60` | 上面那個時間窗幾秒。 |

---

## 🔧 擴充任務（使用者要求時才做，預設保持最簡 §最小主義）

- **蒸餾大量資料**：使用者有一堆雜亂原始資料 → 用**已內建的** `distill.js`：
  `node distill.js <原始檔> [--append]`（讀原始檔 → 呼 `src/adapters/llm.js` 蒸餾 → 寫 `persona/knowledge.md`）。
  要客製蒸餾規則就改 `distill.js` 裡的 system prompt。
- **掛資料庫 / RAG**：知識多到塞不進 context 時，改 `src/brain.js`：在組 prompt 前先做「向量檢索取最相關 N 段」。
  優先用**輕量、免另架伺服器**的本地檔案型向量庫，別拉重型相依。
- **媒體訊息**：`src/server.js` 對 1:1 私訊的 image/video/audio/file 回「請改用文字描述」（開了轉真人就改成開單，見下一節），其他非文字只回提示；已留 future hook，可依需求接圖片理解 / 語音轉文字。
- **主動推播**：`data/groups.json` 已存 groupId，可加排程推播。

- **轉真人閉環（客服場景才要，預設關閉）**：見下一節。**使用者沒說要，就不要打開。**

---

## 📮 轉真人閉環（`src/escalation.js`）：選配，預設關閉

### 什麼時候才該打開

**預設是關的，而且多數人應該讓它一直關著。**

一個人自己玩的分身不需要「轉真人」。沒有真人要接。但如果使用者是拿它做**客服**
（店家、接案、報價），那答不出來時就必須有人接手，否則會發生下面這件事：

`persona/profile.md` 的範本、`使用手冊.md` 都教使用者寫「不確定就說轉真人」。
分身照做了，說出「我幫你轉達真人，請稍候」。**然後沒有然後**。
框架本身沒有任何機制去兌現這句話。使用者等著，沒有人知道他在等。

打開這個模組，才有人知道。

### 怎麼打開（三個變數）

在 `.env` 加：

```env
ESCALATION_ENABLED=1
ESCALATION_NOTIFY_TO=Uxxxxxxxx,Uyyyyyyyy
```

| 變數 | 預設 | 說明 |
|---|---|---|
| `ESCALATION_ENABLED` | 空（＝關） | 設 `1` 才啟用。**留空時行為跟沒有這個檔一模一樣。** |
| `ESCALATION_NOTIFY_TO` | 空 | 誰來回答，LINE userId，逗號分隔。**至少兩個**，理由見咽喉 1。 |
| `ESCALATION_NOTIFY_SKIP_ASKER` | 空（＝不跳過） | 設 `1` 才會在通知時略過提問者本人。**建議不要設**，理由見咽喉 1。 |
| `ESCALATION_TRIGGERS` | 內建清單 | 判斷「答不出來」的關鍵詞，`\|` 分隔。**要跟 `persona/profile.md` 寫的講法對得上**，否則永遠不開單。 |
| `ESCALATION_DEDUPE_MIN` | `60` | 同一人幾分鐘內重問算同一張單。 |
| `ESCALATION_MAX_REMINDERS` | `5` | 同一張單最多重推幾次，避免無限重推。 |
| `ESCALATION_ACK_TEXT` | 內建一句 | 至少一位回答者收到通知後附給提問者的話（文字單、私訊媒體單都附）。留空＝附內建那句「（已經幫你登記了，有答案會主動回你）」；沒有「不附加」的設定。無人收到通知時，文字單固定附「（我先記下來了，但目前還沒通知到店家，急的話請直接聯絡店家）」、媒體單改請用文字描述，不使用此設定。 |
| `ESCALATION_PUSH_ATTEMPTS` | `3` | 每則 push 遇到網路錯誤、逾時或 LINE 5xx 時總共試幾次（最多 5；不是數字就用 3）。重試共用同一把 `X-Line-Retry-Key`，LINE 不會重複送達；其他 4xx（含 429）不重試。設 `1`＝不重試。用盡才算失敗，照樣寫收據。 |
| `ESCALATION_PUSH_RETRY_MS` | `500` | 第一次重試前等幾毫秒，之後每次加倍（最多 `5000`；不是數字或小於 0 就用 500）。不管這兩個怎麼設，重試只在開始推送後 **10 秒內**開始（一次開單通知的所有回答者共用這 10 秒），過了就不再試、照樣寫收據：開單通知是在回覆提問者前送完的，reply token 只有 1 分鐘可用。 |

> `.env.example` 已列出這幾個變數。全部留空＝轉真人關閉（`ESCALATION_ENABLED` 空就是關）；開了之後，其他變數留空是用上表的預設值，不是關掉那一項（例如有人收到通知時 `ESCALATION_ACK_TEXT` 留空照樣附內建那句、`ESCALATION_PUSH_ATTEMPTS` 留空＝試 3 次）。僅通知全敗時，重讀最新且仍為 pending 的單子，補存 `notify_result: { attempted, ok: 0 }`；已 resolved 或已不存在的單子不寫。至少一位收到通知時不為記結果重寫單子，避免蓋掉通知期間已存的答案或追問。去重追問沿用失敗記號、不再通知；沒有此欄位（含成功通知的新單與舊單）維持原有說法。要開就在 `.env` 照上表填值。

轉診單寫在 `data/escalations/`，`data/` 已被 `.gitignore` 擋住，**不會進 git**。

開著時，1:1 私訊傳來的圖片／影片／語音／檔案不經 LLM、直接開單（`escalateMedia()`，問題記成「[使用者傳了圖片]」，不下載內容），去重、通知、收據規則都跟文字單相同；開單失敗或無人收到通知就改請對方用文字描述，不宣稱已轉，通知失敗時仍保留單子與失敗紀錄。同一人連傳幾張併進同一張單時，這些媒體追問照樣記在 `follow_ups`（標 `media: true`），但不算進 `urgency`（文字追問兩次起才標 urgent、`claim` 時插隊；一口氣傳一組圖不代表急）。群組、多人聊天室、貼圖、位置不開單。

### 回答者怎麼用（CLI，不用開後台）

```bash
node src/escalation.js list                          # 看待回覆
node src/escalation.js claim <你的LINEuserId>         # 取一張（最舊優先，urgent 插隊）
node src/escalation.js answer <單號> "答案"            # 先存草稿，使用者端收不到
node src/escalation.js answer <單號> "答案" --send     # 確認後才真的推回去
node src/escalation.js stale 3                       # 超過 3 天沒人回的
node src/escalation.js remind 3                      # 重推提醒：每位回答者一則彙整（dry-run，加 --send 才真推）
```

### 🩸 三個咽喉（照抄架構很容易，這三個坑抄不到）

這三個不是設計上的顧慮，是一套跑了三個月的系統用 26 筆卡單、最久 94.1 天換來的。
**改這個模組時，先確認你沒有把下面任何一條拆掉。**

1. **通知對象為 0 必須留下紀錄，不准靜默**（`src/escalation.js` `notifyResponders()`）
   「跳過提問者本人」看起來完全合理。直到回答者名單只有一個人、而那個人正是最大量的提問者。
   他自己問倒 bot 時 `targets` 變空陣列，迴圈一圈都不跑，**一個人都沒被通知**。
   磁碟上「開了單」和「有人知道這張單」長得一模一樣，都只是一個 `status:pending` 的檔。
   → 所以 `targets.length === 0` 會寫進 `data/escalations/_notify_failures.jsonl`。
   **驗收**：讓唯一的回答者自己問一題，那個 jsonl 必須多一行。

2. **通知只發一次就沒有下文 = 卡 94 天的真正成因**（`listStale()` / `remind()`）
   開單推一次通知，就這一次。那次被滑掉，這張單就永遠躺在磁碟上，沒有任何東西會再提起它。
   → 所以有 `stale` / `remind`。**排程刻意不內建**（那是使用者環境的事），
   請用 Windows 工作排程器或 cron 每天跑一次 `node src/escalation.js remind 3 --send`。
   每次執行**每位回答者只收一則彙整**（最多列最久的 10 張＋「還有 N 張」），積 20 張也不會連響 20 次。
   **驗收（負向）**：手動把一張單的 `ts` 改成 10 天前 → 跑 `stale 3` → **它必須出現在輸出裡**。
   只驗「指令 exit 0」不算。

3. **回覆流程的狀態要落磁碟，不能放記憶體**（`claim()` / `skip()` / `defer()` → `_flow_state.json`）
   原本的實作把「取單→作答→確認」存在記憶體 Map、TTL 10 分鐘。某次回答者連續清掉 9 筆，
   停在第 10 筆。第 8 到第 9 筆之間隔了 21.6 分鐘，超過 TTL，進度歸零，人就沒再回來。
   **那 9 筆是三個月來唯一一次清理。**
   → 所以 `claim()` 會先把回答者手上那張單還給他，服務重啟也一樣。
   **驗收**：`claim` 之後重跑 `claim`，**必須回到同一張單**，不是最舊的那張。

### 兩條不可拆的收據規則

- **`status` 只有 `pending` / `resolved`，不要發明第三個。** 兩份真相遲早分岔。
- **`push_status` 是整份 schema 最重要的欄位。** 它是「答案真的送到使用者手上」的唯一收據。
  push 失敗時**照樣寫進 `push_status`**，不准 `catch (e) { console.error(e) }` 就結束。
  那是所有卡單的共同根因：上層永遠拿不到「送到沒」。

## 📥 用群組餵資料（`src/group.js` + `src/absorb.js`）：選配，預設關閉

用法：使用者開一個群組、把 bot 拉進去，平常把菜單、公告、照片、常被問的事丟進群組；
bot 在群組裡**不插嘴**，只收；你（AI）定期用 `absorb.js` 讀新料，**問過使用者**再更新 `persona/`。
下列變數全空時，行為與沒有這兩個檔**完全相同**（群組照舊每句都回）。

### 怎麼打開（`.env.example` 已列出，在 `.env` 填值）

| 變數 | 值 | 效果 |
|---|---|---|
| `GROUP_MODE` | 空 / `reply` | 現況：群組每句都回 |
| | `mention` | 只有訊息含喚醒詞或 @bot 才回；群組內圖片等不再回「目前只處理文字訊息」 |
| | `silent` | 群組內一律不回（只收） |
| `GROUP_WAKE_WORDS` | `小安\|阿安` | `mention` 的喚醒詞，`\|` 分隔；空則用 `persona/profile.md` 的「名字」 |
| `GROUP_COLLECT` | `1` | 群組文字落 `data/inbox/<groupId>/<YYYY-MM-DD>.jsonl`，圖片／影片／語音／檔案落 `media/` |

- **1:1 對話不受這三個變數影響**（「忘了我」除外，見下）。
- 收料只存 `user_hash`（userId 的 sha256 前 8 碼），**不存原始 userId**。
- 媒體**收到當下就下載**：LINE 的訊息內容會過期，晚點再抓會拿不到。下載失敗會在 jsonl 寫一行 `media_error`，不會靜默漏掉。
- 成員**收回**訊息（`unsend`，往回找 7 天）：jsonl 裡那一行**原地遮蔽**，只留 `ts`／`type`／`user_hash`／`message_id` 加 `redacted`，行數不變（`absorb.js` 的水位靠行數），有媒體檔就刪掉。**編輯**（`messageEdited`，LINE 只在群組送）：遮蔽舊行、另補一行 `edited: true` 的新版。兩者都不回話；`absorb.js` 不列遮蔽過的行。升級到這一版之前就開著 `GROUP_COLLECT` 的話，之前收的文字行與下載成功的媒體行沒有 `message_id`，收回、編輯都對不到它們：原文與媒體檔留著，編輯則新舊兩版並存；「忘了我」靠 `user_hash` 比對，舊行照樣遮得到（要單獨處理一行，見〈讀新料〉的手動遮蔽）。媒體檔當下刪不掉、或 jsonl 被別的程式開著改寫不了（Windows 上的同步、防毒、看圖程式），那一行先原樣留著、記一條 warn，下一個群組事件再補做（只記在記憶體，重啟前沒補到就不會再補）。
- **「忘了我」**：`GROUP_COLLECT=1`（或在 `.env` 設了 `GROUP_FORGET_WORDS`，`|` 分隔，空＝「忘了我」）時，訊息 trim 後**整句**等於指令詞（群組、私訊都行；「你會忘了我嗎」不算；跟 `HISTORY_CLEAR_WORDS` 撞到的詞歸清除詞）會在限流之後、群組政策與收集之前被攔下，**先不刪**，回一句請他確認。同一個人 60 秒內（含）在同一個聊天（同一個群組、多人聊天室或 1:1）回「確定」（trim 後整句比對，固定這個詞，沒有環境變數；那則的 LINE `timestamp` 要比指令那則晚），才把 `data/inbox/` 所有群組、所有日期裡他的行原地遮蔽（`redacted: 'forget'`，`user_hash` 也拿掉）、媒體檔刪掉、多輪記憶裡他說過的話清掉，回一句刪了幾則；這句回覆沒送到、LINE 重送同一則「確定」時（同一人、同一個 message id、同一個 timestamp），照原樣再回一次這句，不當一般訊息送模型（只在記憶體記最近 100 則，重啟後就認不出來）。待確認只放記憶體，而且那句請他確認的話真的送出去了才記（沒有 replyToken、或 LINE 回覆失敗讓 webhook 回 500 時不記：對方沒看到要回「確定」）；60 秒從記下那刻算。LINE 重送來的指令（`deliveryContext.isRedelivery`，第一次沒處理成功）一律不記待確認，改回一句請他再傳一次指令：重送時才問，等的起點比他實際看到那句話晚，他還沒看到時說的「確定」也可能排在後面重送、被當成確認。沒回、超過 60 秒、bot 重啟、收回自己下的那句指令（`unsend`）都等於取消（往不刪那邊倒）；同一人再下一次指令會重新計時。別人回、在別的聊天回、超過 60 秒才回、比指令早送出（LINE 重送的舊事件、或分在不同 webhook 後送先到；同一毫秒也算）、跟指令擠在同一個 webhook 裡、或根本沒有待確認時的「確定」，都照一般訊息處理（該送模型就送、該收集就收；所以 `silent` 群組裡逾時才回的「確定」不會有任何回覆）。指令和確認的那句「確定」都不落檔，`silent` 也回；兩句都照樣算進限流。它**只刪這台主機上 `data/inbox/` 與記憶體裡的副本**；下列副本**刪不到**，回覆裡會一條條講明：LINE 聊天室裡的訊息本身；`absorb.js` 印出來、你（或使用者）已經讀過的新料，以及抄進 `persona/` 的內容；已經送給 LLM 服務（`LLM_BASE_URL`）產生回覆的內容；`data/escalations/` 的轉真人單（客服紀錄，一律不動；`ESCALATION_ENABLED` 開著、或磁碟上有他的單時，回覆才提這條）。`user_hash` 只有 8 碼，萬一跟別人撞雜湊，別人的行會被一起遮蔽。
- `data/` 已在 `.gitignore`，收到的料不會被 commit。

### 讀新料（CLI）

```bash
node src/absorb.js                 # 列出上次讀過之後的新素材（依群組、依日期）
node src/absorb.js --group <id>    # 只看一個群組
node src/absorb.js --commit        # 讀完了，標記為已讀（沒加這個，下次還會列同一批）
```

輸出開頭的「PII 快篩」只報**位置與樣態代碼**（`CRED` 帳密／`TOKEN`／`OAUTH`／`EMAIL`／`PHONE`），命中的那行在清單裡會遮蔽。
看到 `CRED`／`TOKEN`：**提醒使用者去群組收回那則訊息並換掉密碼**，不要把它寫進任何檔案。
收回成功的話，bot 收到收回事件會往回找 7 天、把 inbox 裡那行遮蔽掉，多輪記憶裡那一輪也會拿掉；但還收不收得回，要看 LINE App 的收回時限（依地區與方案不同，據報常見只有 1～24 小時，Premium 較長；待驗）。`absorb.js` 是事後才讀，多半已經過了時限。
收不回（或那行是升級前收的、沒有 `message_id`）時，二選一：請發話的成員傳「忘了我」（或 `GROUP_FORGET_WORDS` 設的詞）再回「確定」（會遮蔽他在 `data/inbox/` 的**所有**紀錄）；或經使用者同意，由你手動遮蔽那一行：先停掉 bot（免得跟它正在寫的行互相蓋掉），把 jsonl 裡那一整行換成只留 `ts`／`type`／`user_hash`／`message_id`（有的話）再加 `"redacted": "manual"` 的版本，**不要刪行**（`absorb.js` 的水位靠行數），那行有媒體檔就一起刪，改完再啟動。

### 用產物更新人設的規矩

1. 先跑 `absorb.js`（不加 `--commit`），整理出「打算怎麼改 `persona/knowledge.md`／`profile.md`」的提案，每條註明依據清單裡的哪幾行（`L<行號>`）。
2. **先問使用者**，列出要新增／修改的條目讓他點頭，**不要自己直接寫進人設**。群組裡的話可能是玩笑、過期資訊或別人的私事。
3. **寫進人設之前，再跑一次 `node src/absorb.js`（不加 `--commit`）**：等使用者點頭的這段時間，成員可能收回、編輯了訊息或傳了「忘了我」，那些行會從清單消失（編輯過的會以新的一行出現）。提案依據的行如果已經不在清單裡，那條就不要寫；編輯過的照新版重新問使用者。
4. 使用者同意、寫好之後，才跑 `node src/absorb.js --commit`。
5. 圖片是料不是答案：看完圖把事實寫成文字進 `knowledge.md`，不要把 `media/` 路徑寫進人設。

## 🧠 多輪對話記憶（`src/history.js`）：選配，預設關閉

預設分身每句話都是獨立的（只送當句給模型）。打開後，呼叫模型前會帶入**同一段對話最近 N 輪**。
`HISTORY_TURNS` 空或 `0` 時，送給模型的內容與沒有這個檔**位元組級相同**。

| 變數 | 預設 | 效果 |
|---|---|---|
| `HISTORY_TURNS` | 空（關） | 每段對話帶入最近幾輪（一輪＝一問一答）；空或 `0` ＝關 |
| `HISTORY_TTL_MIN` | `60` | 該段對話超過幾分鐘沒動靜就整段忘掉 |
| `HISTORY_CLEAR_WORDS` | `/clear\|清除對話\|忘記剛剛` | 整句等於其一 → 清掉這段記憶、回一句確認、**不呼叫模型**。只在記憶打開時攔截；關著時這些字照常送模型 |

- **「一段對話」怎麼算**：群組用 `groupId`、多人聊天室用 `roomId`、1:1 用 `userId`。**同一個群組裡所有人共享同一段脈絡**。A 剛說的，B 下一句問「那個呢」模型看得到。群組裡講到私事要記得這點。
- **只放記憶體**：不落磁碟、不寫 log；重啟即清。這是刻意的隱私取捨，不要改成寫檔。
- 「忘了我」（見〈用群組餵資料〉）會拿掉那個人說過的每一輪：1:1 整段刪，群組／多人聊天室只拿掉他那幾輪（靠 `brain.js` 呼叫 `history.record()` 時帶的 userId）。確認（回「確定」）之前說的、模型比確認晚回來的那一輪也不會被寫回去（`record()` 比對那則訊息與「確定」那則的 LINE timestamp，所以 `brain.js` 也要帶 `ctx.timestamp`）。
- 收回（`unsend`，私訊、群組都算）或編輯（`messageEdited`）過的訊息，那一輪連同分身的回覆會從記憶拿掉；模型還在回時就被收回的那一輪也不會被寫回去（靠 `brain.js` 呼叫 `history.record()` 時帶的 `ctx.messageId`）。
- 上限：每段最多留 N 輪；全域最多 1000 段，超過淘汰最久沒動靜的。
- 轉真人（`escalation.js`）判斷的仍是**本輪**回覆，帶不帶歷史不改變它的行為。
- `.env.example` 已列出這些變數，留空＝關。

## 🆘 卡住的時候：你自己，或使用者

**讀這份手冊的通常是 AI（你）。所以這節是寫給你的：你卡住時該做什麼、不該做什麼。**

### 先分流，三種情況做法完全不同

| 情況 | 例子 | 你該做 |
|---|---|---|
| **① 使用者這邊的設定** | token 沒填、模型沒裝、`persona/profile.md` 空白、port 被佔 | **你自己解掉。** 不要開 issue。那是使用者的環境，不是框架的問題 |
| **② 框架的 bug 或缺口** | 照手冊做了但行為跟手冊寫的不一樣；使用者要的東西框架真的沒有 | **引導使用者開 issue**，見下 |
| **③ 安全問題** | 金鑰可能外洩、prompt injection、任何會傷到別人的事 | **不要開公開 issue。** 依 `SECURITY.md` 使用 GitHub Private vulnerability reporting 回報，別把細節貼在公開的地方 |

### ⚠️ 情況 ② 最重要的一條：不要自己硬改 `src/`

你很可能有能力直接改 `src/server.js` 或 `src/brain.js` 把問題繞過去。**不要。**

改了之後使用者的 repo 就跟上游分岔，**下次他想更新就會衝突**，而那時候他大概已經忘記你動過什麼。
**你省下的 10 分鐘，會變成他三個月後的一個下午。**

正確做法是**兩件一起做**：
1. 在**不動 `src/` 的前提下**給使用者一個能用的暫解（config、persona 檔、外掛一支自己的小腳本）
2. **同時**告訴使用者這是框架的缺口，引導他去開 issue

### 怎麼引導使用者開 issue

**不要幫他開。** 你沒有他的 GitHub 帳號脈絡，而且他才是那個能回答追問的人。

你要做的是**把資訊整理好交給他**，讓他貼上去就好：

```
這看起來是框架本身的缺口，不是你的設定問題。
建議去開一張 issue：https://github.com/zaxardery8011-design/line-persona/issues
（倉庫有現成模板，選 Bug report 就好）

你可以直接貼這段：
- 我想做什麼：<一句話>
- 我照手冊哪一節做的：<章節>
- 預期行為：<手冊說會怎樣>
- 實際行為：<實際怎樣，含錯誤訊息原文>
- 環境：Node <版本>、模型 <名稱>、作業系統
- 我已經試過：<你剛才幫他試過什麼，這很重要，避免別人重複試>
```

### 📌 寫 issue 時記得：讀它的人很可能也是 AI

這個生態裡，**issue 和 README 現在大多是 AI 在讀**。包括你正在讀的這份手冊。

所以引導使用者描述問題時，**要求具體、可複現、帶原文錯誤訊息**，不要「它壞了」「不能用」。
**一句模糊的抱怨，會讓下一個讀它的 AI 跟你一樣卡住。**

反過來也成立：**你遇到的坑，如果沒有被寫下來，下一個 AI 會原封不動再踩一次。**

---

## 🚧 鐵律（任何情況都不可違反）

- **絕不**把 `.env` 或任何金鑰 commit 進 git、印在 log、或寫進回覆。`.env` 已在 `.gitignore`。
- **不**新增與目標無關的相依 / 抽象 / 功能（保持低門檻、易讀）。
- 改完一定**實際跑驗證**（npm start + curl），不要只說「應該可以」。
- 拿不到的資訊就**問使用者**，不要憑空填假鑰匙或假資料。
