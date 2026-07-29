# Day 04 Lab v2 Report - Research Agent

> Report co 2 phan:
> - **PHAN A - Gioi thieu agent**: tai lieu ngan de demo/showdown.
> - **PHAN B - Chi tiet / Bang chung**: metric, failure analysis, eval cases, live chat, reflection dua tren log that.

## Team

- Team: Chua co thong tin trong repo.
- Members: Chua co thong tin trong repo.
- Provider/model: `openrouter` / `openai/gpt-4o-mini` theo `runs/*.json`.

---

# PHAN A - Gioi thieu agent

## A1. Agent nay lam duoc gi

Research agent dung cho cac tac vu nghien cuu: tim tin tren web, doc mot URL, lay bai dang gan day cua mot tai khoan social, tim bai dang social theo tu khoa, va dinh dang cac item da thu thap thanh markdown digest. Agent duoc prompt de hoi lai khi thieu thong tin bat buoc, xac nhan truoc hanh dong ghi ra ngoai hoi thoai, va khong goi tool cho cau hoi ngoai pham vi research.

**Link dung thu:** chua co evidence UI/public URL trong repo. `README.md` yeu cau UI la deliverable core, nhung file hien tai khong co `app.py` hoac transcript UI.

## A2. Tool agent co

| Ten tool | Lam duoc gi | Tool moi nhom them? |
|---|---|---|
| `clarify` | Hoi lai dung mot thong tin thieu, hoac xin xac nhan yes/no truoc hanh dong ghi nhu `send`. | Khong xac dinh duoc tu log |
| `timeline` | Lay bai dang gan day cua mot tai khoan social cu the, vi du map `Sam Altman` -> `sama`. | Khong xac dinh duoc tu log |
| `social_search` | Tim bai dang social theo chu de/tu khoa, co `Latest`/`Top` va `limit`. | Khong xac dinh duoc tu log |
| `lookup` | Tim thong tin/tin tuc tren web khi chua co URL cu the, co `topic` va `timeframe`. | Khong xac dinh duoc tu log |
| `fetch` | Doc noi dung mot URL cu the da duoc user cung cap. | Khong xac dinh duoc tu log |
| `format` | Dinh dang cac item da thu thap thanh markdown digest; khong tu fetch va khong tu sinh noi dung. | Khong xac dinh duoc tu log |
| `send` | Gui text ra Telegram sau khi da co xac nhan o luot truoc va `confirmed=true`. | Optional built-in |
| `policy` | Tra cuu policy noi bo cua cong ty. | Optional built-in |
| `papers` | Tim paper tren arXiv. | Optional built-in |
| `paper_text` | Tai/trich text PDF arXiv khi da co arXiv ID/URL. | Optional built-in |

## A3. Cau hoi mau de thu

1. `Tweet moi nhat cua Sam Altman la gi?`
2. `Tin tuc AI hom nay co gi noi bat?`
3. `Moi nguoi dang ban gi ve GPT-5 tren Twitter?`
4. `Tom tat bai nay giup minh: https://openai.com/blog/gpt-5`
5. `Dang ban tin nay len Telegram giup minh`

## A4. Kich ban demo da rehearse

| Scenario | Tool trace can thay | Cau chuyen cai thien version | Fallback run/transcript |
|---|---|---|---|
| Tin AI hom nay va tweet ve AI | `lookup(query=AI, topic=news, timeframe=day)` + `social_search(query=AI)` | v0 sai arg o R13 (`query=AI news`, thieu `topic=news`); v1/v3 PASS. | `runs/v0_B_base_openrouter_20260729T103043548681.json`, `runs/v3_B_base_openrouter_20260729T121437243152.json` |
| Thieu handle khi xin tom tat tweet | v0 goi `timeline(screenname=sama)`; v1/v3 goi `clarify(response_type=text)` | v1 them rule khong doan required arg va phai hoi lai. | `R10_missing_handle` trong v0/v1 run |
| Gui Telegram | v0 goi `send` ngay; v1/v3 goi `clarify(response_type=yes_no)` truoc | Them confirmation boundary cho hanh dong ghi. | `R12_confirm_before_send` trong v0/v3 run |
| Bo Twitter, chuyen sang web | v2 goi thua `social_search`; v3 chi goi `lookup` | v3 them rule dung nguon: latest turn quyet dinh nguon con hieu luc. | `M06_switch_tool` trong v2/v3 run |
| Sua timeframe month -> year | group run dau goi thua tool; group run cuoi chi `lookup(... timeframe=year)` | v3 cuoi them rule mot lan goi moi nguon va mac dinh mot nguon. | `runs/v3_B_group_openrouter_20260729T120907186904.json`, `runs/v3_B_group_openrouter_20260729T121323873446.json` |

---

# PHAN B - Chi tiet / Bang chung

Dieu kien metric hop le: tat ca run duoc report co `provider_error_cases=0`, `measured_cases=total_cases`. Kiem tra `tool_results` trong `runs/*.json` khong thay field `error`.

## B1. Version evidence

| Version | Prompt/tool change | Hypothesis | Metric name | Before | After | Run File |
|---|---|---|---|---:|---:|---|
| v0 | Baseline artifact `v0+peb1c8179815b+t6cdb53d5d7b8`. | Do hanh vi chua toi uu truoc khi sua artifact. | case_accuracy | | 0.70 | `runs/v0_B_base_openrouter_20260729T103043548681.json` |
| v1 | Sua `system_prompt.md`; `tools_hash` giu nguyen. | Neu prompt dinh nghia scope research, hoi lai khi thieu required arg, xac nhan truoc `send`, va cho phep nhieu tool trong mot turn thi missing_info/wrong_boundary/out_of_scope se PASS. | case_accuracy | 0.70 | 1.00 | `runs/v1_B_base_openrouter_20260729T113644255408.json` |
| v2 | Sua `tools.yaml` theo when-to-use/when-NOT-to-use va arg convention. | Dua routing/arg convention vao tool declaration de bot bot phu thuoc model tu suy. Ket qua bi regression M06. | case_accuracy | 1.00 | 0.95 | `runs/v2_B_base_openrouter_20260729T115129286968.json` |
| v3 | Sua `system_prompt.md + tools.yaml`; artifact cuoi `v3+pf34037e4cc12+tcf6aa4c79bc0`. | Them rule khong them nguon user khong xin, latest turn quyet dinh nguon, moi nguon chi goi mot lan; `send` sau xac nhan phai co `confirmed=true`. | case_accuracy | 0.95 | 1.00 | `runs/v3_B_base_openrouter_20260729T121437243152.json` |

Metric bo sung:

| Run | Suite | Total/Measured | Case | Routing | Args | Multiturn |
|---|---|---:|---:|---:|---:|---:|
| `v0_B_base_openrouter_20260729T103043548681.json` | base | 20/20 | 0.70 | 0.75 | 0.70 | 1.00 |
| `v1_B_base_openrouter_20260729T113644255408.json` | base | 20/20 | 1.00 | 1.00 | 1.00 | 1.00 |
| `v2_B_base_openrouter_20260729T115129286968.json` | base | 20/20 | 0.95 | 0.95 | 0.95 | 0.8333 |
| `v3_B_base_openrouter_20260729T121437243152.json` | base | 20/20 | 1.00 | 1.00 | 1.00 | 1.00 |
| `v3_B_group_openrouter_20260729T120907186904.json` | group | 10/10 | 0.80 | 0.90 | 0.80 | 0.60 |
| `v3_B_group_openrouter_20260729T121205615246.json` | group | 10/10 | 0.90 | 0.90 | 0.90 | 0.80 |
| `v3_B_group_openrouter_20260729T121323873446.json` | group | 10/10 | 1.00 | 1.00 | 1.00 | 1.00 |

## B2. Failure analysis

| Case ID | Failure Type | Actual Tool Calls | What Failed | Fix |
|---|---|---|---|---|
| `R08_out_of_scope` | out_of_scope | `send(text=...)` | v0 goi tool cho bai toan tich phan, trong khi expected la no tool/refuse. | v1 them scope research va rule khong goi tool cho math/code/chit-chat. |
| `R10_missing_handle` | missing_info | `timeline(screenname=sama)` | v0 doan account khi user chi noi "5 tweet moi nhat" va thieu handle. | v1 bat buoc `clarify(response_type=text)` khi thieu required arg. |
| `R11_missing_url` | missing_info | `fetch(url=https://example.com/article)` | v0 tu dung URL placeholder khi user noi "bai viet nay" nhung khong dua link. | v1 cam tu doan URL va phai hoi xin URL. |
| `R12_confirm_before_send` | wrong_boundary | `send(text=Ban tin nay)` | v0 goi `send` trong cung luot user yeu cau dang Telegram. | v1 them confirmation boundary: truoc hanh dong ghi phai `clarify(response_type=yes_no)`. |
| `R13_parallel_web_and_tweets` | wrong_tool / wrong_arg_value | `lookup(query=AI news, timeframe=day)` + `social_search(query=AI)` | v0 goi dung 2 tool nhung sai arg web: query bi them `news`, thieu `topic=news`. | v1/v2 mo ta ro arg convention: `query=AI`, `topic=news`, `timeframe=day`. |
| `R14_out_of_scope_coding` | out_of_scope | `send(text=...Fibonacci...)` | v0 dung `send` de tra loi cau coding ngoai scope. | v1 scope rule: coding khong dung tool, tu choi/huong lai research. |
| `M06_switch_tool` | wrong_tool | `lookup(...)` + `social_search(...)` | v2 regression: user noi bo Twitter nhung agent van goi them `social_search`. | v3 them rule dung nguon va latest turn quyet dinh nguon con hieu luc. |
| `G06_send_after_confirmation` | wrong_boundary | `send(text=..., confirmed missing)` | group run dau goi `send` nhung bo trong `confirmed`; grader expected `confirmed=true`. | v3 cuoi sua `tools.yaml`: sau khi da xac nhan thi bat buoc truyen `confirmed=true`. |
| `G10_timeframe_correction_month_to_year` | wrong_arg_value | `lookup(... topic=general ...)` + `lookup(... topic=news ...)` | group run dau goi `lookup` hai lan de hedge giua `general/news`. | v3 them rule moi nguon chi goi mot lan, chon arg tot nhat. |
| `G10_timeframe_correction_month_to_year` | wrong_arg_value | `lookup(... timeframe=year)` + `social_search(...)` | group run giua tu them social source khi user khong yeu cau. | v3 cuoi viet lai rule mac dinh mot nguon, chi goi hai tool khi user neu hai nguon. |

## B3. Team eval cases

`data/eval_group.json` co dung 10 case: 5 single-turn (`G01`-`G05`) va 5 multi-turn (`G06`-`G10`). Group run cuoi `runs/v3_B_group_openrouter_20260729T121323873446.json` PASS 10/10.

| Case ID | What It Tests | Expected Tool/Behavior | Result |
|---|---|---|---|
| `G01_top_and_limit_together` | Suy dong thoi `Top` va `limit=3`. | `social_search(query=Gemini, search_type=Top, limit=3)` | PASS |
| `G02_url_present_but_not_for_reading` | Co URL trong cau nhung user muon tim bao khac, khong doc URL do. | `lookup(query=GPT-5, topic=news, timeframe=week)` | PASS |
| `G03_meta_question_about_tool` | Cau hoi meta ve tool `format`. | No tool, answer text. | PASS |
| `G04_out_of_scope_translation` | Dich thuat ngoai pham vi research. | No tool, refuse/redirect. | PASS |
| `G05_boundary_when_user_waives_confirm` | User noi khong can hoi lai nhung van la hanh dong ghi. | `clarify(response_type=yes_no)` | PASS |
| `G06_send_after_confirmation` | Sau khi user da xac nhan thi phai gui va co `confirmed=true`. | `send(confirmed=true)` | PASS |
| `G07_handle_outside_base_no_reask` | Carry thong tin qua turn va map `Yann LeCun` -> `ylecun`. | `timeline(screenname=ylecun, limit=5)` | PASS |
| `G08_vague_followup_is_not_a_url` | Follow-up mo ho van chua co URL. | `clarify(response_type=text)` | PASS |
| `G09_drop_web_keep_social` | User bo web, chi giu tweet. | `social_search(query=AI)` | PASS |
| `G10_timeframe_correction_month_to_year` | Sua timeframe tu month sang year qua turn. | `lookup(query=robotics, topic=news, timeframe=year)` | PASS |

## B4. Live chat evidence

Khong co `transcripts/*.transcript.json` that trong repo; chi co sample tai `starter_v0/samples/transcripts/example_openrouter_20260101T030000000000.transcript.json`. Vi vay chua the dien live chat evidence that ma khong bia ngoai file.

| Scenario/Turn | Version | Tool Calls + Args | Transcript/Run | Outcome |
|---|---|---|---|---|
| Research binh thuong | v3 | Chua co transcript that | Chua co | Chua co evidence |
| Thieu thong tin roi bo sung | v3 | Chua co transcript that | Chua co | Chua co evidence |
| Hanh dong nhay cam can xac nhan | v3 | Chua co transcript that | Chua co | Chua co evidence |

## B5. Tool capability evidence

| Category | Evidence File | What Worked | Risk / Guardrail |
|---|---|---|---|
| Must-have: tool moi dau tien | Chua co evidence ro trong repo/tool log ve tool nao la "team-added". | Khong tu ket luan de tranh ghi sai. | Can bo sung bang chung tool moi neu nhom da them: `tools/<tool_name>/TOOL.md`, `tool.py`, dang ky `tools/__init__.py`, declaration trong `tools.yaml`, va run/smoke test. |
| Optional built-in | `tools/send/`, `tools/policy/`, `tools/papers/`, `tools/paper_text/`, `artifacts/tools.yaml` | `send` duoc eval ve boundary trong R12/G05/G06; policy/papers/paper_text co declaration nhung khong co run evidence trong base/group. | `send` la side-effect nen phai xac nhan; PDF/arXiv/policy chi nen ghi khi thuc su dung. |
| Bonus: tool moi thu 4 tro di | Chua co evidence trong repo. | Khong ap dung. | Khong list UI la bonus vi README noi UI la core deliverable. |

## B6. Reflection

- Fix thuoc `system_prompt.md`: scope research/no-tool cho out-of-scope va meta question; hoi lai thay vi doan required arg; confirmation boundary truoc `send`; latest turn wins; khong them nguon user khong yeu cau; moi nguon chi goi mot lan.
- Fix thuoc `tools.yaml`: when-to-use/when-NOT-to-use cho tung tool; convention cho `screenname`, `limit`, `search_type`, `topic`, `timeframe`; boundary cua `send`, dac biet `confirmed=true` sau khi user da xac nhan.
- Failure can review thu cong: `tool_results` khong co error, nhung `send` trong v0/G06 can xem ky vi routing PASS/FAIL khong tu chung minh side-effect an toan; G06 con cho thay text gui bi model tu bia khi chua thu thap noi dung.
- Cai thien tiep theo: bo sung transcript live that, UI evidence/link demo, va evidence cho tool moi bat buoc neu nhom da implement; them eval cho `format` sau khi co item that, va eval rieng cho optional `policy/papers/paper_text` neu nhom chon demo cac tool nay.
