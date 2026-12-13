# CLAUDE.md — 凡創文明 Mortal Create Culture

給未來 Claude 工作階段的說明。動手前先讀完。

## 網站概況
- 網址：https://www.mortalcreateculture.com（GitHub Pages + Jekyll，`main` 分支根目錄自動部署）
- 網域在 Cloudflare 註冊，DNS 為灰色雲朵（DNS only）：4 筆 A 記錄 `@` → 185.199.108–111.153，CNAME `www` → mortalcreateculture.github.io
- `CNAME` 檔案不可刪除
- 標語：**BORN MORTAL. BUILT EVERYTHING.** ／ 中文名：**凡創文明**
- 聯絡信箱：mortalcreateculture@gmail.com
- 費用原則：除網域年費外，一律使用免費方案

## 使用者偏好
- 使用者沒有程式基礎：用白話、比喻解釋，回覆簡潔但完整
- 回覆使用繁體中文（使用者有時用簡體，跟隨其用字即可）
- 有不確定的地方，用選項問答方式詢問，不要自行假設
- 開始執行前，先用自己的話複述對需求的理解
- 以最少的 token 完成，但不可降低規格與品質
- 品質標準：以 Apple 官方網站為標竿
- 改完要在本機建置（`jekyll build`），並用 Playwright 截圖檢查桌面版（1440）和手機版（390），確認沒問題再推送

## 設計系統（歐式極簡 × 宋代美學）
修改時必須維持一致，變數都在 `assets/style.css` 的 `:root`：
- 配色：月白紙 `--paper #F4F1EA`、卡片 `--card #FBFAF6`、淡墨 `--ink #1F1F1D`、灰 `--mist #6E6C66`、汝窯天青 `--celadon #9DB4AB` / 深天青 `--celadon-d #5A776D`、朱砂印 `--seal #A8432F`（點綴用，勿大面積使用）
- 字體：中文標題與內文用 Noto Serif TC（宋體）；介面文字用 Inter；英文標語用 Cormorant Garamond
- 風格：大量留白、大標題、圓角 20px 卡片、hover 微浮起、`.r` 捲動淡入動畫（ease `cubic-bezier(.2,.8,.2,1)`）、半透明毛玻璃導覽列、首頁天青色呼吸光暈、主題頁背景淡色大字
- 響應式斷點：960px（主題卡片 3 欄）、760px（漢堡選單、主題卡片 2 欄）、420px
- 尊重 `prefers-reduced-motion`
- 不引入框架或外部 JS 函式庫，保持純 HTML/CSS + 少量原生 JS

## 結構
- `_config.yml`：網站設定與 `topics` 清單（新增或修改主題都在這裡）
- `_layouts/default.html`：外框（導覽列、頁尾、SEO）
- `_layouts/post.html`：文章頁；`_layouts/topic.html`：主題分類頁
- `_includes/card.html`：文章卡片
- `index.html`：首頁；`about.md`：關於頁
- `{destiny,fiction,reading,parenting,life}/index.html`：主題頁（新增主題時要建立對應資料夾）
- `_posts/`：文章；`assets/`：CSS 與圖片
- 外掛：jekyll-feed（`/feed.xml`）、jekyll-sitemap、jekyll-seo-tag，只能用 GitHub Pages 支援的外掛
- `README.md`：給使用者看的寫作指南，修改寫作流程時要同步更新

## 主題（category）
destiny 命理 · fiction 小說 · reading 閱讀 · parenting 育兒 · life 隨筆

## 文章格式（最常見的錯誤來源）
```
---
title: "標題用英文雙引號包起來"
category: fiction
---
```
- 冒號用半形，後面必須空一格
- 檔名格式：`YYYY-MM-DD-英文或拼音.md`
- 使用者回報建置錯誤時，先檢查 front matter
