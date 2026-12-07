# KhataAI Walkthrough (interview prep)

> Language: Hinglish. Line numbers commit `ffa4fdd` ke hisaab se hain; code badle to numbers khisak sakte hain.
> Har section ke end mein "Interview mein ek line mein" hai. Pehle usse bolna seekho, phir detail.

## Contents

1. [Ek nazar mein](#1-ek-nazar-mein)
2. [Ek message ka safar](#2-ek-message-ka-safar)
3. [File by file](#3-file-by-file)
4. [MCP](#4-mcp)
5. [v1 agent se v2 workflow](#5-v1-agent-se-v2-workflow)
6. [Evals](#6-evals)
7. [Groq, Qwen aur 429](#7-groq-qwen-aur-429)
8. [Tests aur CI](#8-tests-aur-ci)
9. [Security aur privacy](#9-security-aur-privacy)
10. [Known gaps: khud maan lo](#10-known-gaps-khud-maan-lo)
11. [Scale](#11-scale)
12. [Resume bullets ka defence](#12-resume-bullets-ka-defence)
13. [2 minute ka pitch](#13-2-minute-ka-pitch)
14. [Cross-question cheat sheet](#14-cross-question-cheat-sheet)

---

## 1. Ek nazar mein

**Problem** ([README.md:44](../README.md#L44)): chhote businesses payments ka hisaab WhatsApp groups mein free text mein rakhte hain, English aur Hinglish mix mein ("Sharma Traders, Jaipur received ₹15,000, UTR12345"). KhataAI use Google Sheets ledger, roz ki WhatsApp summary aur live dashboard mein badalta hai.

```mermaid
flowchart LR
    SCH["Task Scheduler<br/>30 min / 21:00"] --> CL["client.py"]
    BTN["Dashboard button"] --> CL
    WA["WhatsApp groups<br/>(keyword wale)"] --> WMCP["WhatsApp MCP"] --> CL
    CL --> G["LangGraph workflow (Python)<br/>SQLite dedup, file lock"]
    G -- "sirf message text" --> LLM["Groq + Qwen<br/>tools = 0"]
    LLM -- "JSON" --> G
    G --> GMCP["Sheets MCP"] --> SH[("Google Sheet")]
    SH --> SUM["summary.py 21:00"] --> CHAT["WhatsApp summary chat"]
    SH --> DASH["dashboard.py"]
```

| Entry point | Kab chalta hai | Kya karta hai | Direction |
|---|---|---|---|
| [client.py](../client.py) | Har 30 min (Task Scheduler) ya dashboard button | Naye messages → Sheet | WhatsApp padhta, Sheet likhta |
| [summary.py](../summary.py) | Roz 21:00 | Aaj ke totals → WhatsApp | Sheet padhta, WhatsApp likhta |
| [dashboard.py](../dashboard.py) | Jab kholo | KPIs, filters, charts | Sheet sirf padhta |

Dashboard aur summary same `compute_stats()` use karte hain ([dashboard.py:12](../dashboard.py#L12), [dashboard.py:133](../dashboard.py#L133)), isliye numbers match karte hain (ek hi rows par).

**Interview mein ek line mein:** "KhataAI WhatsApp ke payment messages ko LangGraph workflow se Google Sheets ledger mein badalta hai, jahan LLM sirf text se JSON banata hai, aur baaki I/O aur math Python karta hai."

---

## 2. Ek message ka safar

Example: `[2026-10-25 11:09:33] Chat: Test Payments From: Ravi: Sharma Traders received 15000 UTR12345`

| Step | Node | Exact lines | Kya hota hai |
|---|---|---|---|
| 1 | `discover_groups` | [core/whatsapp.py:26-34](../core/whatsapp.py#L26-L34) | Sirf `@g.us` groups jinke naam mein keyword ho (`sales`, `payment`, `finance`…, [core/config.py:56-65](../core/config.py#L56-L65)) |
| 2 | `fetch_messages` | [core/whatsapp.py:50-51](../core/whatsapp.py#L50-L51), [:61](../core/whatsapp.py#L61) | Har group ke aakhri 20 messages, timestamp regex se todna |
| 3 | `filter_new` | [core/graph.py:41-42](../core/graph.py#L41-L42) | Duplicates hatao, SQLite mein jo pehle process hue unhe hatao |
| 4 | `extract_transactions` | [core/extractor.py:76-77](../core/extractor.py#L76-L77), [:87-88](../core/extractor.py#L87-L88), [:103](../core/extractor.py#L103) | Bina text wale media hatao, 5-5 ke batch, Pydantic validate |
| 5 | `write_to_sheet` | [core/sheets.py:40-48](../core/sheets.py#L40-L48), [:56-57](../core/sheets.py#L56-L57) | Python range nikalta hai, `update_cells`, `updatedRows` verify |
| 6 | `mark_processed` | [core/graph.py:67-68](../core/graph.py#L67-L68) | Write ke baad hi SQLite mein save |

Pipeline ki 5 paths ([README.md:211-217](../README.md#L211-L217), routers [core/graph.py:74-87](../core/graph.py#L74-L87)):

| Situation | Route | Mark? |
|---|---|---|
| Naye messages, transactions mile | filter → extract → write → mark | Haan |
| Koi naya message nahi | filter → END | Zaroorat nahi |
| LLM do baar fail | extract → END | Nahi |
| Sirf chit-chat (0 transactions) | extract → mark | Haan |
| Sheet write fail | write → END | Nahi |

Rule: messages tabhi mark hote hain jab unka kaam poora ho chuka ho. Error par exception nahi, `error` key banti hai ([core/graph.py:48-50](../core/graph.py#L48-L50)).

**Interview mein ek line mein:** "Group keyword se chunta hoon, naye messages SQLite se chhaanta hoon, LLM se JSON banwata hoon, Python Sheet mein likhta hai, aur likhne ke baad hi messages mark hote hain, error par kuch mark nahi hota to agla run retry karta hai."

---

## 3. File by file

### core/config.py
- `.env` ka path file ki location se banta hai, cwd se nahi: [core/config.py:9-11](../core/config.py#L9-L11).
- Zaroori env vars missing ho to turant `KeyError` (`required_env`, [:20-22](../core/config.py#L20-L22)); sirf `DEMO_MODE` chhoot deta hai.
- Flags `"true"` string se padhe jaate hain (`1` ya `yes` kaam nahi karta): [:36-37](../core/config.py#L36-L37).
- `USE_SAMPLE_DATA` WhatsApp server skip karta hai ([:76](../core/config.py#L76)), `DRY_RUN` Sheets server skip karta hai ([:77](../core/config.py#L77)); dono saath mein ho to koi MCP server start nahi hota ([:79-80](../core/config.py#L79-L80)).
- Streamlit Cloud par copy hamesha demo mode mein chalti hai: [:15-16](../core/config.py#L15-L16).

### core/whatsapp.py
- `parse_message` ([:82-90](../core/whatsapp.py#L82-L90)) message ko `(timestamp, content)` mein todta hai aur media tag hata deta hai ([:76-79](../core/whatsapp.py#L76-L79)).
- Caption ke bina image: content khaali, to `extract` use hata deta hai ([core/extractor.py:77](../core/extractor.py#L77)). Caption ke saath image normal message hai.
- `list_messages` mein `include_context=False`, warna har message 2-3 baar aata hai: [:50-51](../core/whatsapp.py#L50-L51).

### core/extractor.py
- Prompt: numbered messages ([:93-94](../core/extractor.py#L93-L94)); sirf `content` jaata hai, timestamp nahi.
- `Transaction` schema ([:10-19](../core/extractor.py#L10-L19)): `amount` aur `source` zaroori, `status` sirf `Received/Pending/Unknown`.
- Retry: `for attempt in range(2)` ([:97](../core/extractor.py#L97)); galti ka message prompt mein jodte hain ([:98-100](../core/extractor.py#L98-L100)).
- Rate limit alag level par: `ChatGroq(..., max_retries=6)` ([:82](../core/extractor.py#L82)).
- `to_row` ([:65-71](../core/extractor.py#L65-L71)): Date & Time aur Original Message Python copy karta hai, LLM nahi.
- `source` range check ([:104-106](../core/extractor.py#L104-L106)): warna `parsed[t.source - 1]` galat message ka timestamp laga deta.

### core/sheets.py
- Range: `n = len(await get_all_rows(...))`, `first, last = n + 1, n + len(rows)` ([:40-41](../core/sheets.py#L40-L41)); `A{first}:J{last}` ([:46](../core/sheets.py#L46)).
- Server error text return kar sakta hai, exception nahi, isliye `updatedRows` ginte hain ([:50-57](../core/sheets.py#L50-L57)).
- `read_ledger` rows ko 10 columns tak pad karta hai ([:24-27](../core/sheets.py#L24-L27)).

### core/db.py
- Key poora raw message string hai: `processed_msg(msg_text TEXT PRIMARY KEY)` ([:13](../core/db.py#L13)).
- `INSERT OR IGNORE` se save idempotent ([:21](../core/db.py#L21)).
- Har call par naya short-lived connection, kyunki Streamlit alag thread se pipeline chalata hai ([:6-10](../core/db.py#L6-L10)).

### core/lock.py
- `os.O_CREAT | os.O_EXCL` se atomic lock file ([:25](../core/lock.py#L25)). Doosra run `PipelineBusy` uthata hai.
- Stale rule: 15 minute se purani lock hata do ([:7](../core/lock.py#L7), [:18-22](../core/lock.py#L18-L22)); scheduled run 10 min mein kill hota hai ([scripts/register_tasks.ps1:30](../scripts/register_tasks.ps1#L30)).
- `client.py` busy hone par exit 0 ([client.py:32-35](../client.py#L32-L35)); dashboard warning dikhata hai ([dashboard.py:65-66](../dashboard.py#L65-L66)).

### core/graph.py
- State: `PipelineState` ([:11-17](../core/graph.py#L11-L17)); tools alag `Context` mein ([:20-23](../core/graph.py#L20-L23)).
- `run_pipeline` lock ke andar chalta hai ([:114-118](../core/graph.py#L114-L118)); client.py aur dashboard dono yahi use karte hain.

### summary.py
- Koi LLM nahi: `rows_for_day` → `compute_stats` → `format_summary` ([:101-102](../summary.py#L101-L102)).
- Indian format `format_inr` ([:25-33](../summary.py#L25-L33)): `145000` → `₹1,45,000`.
- Feedback-loop guard `check_target` ([:83-95](../summary.py#L83-L95)): summary kisi monitored group mein nahi jaati, warna agla client run use transaction samajh leta.
- "Aaj" ka matlab message ka timestamp hai, ingestion ka nahi.

### dashboard.py
- `@st.cache_data(ttl=60)` ([:27](../dashboard.py#L27)); "Run pipeline now" wahi `run_pipeline()` ([:61-74](../dashboard.py#L61-L74), [:121-125](../dashboard.py#L121-L125)).
- Demo mode mein button disabled ([:119-120](../dashboard.py#L119-L120)).
- Charts `amount_bars` ([:41-58](../dashboard.py#L41-L58)): "Amount by client" ki height clients ki ginti ke saath badhti hai (kam se kam 30 px per client), warna 11 clients par bars ek doosre par chadh jaati thin aur labels chhup jaate the. Ye demo video record karte waqt dikha aur fix hua (commit `ffa4fdd`).

**Interview mein ek line mein:** "Har file ek kaam karti hai: whatsapp.py padhta hai, extractor.py JSON validate karta hai, sheets.py range nikaal kar likhta hai, db.py aur lock.py duplicate rokte hain, aur graph.py in sabko ek workflow mein jodta hai."

---

## 4. MCP

MCP (Model Context Protocol) ek standard hai jisse app bahar ki services ke "tools" ko ek jaise tareeke se call karti hai. Is project mein do local servers hain ([core/config.py:41-54](../core/config.py#L41-L54)), dono `stdio` par:

| Server | Tools jo use hote hain | Kahan |
|---|---|---|
| WhatsApp | `list_chats`, `list_messages`, `send_message`, `get_chat` | [core/whatsapp.py:17](../core/whatsapp.py#L17), [:50](../core/whatsapp.py#L50), [:94](../core/whatsapp.py#L94), [summary.py:89](../summary.py#L89) |
| Google Sheets | `get_sheet_data`, `update_cells` | [core/sheets.py:12](../core/sheets.py#L12), [:43](../core/sheets.py#L43) |

Sabse zaroori design: tools **Python code** call karta hai, LLM nahi ([core/extractor.py:82](../core/extractor.py#L82), koi tool bind nahi). README ka kehna: [README.md:226](../README.md#L226).

Limitation: har tool call par server dobara start hota hai (~6 s, [README.md:428](../README.md#L428)).

**Interview mein ek line mein:** "MCP ek standard protocol hai; yahan WhatsApp aur Sheets alag MCP servers hain, lekin unke tools sirf Python call karta hai, LLM ko koi tool nahi milta."

---

## 5. v1 agent se v2 workflow

| | v1 | v2 |
|---|---|---|
| LLM ka kaam | 8 Sheets tools khud call karta tha | Sirf text → JSON |
| Tools | 8 | 0 |
| Loop | `while True`, koi limit nahi | Koi loop nahi, ek retry |
| Date aur original message | LLM likhta tha | Python copy karta hai |
| Mark kab | Kisi bhi write ke baad | Sirf successful write ke baad |
| Structure | 150 lines ki script | `core/` package + typed graph |

([README.md:180-188](../README.md#L180-L188)). Wajah: galat row counts, junk rows (caption-less images par bhi), unbounded loop ([README.md:412](../README.md#L412), [:237](../README.md#L237)).

- **Agent:** LLM tay karta hai agla kadam. **Workflow:** kadam code mein tay hain, LLM sirf ek step ke andar kaam karta hai.
- LangGraph yahan workflow engine hai, agent nahi: routers plain `if/else` hain ([core/graph.py:74-87](../core/graph.py#L74-L87)).
- Honest: is size par plain async function bhi chalta. LangGraph se typed state, chhote nodes aur declared routes mile, extra dependency aur indirection ki keemat par. Checkpoints, cycles, parallelism use nahi hue.
- v1 ka code git history mein nahi hai (pehle commit `2f98eb2` mein hi v2 hai); sirf README ka table hai.

**Interview mein ek line mein:** "v1 mein LLM 8 Sheets tools ke saath khud tay karta tha, isliye galat rows aur unbounded loop aaye; v2 mein kadam LangGraph mein fixed hain aur LLM sirf text se JSON banata hai."

---

## 6. Evals

**Do sets** ([README.md:246-249](../README.md#L246-L249)):

| Set | Messages | Kaam |
|---|---|---|
| [evals/dataset.jsonl](../evals/dataset.jsonl) (dev) | 62 | Galtiyan dhoondhna, prompt tune |
| [evals/heldout.jsonl](../evals/heldout.jsonl) | 30 | Tuning mein kabhi nahi, naye naam aur wording ("jama", "lac") |

Default dev hai ([evals/run_evals.py:38](../evals/run_evals.py#L38)); held-out ko `--dataset` se jaan-boojh kar dena padta hai. Test overlap rokta hai ([tests/test_scoring.py:63-66](../tests/test_scoring.py#L63-L66)); par "kabhi tuning mein nahi dekha" sirf discipline hai, code ise enforce nahi karta.

**Matching** ([evals/scoring.py:65-79](../evals/scoring.py#L65-L79)): har message ke predicted aur gold transactions greedy pair hote hain, `pair_score` mein `amount` ke 2 points ([:60-62](../evals/scoring.py#L60-L62)). Bache hue predicted = false positive, bache hue gold = false negative.

**Metrics** ([evals/scoring.py:112-133](../evals/scoring.py#L112-L133)):
- Precision = `tp / (tp + fp)`; Recall = `tp / (tp + fn)`.
- Field accuracy = sirf **matched** pairs ke 8 fields (normalise karke: case, `UTR:` prefix, numeric amount).
- Hallucinated = gold mein field khaali, LLM ne bhar diya ([:85-91](../evals/scoring.py#L85-L91)); 6 text fields par, `tp * 6` ke upar.
- "Fully correct" = koi extra, koi miss, koi galat field nahi ([:103](../evals/scoring.py#L103)).

**Results** ([README.md:264-267](../README.md#L264-L267)), `qwen/qwen3.8-27b`, batch 5, 3 runs:

| Prompt | Set | Precision | Recall | Field acc. | Hallucinated | Fully correct |
|---|---|---|---|---|---|---|
| v1 | dev | 100% | 100% | 97.5% | 1.4% | 90.3% |
| v2 | dev | 98.3% | 100% | 100% | 0% | 98.4% |
| v1 | held-out | 100% | 100% | 94.8% | 2.9% | 80.0% |
| v2 | held-out | 96.7% | 100% | **100%** | 0% | 96.7% |

**v1 → v2 prompt fark** (sirf 2 jagah): `shop_name`, `client_name`, `location` ki definitions ([evals/prompts/v2.txt:5-9](../evals/prompts/v2.txt#L5-L9)), aur `status` ki definition ([v2.txt:11-12](../evals/prompts/v2.txt#L11-L12)). v1 ki galtiyan (dev): business naam `client_name` mein (4 messages), shop name mein city (1), status guess `Received` jab message mein paid/due nahi tha (1).

**Precision kyun girī:** do false positives, dono order/delivery messages, dono `Pending`:
- Held-out: `Kal Verma ji ke yahan 50 bori cement deliver karni hai` → `amount "50"`.
- Dev: `Sharma Traders ko 200 carton aur bhejne hain` → `amount "0"`.

Field accuracy matched pairs par nikalti hai, isliye false positive sirf precision girata hai. Kaaran (hypothesis, test nahi hua): v2 ki "expected later" wording ([v2.txt:11-12](../evals/prompts/v2.txt#L11-L12)). Fix ideas: `amount > 0` check, prompt rule, zyada negative cases.

Caveats: synthetic, khud label kiye, chhote sets, `temperature=0` isliye teeno runs same hain. Isse "directional evidence" bolo, "proof" nahi.

**Interview mein ek line mein:** "Dev set se galtiyan dekh kar prompt tune kiya aur 30 messages ka held-out set kabhi tuning mein nahi chhua; v2 se held-out field accuracy 94.8% se 100% hui, precision 96.7% par aayi kyunki ek delivery message transaction ban gaya."

---

## 7. Groq, Qwen aur 429

- **Kyun Groq/Qwen:** repo mein Qwen chunne ki wajah likhi nahi. Jo likha hai: free tier kaafi hai ([README.md:322](../README.md#L322)), model env se badalta hai ([core/config.py:25](../core/config.py#L25)), evals mein `--model` flag ([evals/run_evals.py:234](../evals/run_evals.py#L234)). Apni asli wajah khud batana.
- **429 problem** ([README.md:273](../README.md#L273)): 20 messages ek call mein ~1,900 output tokens, free tier ki limit 1,000/min, to har retry par 429 aata aur run kabhi poora nahi hota. Wait karne se ye theek nahi hota kyunki badi request chhoti nahi hoti.
- **Fix:** `EXTRACT_BATCH_SIZE=5` ([core/config.py:31-32](../core/config.py#L31-L32)), loop ([core/extractor.py:84-88](../core/extractor.py#L84-L88)), `max_retries=6` ([:82](../core/extractor.py#L82)) jo `Retry-After` follow karta hai.
- **Eval mein** 429 ko model ki galti nahi ginte: 65 s ruk kar retry ([evals/run_evals.py:40-41](../evals/run_evals.py#L40-L41), [:78-86](../evals/run_evals.py#L78-L86)). Detection `"429" in error` string match hai.
- **Trade-off:** ~24 s per call (v2 dev report: 943.6 s / 39 calls), v2 prompt ka input v1 se ~36% zyada (16,218 vs 11,967 tokens). Ek chunk fail = poora run fail ([core/extractor.py:84-85](../core/extractor.py#L84-L85)).
- Groq ki current limits aur data policy verify nahi ki, console aur terms dekho.

**Interview mein ek line mein:** "20 messages ek call mein Groq ke per-minute output limit se takraate the, retry se kuch nahi hota kyunki request hi badi thi, isliye 5-5 ke batch kiye aur Retry-After ke saath retries lagaye."

---

## 8. Tests aur CI

`pytest` ke 22 test cases pass hote hain (`uv run --frozen pytest -q`). CI: [.github/workflows/ci.yml](../.github/workflows/ci.yml) push aur PR par yahi chalata hai.

| File | Kya prove karta hai |
|---|---|
| [tests/test_extractor.py](../tests/test_extractor.py) | FakeLLM ke saath: `<think>` aur fences parse, amount safai, timestamp/text Python se, media LLM tak nahi, ek retry, `source` range, chunking, ek chunk fail = run fail |
| [tests/test_scoring.py](../tests/test_scoring.py) | Normalisation, multi-transaction pairing, fp/fn, hallucination, aggregate, held-out overlap nahi, dataset well-formed |
| [tests/conftest.py](../tests/conftest.py) | Dummy env vars ([:8-9](../tests/conftest.py#L8-L9)), kyunki `core.config` import par unhe padhta hai |

**Jo tested nahi hai:** `core/graph.py` ke 5 paths (README [:209](../README.md#L209) ka "covered by tests" repo ke tests se match nahi karta), `sheets.py` ka range math, `db.py`, `lock.py`, `whatsapp.py` ka keyword filter, `summary.py` (`format_inr`, `compute_stats`, guard), dashboard. LLM ki accuracy tests se nahi, evals se naapi jaati hai (manual, CI mein nahi).

**Interview mein ek line mein:** "22 offline tests FakeLLM ke saath extractor ka contract aur scorer check karte hain aur CI mein chalte hain; graph, Sheet range, dedup aur lock ke tests abhi nahi hain."

---

## 9. Security aur privacy

**LLM ko kya jaata hai:** fixed prompt + numbered message text ([core/extractor.py:93-94](../core/extractor.py#L93-L94)), sirf naye, sirf keyword groups ke, sirf text wale. **Nahi jaata:** group naam, sender, timestamp, JIDs, media files, Sheet data, credentials. LLM ko koi tool nahi.

**Phir bhi:** message text ke andar bank account, GST, UTR, naam jaate hain (LLM ko wahi nikaalne hain); group ki saari chit-chat bhi jaati hai; keyword match broad hai (substring); Groq third-party processor hai (retention policy verify nahi).

**Untrusted input:** group ka koi member LLM ko influence kar sakta hai. Tools na hone se asar seemit hai (galat row, koi action nahi). Bachav: Pydantic types, `status` Literal, `source` range. Nahi hai: `amount > 0` ya upar ki hadd. Ledger claims record karta hai, verified payments nahi.

**Network:** dashboard `localhost` par ([.streamlit/config.toml:3](../.streamlit/config.toml#L3)). WhatsApp bridge ka REST server (sibling repo `whatsapp-mcp`, `main.go:778`, `:909`, endpoints `/api/send` `:681`) `":8080"` par sunta hai, yaani saari interfaces par, aur grep mein auth ka koi sign nahi mila. Fix: `127.0.0.1:%d` bind karo.

**Supply chain:** `mcp-google-sheets@latest` bina pin ke chalta hai aur uske env mein service-account key hai ([core/config.py:44-47](../core/config.py#L44-L47)).

**Data at rest:** `.gitignore` achha hai (`.env`, keys, `*.db`, logs). Bridge saare chats local SQLite mein rakhta hai, sirf keyword groups nahi. `processed_msg.db` mein poora text hai.

**Interview mein ek line mein:** "LLM ko sirf naye messages ka text jaata hai, bina group, sender ya timestamp ke, aur koi tool nahi, isliye wo sirf galat row likhwa sakta hai, kuch kar nahi sakta; par message text mein financial identifiers Groq ko jaate hain, aur bridge ka REST API sab interfaces par sunta hai, jise main localhost par bind karunga."

---

## 10. Known gaps: khud maan lo

| # | Gap | Asar | Fix |
|---|---|---|---|
| 1 | **At-least-once, exactly-once nahi.** Write ke baad aur mark se pehle crash (ya write apply hone ke baad timeout) | Agle run mein duplicate rows, totals double | Write idempotent: likhne se pehle Sheet mein `(Date & Time, Original Message)` check ([core/sheets.py:40](../core/sheets.py#L40) pe data pehle se padha jaata hai) |
| 2 | Full-text dedup key ([core/db.py:13](../core/db.py#L13)): group naam, sender naam, timestamp text mein | Rename par duplicates; same second ke identical messages **kho** sakte hain | `(chat_jid, msg_id)` key; bridge `format_message` text messages ki ID print nahi karta (sirf media, `whatsapp.py:104-105`) |
| 3 | Sirf aakhri 20 messages per group, sirf 100 chats | Busy group ke purane messages kabhi fetch nahi | "last seen" cursor, webhook |
| 4 | Ek chunk fail = poora run fail ([core/extractor.py:84-85](../core/extractor.py#L84-L85)) | Bade runs mein kabhi progress nahi | Har chunk ke baad write + mark (idempotent write ke saath) |
| 5 | Precision: delivery messages | Junk Pending row | `amount > 0`, prompt rule, naye negative cases |
| 6 | Bridge REST API sab interfaces par | LAN se message bhejna sambhav | `127.0.0.1` bind, token |
| 7 | `mcp-google-sheets@latest` unpinned | Credentials ke saath third-party code auto-update | Exact version pin |
| 8 | Keyword match broad ([core/whatsapp.py:32](../core/whatsapp.py#L32)) | Anjaan group ka chat bhi Groq ko | Exact group allowlist |
| 9 | Sheet formula injection (unverified) | `=` se shuru text formula ban sakta hai agar `USER_ENTERED` mode ho | Text ke aage `'` lagao |
| 10 | Graph ke tests nahi | Regression ka khatra | FakeLLM + fake tools ke saath 5 paths |

**README mein ye lines code se match nahi karti** (theek karna chahiye):
1. [README.md:49](../README.md#L49) "One LLM call per run": code 5-5 ke batch mein calls karta hai.
2. [README.md:51](../README.md#L51), [:233](../README.md#L233), [:413](../README.md#L413): "Never duplicate / Exactly-once".
3. [README.md:209](../README.md#L209): "All five paths are covered by tests".
4. [README.md:269](../README.md#L269): "5 of v1's 6 failures client_name wali"; report ke hisaab se 4 messages client_name wale hain, paanchwa shop_name mein city ka.

**Interview mein ek line mein:** "Mujhe pata hai ki ye at-least-once hai: write aur mark ke beech crash par duplicate ban sakta hai, aur fix hai write ko idempotent banana."

---

## 11. Scale

1 lakh messages/din ≈ 1.2 msg/s, yaani har 30 min run mein ~2,100 messages. Pehle kya tootega:

| Kya tootega | Kyun | Kab |
|---|---|---|
| Messages chhootenge | 20 per group cap ([core/config.py:30](../core/config.py#L30)) | Abhi bhi, busy group par |
| Fetch ka time | Groups sequential ([core/whatsapp.py:48](../core/whatsapp.py#L48)), ~6 s per call; 100 groups ≈ 10 min = scheduler ki kill limit | ~100 groups |
| LLM loop | ~417 calls per run, ~24 s per call ≈ 2.8 ghante | Isi scale par |
| Free tier ceiling | ~12 messages/min ≈ 17k/din (README ke 1,000 tokens/min par, limits verify nahi) | 1 lakh se bahut neeche |
| All-or-nothing run | Per-chunk fail 0.5% (maana hua) → run safal hone ka chance ~12% | Bade runs |
| Sheet | ~10M cells limit (confirm karo) → 30k rows/din par ~33 din; har write poori Sheet padhta hai ([core/sheets.py:40](../core/sheets.py#L40)) | Hafton mein |
| Dashboard/summary | Poora ledger memory mein ([dashboard.py:27-35](../dashboard.py#L27-L35), [summary.py:101](../summary.py#L101)) | Lakhon rows |

**Aage ka raasta:** pehle measure karo (transaction %, rows/din, latency). Stage 1: cursor, concurrency, har chunk ke baad idempotent write, sasta pre-filter (recall evals se naapo). Stage 2: WhatsApp Business API webhook → queue → workers → Postgres (`UNIQUE(chat_jid, msg_id)`, `ON CONFLICT DO NOTHING`) → dashboard SQL se, Sheet sirf export.

**Interview mein ek line mein:** "Ye 100-500 messages/din ke liye hai; 1 lakh par fetch cap, sequential LLM calls aur Sheets bottleneck banenge, to webhook + queue + Postgres lagakar scale karunga, jo exactly-once ka bhi fix hai."

---

## 12. Resume bullets ka defence

Reality check: local `processed_msg.db` mein sirf ~16 messages processed hain (test group); koi real users nahi. "Live Demo" sirf dashboard hai fictional data par, "Run pipeline now" wahan disabled ([dashboard.py:119-120](../dashboard.py#L119-L120)).

Demo video: [docs/KhataAI-demo.mp4](KhataAI-demo.mp4) (1:48, bina awaaz), README ([README.md:56](../README.md#L56)) aur portfolio ke teen pages (index, projects, project-khataai) se linked. Isme terminal scenes asli runs ke output se bane hain (7 messages → 5 transactions, wrong key par exit 1, 22 tests pass); dashboard, WhatsApp aur Sheet ke shots demo data ya purane real screenshots hain. Poochhe jaane par saaf bolo ki video code se banai gayi, screen recording nahi, aur Step 2 dry-run mode mein sample data par chala (Sheet likhna nahi dikhaya, uske liye Sheet ka screenshot hai).

| Bullet | Defend kar sakte ho | Overclaim, isliye soft karo |
|---|---|---|
| 1. "Built LangGraph + MCP pipeline… 10-field ledger, ending manual entry" | [core/graph.py:90-108](../core/graph.py#L90-L108), [core/config.py:41-54](../core/config.py#L41-L54), [core/sheets.py:4-8](../core/sheets.py#L4-L8) | "ending manual entry" → "automating"; tested on a live test group |
| 2. "92-message eval suite… 94.8% to 100%" | 62+30, [evals/scoring.py](../evals/scoring.py), 22 tests | Precision 100 → 96.7 bullet mein add karo; set English+Hinglish |
| 3. "Replaced agent… preventing duplicate rows" | [core/extractor.py:82](../core/extractor.py#L82), [core/db.py:13](../core/db.py#L13), [core/lock.py:25](../core/lock.py#L25) | "preventing" → "prevent on retries and overlapping runs"; crash window baaki hai |

**Behtar wording:**
1. Built a LangGraph and MCP pipeline that turns WhatsApp payment chats into a 10-column Google Sheets ledger, with a daily summary and dashboard, tested end-to-end on a live WhatsApp test group.
2. Built a 92-message English/Hinglish eval harness (62 dev, 30 held-out); prompt iteration lifted held-out field accuracy 94.8% to 100% (precision 100% to 96.7%).
3. Re-architected a tool-calling agent into a validated-JSON workflow (LLM has zero tools); SQLite dedup, commit-after-write and a file lock prevent duplicate rows on retries and overlapping runs.

Rule: resume mein wahi jo 30 second mein code ya number se dikha sako. "v1 dikhao?" par seedha bolo ki wo kept nahi hua, README table mein documented hai. Agar v1 kisi aur ke repo se start hua tha, to wo saaf bolo.

---

## 13. 2 minute ka pitch

Structure: problem → kya banaya → kaise kaam karta hai → sabse bada decision → reliability → result → kya improve karunga.

### Hinglish (~310 shabd)

**Problem.** Chhote businesses payments ka hisaab WhatsApp groups mein free text mein rakhte hain: 'Sharma Traders, Jaipur ne ₹15,000 bheje, UTR12345'. English aur Hinglish mix. Is chat se hisaab nikalna manual aur galtiyon se bhara kaam hai.

**Kya banaya.** Maine KhataAI banaya. Ye in messages ko apne aap Google Sheets ledger mein badalta hai, roz raat 9 baje WhatsApp par summary bhejta hai, aur ek live Streamlit dashboard dikhata hai.

**Kaise kaam karta hai.** Har 30 minute mein ek LangGraph workflow chalta hai: WhatsApp MCP server se payment groups ke naye messages aate hain, SQLite se duplicate hat jaate hain, phir Qwen (Groq par) sirf text leke validated JSON deta hai. Python Google Sheets MCP server se rows likhta hai, aur tab messages processed mark hote hain.

**Sabse bada decision.** LLM ko koi tool nahi diya. v1 mein LLM ek agent tha jo 8 Sheets tools call karta tha, aur galat row counts, junk rows aur kabhi na rukne wala loop aaye. v2 mein LLM sirf text se JSON banata hai. Row range, date, original message, sab Python tay karta hai. Agent nahi, predictable workflow.

**Reliability.** Messages sirf successful Sheet write ke baad mark hote hain, to kuch khota nahi. File lock scheduler aur dashboard ko overlap nahi hone deta. LLM output Pydantic se validate hota hai, ek retry ke saath. Eval ne dikhaya ki 20 messages ek call mein Groq ki 429 limit todte hain, to 5-5 ke batch kiye.

**Result.** 62 dev aur 30 held-out hand-labelled messages ka eval banaya. Prompt v1 se v2 mein held-out par field accuracy 94.8% se 100% hui, precision 100% se 96.7% ho gayi, kyunki ek delivery message ko galti se transaction maan liya.

**Kya improve karunga.** Sabse pehle exactly-once gap: write aur mark ke beech crash par duplicate ban sakta hai, to write ko idempotent banaunga aur Message-ID dedup lagaunga. Scale ke liye Sheets ki jagah database, aur polling ki jagah webhook plus queue.

### English (~310 words)

**Problem.** Small businesses track payments in WhatsApp groups as free text, like "Sharma Traders, Jaipur sent ₹15,000, UTR12345", in mixed English and Hinglish. Turning that into accounts is manual and error-prone.

**What I built.** I built KhataAI. It automatically turns those messages into a Google Sheets ledger, sends a daily summary to WhatsApp at 9 PM, and powers a live Streamlit dashboard.

**How it works.** Every 30 minutes a LangGraph workflow runs. A WhatsApp MCP server fetches new messages from the payment groups, SQLite drops duplicates, and a Qwen model on Groq turns just the message text into validated JSON. Python then writes the rows through a Google Sheets MCP server, and only after that are the messages marked as processed.

**Biggest decision.** I gave the LLM no tools. In v1 it was an agent calling eight Sheets tools itself, which gave wrong row counts, junk rows and a loop that never stopped. In v2 the LLM only turns text into JSON, and Python decides the row range, the date and the original message. A predictable workflow, not an agent.

**Reliability.** Messages are marked only after a successful Sheet write, so nothing is lost. A file lock keeps the scheduler and the dashboard button from overlapping, and Pydantic validates the LLM output, with one retry. My eval also showed that 20 messages per call hit Groq's 429 rate limit, so I send batches of five.

**Result.** I built an eval with 62 dev and 30 held-out hand-labelled messages. Prompt v2 raised held-out field accuracy from 94.8% to 100%, but precision fell from 100% to 96.7% because a delivery message was misread as a transaction.

**What I'd improve.** Next, I'd close the exactly-once gap: a crash between the write and the mark can create a duplicate, so I'd make the write idempotent and add Message-ID dedup. For scale, I'd move from Sheets to a database, and from polling to a webhook plus a queue.

Time kam pade to Reliability ka "Pydantic" wala sentence aur Result ka "precision" wala hissa kaat do, par precision ka sawaal ke liye taiyaar raho.

---

## 14. Cross-question cheat sheet

| Sawaal | Jawab (ek-do line) |
|---|---|
| LangGraph kyun, if/else bhi chalta? | Chalta. Typed state, chhote nodes aur declared routes ke liye liya; loops ya checkpoints use nahi hue. |
| Agent aur workflow mein fark? | Agent mein LLM agla kadam tay karta hai; workflow mein code. Yahan routers plain `if/else` hain. |
| Exactly-once hai? | Nahi, at-least-once. Kuch khota nahi, par write aur mark ke beech crash par duplicate sambhav; fix idempotent write. |
| Full-text dedup ki kami? | Key mein group/sender naam aur timestamp hain: rename par duplicate, same-second identical messages kho sakte hain. Behtar `(chat_jid, msg_id)`. |
| 100% field accuracy ka matlab? | Sirf matched transactions ke 8 fields; precision 96.7%, fully correct 96.7%. |
| Held-out kyun? | Dev par tune kiya, held-out par check, taaki overfitting pata chale. Test sirf overlap rokta hai. |
| 429 kya thi? | 20 messages ~1,900 output tokens vs 1,000/min limit; wait se theek nahi, batch 5 se hui. |
| Qwen kyun? | Repo mein wajah nahi; free tier par chala, model env se badalta hai. (Apni wajah batao.) |
| LLM ko kya jaata hai? | Sirf naye messages ka text; group, sender, timestamp, media, Sheet nahi. Tools nahi. |
| Prompt injection? | Koi member LLM ko influence kar sakta hai; tools nahi, to zyada se zyada galat row. |
| 1 lakh messages/din? | Fetch cap, sequential LLM, Sheets pehle tootenge; webhook + queue + Postgres. |
| Tests? | 22 offline tests extractor aur scorer ke; graph, Sheet, dedup, lock ke nahi. |
| Real users/data? | Prototype, test group par ~16 messages; production claim nahi. |
| v1 dikhao? | Kept nahi hua; README table mein documented hai. |
