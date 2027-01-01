# onlte.com 的架構

一台 4G 路由器、一台小電腦，撐起十幾個網站、信箱和 Minecraft 伺服器。一個人做、一個人維護，程式大多由 AI 寫。

這裡只講**怎麼設計、為什麼這樣選、踩過哪些坑**，沒有程式碼。想看程式碼，最下面有已經開源的專案。

## 全貌

```mermaid
flowchart TB
  U["訪客的手機、電腦"] --> CF["<b>Cloudflare</b><br>網域、擋掉壞流量<br>後面壞掉時換上停機頁"]
  CF --> R["<b>4G 路由器：門口</b><br>反向代理，看網址決定送去哪<br>單一登入<br>官網<br>狀態頁和監測"]
  R --> N["<b>小電腦：做事的地方</b><br>各個網站，一個網站一個服務<br>Minecraft，一台伺服器一個容器<br>信箱"]
  N -. "每天加密備份" .-> B["<b>雲端硬碟</b>"]
```

路由器和小電腦都在家裡，其他的在外面。

## 五個原則

1. **門口只有一個。** 所有網站都從同一個入口進來，小電腦不直接對外開網頁。要擋人、換憑證、看流量，只要顧一個地方。
2. **登入只做一次。** 每個網站都去問同一個登入系統「這個人是誰」，自己不存密碼。
3. **監測不能跟被監測的東西放在一起。** 小電腦倒了，路由器上的狀態頁還活著，才有辦法告訴大家發生什麼事。
4. **壞了先自己救，救不回來才叫人。** 每次更新都要能自己退回上一版。
5. **選無聊的技術。** 能用靜態網頁就不寫後端，能用一個 SQLite 檔就不裝資料庫伺服器。一個人顧得來比較重要。

## 跑了什麼

| 服務 | 做什麼 | 怎麼做的 |
|---|---|---|
| [台麻何切](https://mahjong.onlte.com) | 麻將牌效、線上對打 | Node，帳本只往後加 |
| [Markdown 瀏覽器](https://md.onlte.com) | 排版、存檔、多人修改 | Python、SQLite，每個人一個 git 存版本 |
| [不揪記帳](https://bujiu.onlte.com) | 被揪一次平均花多少 | Python、SQLite，沒網路也能記 |
| [國庫見底](https://treasury.onlte.com) | 當四年行政院長的遊戲 | 純靜態網頁 |
| [開服平台](https://mc.onlte.com) | 貼模組包就能開 Minecraft | Go、Docker |
| [一個晚上一個奇蹟](https://exam.onlte.com) | 考前一晚怎麼過 | 靜態網頁加小後端 |
| [神態六爻](https://fate.onlte.com) | 白話卜卦 | Python |
| [StockAI](https://stock.onlte.com) | 台股研究，失敗的也公開 | 每晚算好，產生靜態網頁 |
| [服務狀態](https://status.onlte.com) | 流量、耗電、事件報告 | 跑在路由器上 |

小電腦整天耗電大約 0.15 度。流量、耗電和「自架划不划算」都公開在[服務狀態](https://status.onlte.com)。

## 往下看

- [為什麼這樣選](docs/decisions.md)：每個決定的好處和代價
- [壞掉的時候會發生什麼事](docs/when-it-breaks.md)：從發現問題到恢復
- [怎麼跟 Claude Code 一起維護](docs/with-claude-code.md)：分工、規矩、哪些事要先問人
- [踩過的坑](docs/lessons.md)：停機 17 小時之類的事

可以直接複製的範本：[給 AI 讀的備忘](templates/CLAUDE.template.md)、[多個對話的看板](templates/WORKING.template.md)

## 想照著做的話

不用一次做完。我會照這個順序：

1. 一個網域、一個反向代理、一個靜態網頁。
2. 備份，而且**真的還原一次**。
3. 放在另一台機器上的監測。
4. 第二個網站。這時候才需要單一登入。
5. 自動重啟、自動退回、停機頁。

## 這裡故意不寫的

位址、連接埠、軟體版本、管理用的入口、備份怎麼還原、警報多敏感。這些對讀架構沒有幫助，對想闖進來的人有。發現安全問題請寄信到 admin@onlte.com，不要開公開的 issue。

## 已經開源的專案

[台麻何切](https://github.com/nsysucyy/mahjong-discard)、[Markdown 瀏覽器](https://github.com/nsysucyy/md-viewer)、[不揪記帳](https://github.com/nsysucyy/bujiu)、[國庫見底](https://github.com/nsysucyy/guoku)、[開服平台](https://github.com/nsysucyy/on4g-mc)、[一個晚上一個奇蹟](https://github.com/nsysucyy/daily-knowledge)，都是 MIT 授權。

## 授權

文字和圖採用 [CC BY 4.0](LICENSE)：可以轉載、修改、商用，註明出處（onlte.com）就好。
