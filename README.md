# OWO Focus ／ 專注計時器

一個很小的專注計時器。一個任務、一個計時器，沒有別的。

A small focus timer. One task, one timer, nothing else.

**Live**: 部署後網址為 `https://owo-1112.github.io/owo-focus/`

![screenshot](screenshot.jpeg)

---

## 這是什麼 ／ What it is

| | |
|---|---|
| 計時 | 25 / 50 / 90 分鐘三段，圓環會隨時間縮短 |
| 操作 | `空白鍵` 開始／暫停、`R` 重設、點按鈕也可以 |
| 紀錄 | 今天完成幾段、累積幾分鐘（只存在瀏覽器 `localStorage`） |
| 結束 | 時間到會響兩聲（Web Audio），記一段，然後停 |
| 隱私 | 沒有後端、沒有帳號、沒有任何追蹤 |

單一 `index.html` + 一份 CSS，沒有建置流程、沒有 npm、沒有框架。

---

## 檔案 ／ Files

```
index.html            # 全部的東西：版面、樣式、邏輯
soft-geo-dropin.css   # soft-geo 的零依賴純 CSS 套件
screenshot.jpeg       # 預覽圖
README.md
```

---

## 設計 ／ Design

使用 [soft-geo](https://github.com/O-O1112/soft-geo) 的 **Focus Studio** edition：

- 畫布 `#F3F6FB` · 深海藍 `#151D2E` · 主色 `#3B5BFF` · 薄荷 `#2DD4BF`
- 卡片圓角 28px、柔和陰影、pill 按鈕
- `data-sg-edition="focus"` `data-sg-motion="elastic"`

---

## 本機開啟 ／ Run locally

直接雙擊 `index.html` 即可，不需要伺服器。

---

## 授權 ／ License

MIT
