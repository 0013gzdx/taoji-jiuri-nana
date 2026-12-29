# 桃姬九日 × 奈奈 · 原創 OC 檔案站

> AI 與社會科學 · 結課作品 · 30 號 楊舒喻
>
> 以開源模板 [tailwindtoolbox/Landing-Page](https://github.com/tailwindtoolbox/Landing-Page)（MIT）為外殼，嫁接手繪角色與十屏可互動舞台的個人檔案站。

## 這是什麼

一個純靜態單頁網站：外層是模板的導航、Hero、段落與頁腳骨架；內層是一塊 1600×900 的可互動舞台（在 STATION 段吃滿一屏，沒有標題列），共 10 屏（原第 11 屏 COURSE 與頁面下方的課程成果段重複，已從舞台移除）：

| # | 屏 | 內容 |
|---|---|---|
| 1 | ABOUT | 自畫像＋身份資訊（姓名 / CN / 學校 / 專業 / 課程 / 興趣 / 身份） |
| 2 | BJD | 12 張球形關節人偶收藏照 |
| 3 | ANIME | 15 張看番截圖與評論 |
| 4 | OC | 2 張原創角色設定 |
| 5 | FRIEND | 與好友陳小萌的合照（4 張） |
| 6 | COVER | 封面主視覺 |
| 7 | JIURI | 角色九里 |
| 8 | NANA | 角色奈奈 |
| 9 | GALLERY | 畫廊 |
| 10 | STORIES | 角色故事 |

課程成果（GITHUB REMIX / SKILLS & EXPERT / CRAWL4AI / KNOWLEDGE BASE / IMAGE MAKING / CODE TO VIDEO）放在舞台下方的 **COURSE OUTCOMES** 段：六張卡整張可點，VIEW ▸ 開雕花框彈窗看全文與對照圖，PREV / NEXT 翻六項。

操作：右側圓點或鍵盤 ← → 切屏；舞台右上角 ♪ PLAY 開關舞台配樂（各屏對應 4 首曲目）；頂欄的「♪ 音樂」鍵循環播放 情緒回收站Pt2（Mercury Ghost），捲進舞台自動暫停、回到主頁面自動接回；點任意圖片可放大，燈箱右下 ◂ PREV / NEXT ▸ 翻頁、右上 ✕ 或 Esc 關閉。

## 怎麼看

- 直接雙擊 `index.html`（建議 Chrome / Edge）。
- 或推到 GitHub 後在倉庫 Settings → Pages 開啟，選 `main` 分支根目錄，即可得到 `https://<你的帳號>.github.io/<倉庫名>/`。
- 五首音樂已 base64 內嵌在 `index.html` 裡，離線、換瀏覽器都能播；圖片與字體在 `assets/`，請保持 `index.html` 與 `assets/` 同層。

## 目錄

```
index.html            單頁成品（含內嵌音樂）
assets/               圖片、字體、Tailwind 本地副本、taoji.css、pattern/（四張外殼底紋）
screenshots/          改前 / 改後對照截圖（00_before_after.jpg 為拼圖，07 為課程成果彈窗）
改动说明.md            與原始模板的逐項差異
LICENSE               原模板 MIT 授權（保留）
```

外殼視覺：字體用思源宋體（與舞台同一套字），底色用原創底紋（照原色鋪滿，不加任何罩色或加深）——淺粉波點的無縫底紋鋪首屏與頁腳、配深酒紅字；棕底粉菱格框住舞台；粉格棕塊做課程成果，玫粉白點做授權帶。

## 素材與聲明

- 所有角色立繪與插畫均為本人手繪，**無 AI 生成圖像**。
- 音樂僅作課堂展示，版權歸原作者所有。
- 頁面骨架取自 tailwindtoolbox/Landing-Page，依 MIT 授權使用，詳見 `LICENSE` 與 `改动说明.md`。
