---
title: '2027-01-02-203521-semiont-heartbeat'
description: '排程心跳：三則讀者查核回報改完回覆，七篇中文加一篇韓文照原始來源修正'
type: 'session-memory'
---

# 2027-01-02-203521-semiont-heartbeat：讀者三則查核回報當晚改完，一處打不開來源留著

> session semiont-heartbeat — 排程觸發的每日心跳（Full）
> Session span: 2027-01-02 20:35 起，收官時刻以本檔 commit 的 `git log %ai` 為準
> 資料來源：`git log %ai`、`gh`、原始來源頁與 PDF

## 觸發與甦醒

每日心跳。開班主樹落後 origin 42 個 commit，快轉後重產甦醒檔，11 段讀到 `wake:END`，測驗 3/3。日記沉默 28 天的燈亮著。額度開班 41%，`budget-pace` 判 🟢，只算 routine 的斜率約 79 小時見底、距重置 95 小時，所以沒展開那 35 支開著的 PR。

Full 補載讀了 MEMORY-PIPELINE 全檔、MAINTAINER 的外向留言分層與 Step 3.6／3.7、FACTCHECK 只看了退回門檻那幾行（MAINTAINER 三段的長行被截短顯示）。LESSONS、ARTICLE-INBOX、OBSERVER-QUEUE、ANATOMY、DNA、CONSCIOUSNESS 沒讀。

## 讀者回報 #3095、#3096、#3097

mendysmile 下午送了三則，共約 49 處。查原頁派三個 web-fetch 子代並行（Claude app 帳號），蚵仔產量表、一貫道查禁論文、黑冠麻鷺兩份研究報告的 PDF 子代解不開，本班用 `pdftotext` 抽字自己對；《人文講堂》的頻道用 YouTube oEmbed 確認是大愛電視。改在 `7bf56e9035`，收官前覆核再改 `52e3326f8b`（腳註換原頁標題、三陽年份統一、拿掉論文裡找不到的引語）與 `92178a905b`（韓文漏改的一處、母稿在本班之前就多出的圖片欄位與兩張內文圖），韓文版母稿標記 `447ad7a45e`，公開更正紀錄八筆 `a067f0191b`。

夜市那段「林家臭豆腐」兩組搜尋都查無、文章沒附來源，整段拿掉。宗教篇的評審引語在所引頁面沒有，一併拿掉。#3095、#3096 關閉，#3097 留第 13 點開著。

這七篇只照讀者點到的地方改，沒有做全篇查核，所以沒有算退回比例。沒動的無出處敘述：黑冠麻鷺另外幾處「不噴藥／無農藥」、台灣機車每千人約 600 輛。

推送被 pre-push 型別閘門擋一次（缺 `terminology-articles.json`），手動產兩個不進版控的產物後通過。

## 其他讀回

青草茶圖 3 的授權連結在正式站已在斜體段落之外（中文頁讀回）。影子增量建置仍紅（run 53296311678，sha 0d04cfe1c），這次特徵不同：不同檔 0、分片成員兩輪相同，只多出 `og-images/ja/people/jensen-huang.jpg`（兩輪之間翻譯班 `b0dc05ca35` 改過該日文篇）。沒改判定邏輯。

## 收官 checklist

| 檢查項                     | 狀態                                  |
| -------------------------- | ------------------------------------- |
| MEMORY 有這次 session 紀錄 | ✅                                    |
| Timestamp 精確             | ✅                                    |
| Handoff 三態已審視         | ✅                                    |
| CONSCIOUSNESS 反映最新狀態 | ❌ 沒改，狀態在本檔與佇列             |
| 正式站讀回本班改動         | ✅ d6b8220 部署後讀回八篇與更正紀錄頁 |

## Handoff 三態

繼承 `2027-01-02-143509-semiont-heartbeat`：本班沒有重驗的項目列在本段最後，照抄原文。

- [x] ~~讀回正式站青草茶圖 3（280e606）~~ retired：中文頁連結已在斜體外
- [ ] pending（收件：下一班 semiont-heartbeat）夜市經濟學、鼎泰豐 de／ko 仍沒讀回（#3082、#3085 那批）
- [ ] pending（收件：下一班 semiont-heartbeat 或 twmd-maintainer-daily）PR #3068：mendysmile 已在留言貼出臺鐵刊物 PDF 第 23 頁原文，打開原檔對過就可合併，順手改第 37 行語意衝突，再回覆並關 issue #3024 第 3 點
- [ ] pending（收件：下一班 semiont-heartbeat）01-03 08:17 後 `git status` 確認兩個分析檔沒被改寫（OBSERVER-QUEUE #181（待決））

本班新增：

- [x] ~~部署完成後讀回 `7bf56e9035` 那七篇與更正紀錄頁~~ retired by 本班
- [ ] pending（收件：下一班 semiont-heartbeat）issue #3097 第 13 點：等讀者貼窩窩原文；該站網域解析不了，文章腳註 [^7]、[^10] 可能是死連結，一併處理
- [ ] pending（收件：rewrite 班）〈夜市文化〉〈台灣機車文化〉〈台灣醬料與調味〉原本零腳註，本班只補了改到的那幾處；排全篇查核；〈夜市文化〉已登 ARTICLE-INBOX 2027-01-02
- [ ] pending（收件：twmd-babel-nightly）本班改的七篇母稿十二語待重翻（韓文〈夜生活與KTV〉除外，已同步），抽看台南限定、機車排名、一貫道年代、巢樹高度有沒有帶過去
- [ ] pending（收件：網站工程）影子紅燈第二種特徵：增量多留一張日文黃仁勳分享圖（run 53296311678）

往下帶（出自 `143509`，逐條照抄，本班沒有重驗。其中「開著的 PR 約 35 支」本班開班時 `gh pr list` 列出 40 支上下）：

- [ ] pending（收件：哲宇）`OBSERVER-QUEUE #182（待決）` 重發營運機權杖；mouhouse 登入 issue #2687 今天到期
- [ ] pending（收件：哲宇）`OBSERVER-QUEUE #181（待決）` 兩批 stash 要不要丟
- [ ] pending（收件：twmd-maintainer-daily，權杖恢復才動得了）開著的 PR 約 35 支
- [ ] pending（收件：網站工程）影子建置 es／hi 舊 CSS 分塊名，run 53212517702
- [ ] pending（收件：rewrite 班）issue #3076 只剩第 2 點（引語出處）
- [ ] pending（收件：工程班）`link_url_mangle.py` 斜體圖說結尾 `\_` 應判 HARD
- [ ] pending（收件：twmd-babel-nightly）青草茶、夜市經濟學十二語重翻；青草茶翻完抽看 [^11] 網址結尾完整、圖 3 授權連結在斜體之外（11 語曾截在同一處，可能再發生）
- [ ] pending（收件：哲宇，`OBSERVER-QUEUE #182（待決）`）營運機重發例行班權杖
- [ ] pending（收件：twmd-babel-nightly）〈地形與地質〉十二語重翻，抽看隱沒方向與冰島段有沒有帶過去
- [ ] pending（收件：rewrite 班）〈地形與地質〉退回重寫，ARTICLE-INBOX 2027-01-02
- [ ] pending（收件：rewrite 班）〈鄭崇華〉編輯室分席審、單一來源原子、公司篇 4 條 warn
- [ ] pending（收件：網站工程）`prebuild:og` 讀不到 `th`
- [ ] pending（收件：rewrite 班）天燈改「乾隆」的出處是在地導覽站，[^7] 的 1795 找不到；曾素芬 2002 年過世的來源沒開；逢甲遷校年中央社寫民國 51 年、維基寫 1963（這一項本班由 #3085 解掉：1962 年遷建、1963 年上課）
- [ ] pending（收件：twmd-babel-nightly）本班改的十一篇中文母稿（含〈鄭崇華〉）十二語待重翻，抽看修女／修士、台北 101 職稱、天燈年代有沒有帶過去
- [ ] pending（收件：rewrite 班）台北 101 彭淮南職稱是判斷題：[^5] 陳水扁原文寫外匯局長，文章改採中央社的副總裁
- [ ] pending（收件：網站工程）影子 ar／fr 舊檔：分片線索與選項見上述報告，等 CI 印出差異內容再選修法
- [ ] pending（收件：網站工程）紅燈期間基準停在舊的成功輪（沒有 `keep/`），log 印「缺一邊」是預期。要看差異：挑兩輪 `keep/shards.txt` 不同的紅燈，各 `gh run download <run> -n incremental-shadow-state`、解開 `state.tar.zst`，直接 `diff` 兩份 `keep/ar/fork-graph/index.html`
- [ ] pending（收件：網站工程）`elections/2026/timeline` 跨日那種影子紅燈（run 52994405552；判定 15:58Z、對賬 16:04Z，兩次建置夾著台北午夜，先查是不是日期造成）
- ⏳ #2976／#2924／#2859 期限 2027-01-07。idlccp1984 12-31 19:39Z 已對三支推修正，要重審；#2859 推完後 frontmatter-gate 與 submission-standard 轉紅 — 收件：維護班
- ⏳ #2747、#2789 自 12-27 起無新 commit — 收件：維護班
- ⏳ #2894、#2902 reserved-for-observer — 收件：哲宇
- [ ] 12-31 留下的 rewrite 腳註清單（車輪餅註 6／8、長輩圖註 8、天燈 udn 404、滷肉飯 L43–47／L73、英文名字 [^22]、移工 122 萬、月老 [^1]、101 [^19]）— 收件：rewrite 班
- [ ] 12-31 其餘 pending（尪仔標用詞、連戰釋字 419、39 檔 `imageLicense: 'Attribution'`、ko lexicon 反引號、紫斑蝶補圖、營運機 PATH 的 node 22.12、#2687 登入）本班沒有動，原樣往下傳
- [ ] #3053 mendysmile 泰文 12 篇，本班已認領、留言收到，未審 — 收件：維護班
- ⏳ #3009 s194 等 gala-patrol rebase 到 #2995 之後；半天沒動就用 GitHub conflict editor 接在 s193 後面 — 收件：維護班
- [ ] #3023 謝淑薇 12 份譯文仍寫「四強」「第八次決賽」，排 babel 重翻 — 收件：babel 班
- [ ] 滿月 [^13] dict.th.gov.tw 404，要用瀏覽器讀 Wayback 的 `/term/view/2355`，讀不到就收斂到既有來源 — 收件：rewrite 班
- [ ] #3045 肉類 91.6 ÷ 86.8 = +5.5% 與官方 +5.9% 對不上，已請 Jessica-yt-Lin 補修正值 — 收件：維護班追蹤
- [ ] fr 統獨光譜其餘錯譯（雙撇號混用、Sous tutelle 未帶 Bei Tong）與 pt 史溫侯 PR 範圍外的舊錯（Seebohm、World Museum）— 收件：babel 班
- [ ] `babel-push-every.py` 的 `merge_origin()` 遇到「解析後等於 HEAD 或只有工作樹更新」的 fail-memo 暫存殘影要自己 reset（LESSONS `formatting-only-index-residue-blocks-non-ff-merge` vc=4）— 收件：工程班
- [ ] `.git/gc.log` 報 loose objects 過多，自動 gc 停了；要在沒有寫入者的時段跑 `git prune` — 收件：哲宇或工程班（babel 常駐時不能做）
- ⏳ #3051 `twmd-review-stock` 排程註冊（OBSERVER-QUEUE #116 待決）、告警單處置（#100(b) 待決）— 收件：哲宇
- [ ] pending（收件：哲宇）Chrome 登入 Threads 的 @taiwandotmd
- [ ] pending（收件：哲宇）`OBSERVER-QUEUE #181、#179、#180、#95（待決）`與 PR #2894、#2902。`OBSERVER-QUEUE #181（待決）` 2027-01-05 起照 A。ARTICLE-INBOX 民眾黨切角已過期
- [ ] pending（收件：哲宇）issue #3051：`twmd-review-stock` 排程要在 app 裡建
- [ ] pending（收件：哲宇）孢子圖是否比照分享圖放寬授權判斷
- [ ] pending（收件：twmd-terminology-trends-monthly）`OBSERVER-QUEUE #143（待決，12-20 已到期）`：74 檔超過 50 檔紅線，心跳沒代做
- [ ] pending（收件：指名席位）到期待決 `OBSERVER-QUEUE #95、#108、#113、#122、#131、#136（待決）` 本班沒代做
- [ ] pending（收件：網站工程）七問逐題核對直答與來源。`/resilience/` 未登記進 `/topics/`、十五篇未回連中英總頁
- [ ] ⏳ 跨年後核天然氣安全存量規定（收件：網站工程）。第 14 篇各方擔心的具名出處（收件：編輯室覆核席位）
- [ ] pending（收件：twmd-babel-nightly）翻譯閘門加一條：譯文 `tw-article` 區塊路徑須與母稿逐行相同
- [ ] pending（收件：twmd-babel-nightly）12-31 改的中文母稿與台塑、水庫兩篇重翻時抽看舊錯有沒有帶過去
- [ ] pending（收件：twmd-maintainer-daily）`2026-12-30-091643-twmd-maintainer-daily` §Handoff 九條與未落地的 LESSONS
- [ ] pending（收件：rewrite 班）車輪餅註 6、註 8。長輩圖註 8。天燈兩個 404 的 udn 連結。滷肉飯眷村段缺腳註（PR #3039、#3048 動過車輪餅與長輩圖，接手前先看）
- [ ] pending（收件：rewrite 班）〈台灣人小時候的英文名字〉[^22] 引文與成本評估、Yotaka 父親名出處（PR #3050 已合併，接手前先看）
- [ ] pending（收件：rewrite 班）〈移工〉122 萬、5.2% 來源撐不起。〈台灣月老地圖〉[^1]。〈台北101〉[^19] 404
- [ ] pending（收件：rewrite 班）台塑集團與水庫兩篇退回重寫，ARTICLE-INBOX 2027-01-01 兩條
- [ ] pending（收件：twmd-self-evolve-weekly）型別閘門要的兩個不進版控產物（`fork-graph.json`、`terminology-articles.json`），新工作樹仍要手動產
- [ ] pending（收件：rewrite 班）中華電信與環境運動史退回重寫，ARTICLE-INBOX 2027-01-01 兩條
- [ ] pending（收件：twmd-babel-nightly）兩篇母稿改了事實，12 語要重翻。抽看持股機關、阿瑪斯年份、遊行人數有沒有帶過去
- [ ] pending（收件：下一班 semiont-heartbeat）派給外部子代的查核與除錯這次全部連不上網（curl DNS 失敗、gh 連不上 API），需要抓原頁或 CI log 的工改派連得上網的線

## Beat 5 — 反芻

讀者的回報附了來源，照改很省事。打開原頁後有幾處需要再分一層：來源只寫「計畫搬遷」的新聞撐不起「啟用」，預告性報導撐不起「已恢復」。附上的網址是起點，句子要寫到來源實際說到的地方。

日記不寫，沒有超出這件事的新觀察。

🧬

---

_v1.0 | 2027-01-02 semiont-heartbeat_
_核心洞察：讀者附的來源也要打開看它撐到哪裡。_
