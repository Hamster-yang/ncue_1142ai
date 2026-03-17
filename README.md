# AI 猜拳遊戲

一個可部署於 GitHub Pages 的純靜態網頁，讓使用者以自己在 Teachable Machine 訓練的手勢辨識模型，即時與電腦進行猜拳對戰。

---

## 使用的 AI 工具

| 項目 | 內容 |
|------|------|
| 程式碼生成模型 | Cursor AI (claude-sonnet，thinking 模式) |
| 手勢辨識模型 | Google Teachable Machine - Image Classification |
| 推論框架 | TensorFlow.js + @teachablemachine/image |

---

## 對 Cursor AI 下達的 Prompt

### 第一輪 - 建立主體功能

> 我想要建立一個可以放在 github pages 的靜態網頁
>
> 是一個可以讓使用者跟電腦進行猜拳的互動介面
> 使用者會先在 teachable machine 進行 "剪刀" "石頭" "布" 的圖像辨識訓練，會取得類似 https://teachablemachine.withgoogle.com/models/[...] 這樣的共用連結
>
> 請幫我在網頁中保留一個可以輸入使用者自己的共享網址並載入此模型
> 接著有一個可以接入相機並即時看到畫面的區塊，並且在側邊或下方即時顯示目前辨識內容及信心值
>
> 另外做一個按鈕為 "猜拳"，然後就可以跟電腦進行猜拳並計算幾勝幾敗

### 第二輪 - 加入電腦動畫效果

> 我希望 "電腦" 這個角色可以在下面快速輪轉剪刀石頭布的動畫，等到使用者按下猜拳時停止並顯示

---

## AI 的設計決策

### 整體架構

- 單一 `index.html` 檔案，零後端、零建置流程，可直接放上 GitHub Pages
- 透過 CDN 載入 TensorFlow.js 與 Teachable Machine 函式庫，不需要 `npm install`
- 所有推論皆在使用者的瀏覽器本地執行，不上傳任何相機畫面

### 視覺設計

- 深色主題 (`#0f172a` 背景)，搭配靛藍 / 粉紅漸層作為主色調
- CSS 變數統一管理色彩與圓角，方便日後替換主題
- 標題文字使用 `background-clip: text` 做漸層字效果
- `clamp()` 讓標題字級在不同螢幕寬度自動縮放
- RWD：在寬度小於 760px 時，相機區塊與辨識面板由雙欄改為單欄排列

### 三步驟引導流程

頁面以帶編號徽章的卡片將操作分為三步驟，降低使用門檻：

1. **載入模型** - 貼上 Teachable Machine 共享連結後按「載入模型」，狀態標籤即時顯示「載入中 / 就緒 / 錯誤」
2. **相機辨識** - 模型載入後自動啟動相機（鏡像模式），右側面板即時顯示各類別信心值進度條，最高者以漸層色標示
3. **猜拳對戰** - 互動式 VS 對戰版面，含分數計板與動畫

### 手勢對應邏輯

Teachable Machine 的類別名稱可能是中文或英文，AI 以關鍵字模糊比對自動對應：

| 手勢 | 比對關鍵字 |
|------|-----------|
| 石頭 | 石頭、石、rock、stone |
| 剪刀 | 剪刀、剪、scissors、scissor |
| 布 | 布、紙、paper、cloth |

### 電腦出拳動畫

- 模型載入後，電腦側立即以 110ms 間隔在 ✊ ✌ ✋ 之間循環，每次切換帶有 `rotateY` 翻轉動畫（`emoji-flip`）
- 按下「猜拳！」時，電腦的最終手勢已在按鈕按下當下決定（亂數），但先隱藏不顯示
- 停止時模擬「吃角子老虎機減速」：再補 3 格非目標 emoji，延遲依序 130 / 200 / 300ms 遞增，最後以 `land-bounce` 彈跳動畫落定
- 結果顯示 1.6 秒後自動重新輪轉，準備下一局
- 動畫播放期間鎖定按鈕，防止重複觸發

### 分數計板

- 勝 / 平 / 敗三格分別用綠 / 黃 / 紅色系卡片，數字更新時以 `pop` 縮放動畫強調

---

## 使用方式

1. 前往 [Teachable Machine](https://teachablemachine.withgoogle.com/) 建立 Image Project
2. 新增三個類別，建議命名含有「石頭」「剪刀」「布」（中英文皆可）
3. 各類別錄製足夠的樣本後訓練，點選「Export Model > Upload (Shareable link)」取得連結
4. 開啟本遊戲網頁，將連結貼入輸入框並按「載入模型」
5. 允許瀏覽器存取相機，比出手勢後按「猜拳！」

---

## 部署到 GitHub Pages

```bash
git init
git add index.html README.md
git commit -m "Add AI rock-paper-scissors game"
git branch -M main
git remote add origin https://github.com/<你的帳號>/<repo名稱>.git
git push -u origin main
```

在 GitHub 倉庫的 **Settings > Pages** 選擇 `main` 分支，儲存後即可透過以下網址公開存取：

```
https://<你的帳號>.github.io/<repo名稱>/
```

---

## 檔案結構

```
.
└── index.html   # 完整遊戲（HTML + CSS + JS 全在單一檔案）
└── README.md    # 本說明文件
```
