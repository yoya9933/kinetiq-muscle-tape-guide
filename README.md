<div align="center">

# KinetiQ｜個人化智慧肌內效貼布導引

**結合人體模型、肌貼參數計算、照片虛擬模擬與 AR 逐段導引的肌內效貼布（Kinesiology Tape）網頁應用**

[![Live Demo](https://img.shields.io/badge/Live%20Demo-kinetiq--muscle--tape--guide-0ea5e9?style=for-the-badge&logo=vercel&logoColor=white)](https://kinetiq-muscle-tape-guide.vercel.app)
![Next.js](https://img.shields.io/badge/Next.js-16-000000?style=flat-square&logo=next.js&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Cloudflare Workers](https://img.shields.io/badge/vinext-Cloudflare%20Workers-F38020?style=flat-square&logo=cloudflareworkers&logoColor=white)

<br />

![KinetiQ 首頁介面](./public/kinetiq-home.png)

</div>

---

## 核心功能

- **8 步驟個人化導引流程**：
  1. **身體模型**：輸入性別、年齡、身高、體重與體型計算 BMI，並透過互動式人體模型點選目標關節。
  2. **運動項目**：依健走、跑步、深蹲、啞鈴、騎腳踏車、羽球／網球等運動型態調整支撐建議。
  3. **不適位置**：細分關節前側、後側、內側、外側，以及痠痛、緊繃、紅腫、瘀青、發熱、無力與扭傷／拉傷／撞擊／過度使用等情境。
  4. **姿態校正**：透過鏡頭輪廓引導完成指定伸展姿勢。
  5. **肌貼參數計算**：自動產出建議貼型（I 型、Y 型、X 型、爪型、I+Y 組合型）、貼布長度、錨點起點、貼附方向與拉伸張力比例（0%–50%）。
  6. **虛擬模擬驗證**：拍攝患部照片，即時調整貼布位置、長度、旋轉角度與分叉角度。
  7. **AR 實作導引與機台整合**：提供逐段 AR 貼附引導，並支援 `/machines` 機台查詢與檔案編號流程。
  8. **貼後追蹤分析**：記錄貼附前後感受變化，協助優化後續建議。
- **支援關節範圍**：左／右肘、左／右腕、左／右膝、左／右踝。
- **跨裝置與多語體驗**：響應式行動介面、深色模式切換與繁體中文／English 雙語支援。

---

## 專案結構

```text
kinetiq-muscle-tape-guide/
├── app/
│   ├── page.tsx                 # 8 步驟互動式肌貼導引主流程
│   ├── machines/page.tsx        # 機台模式與查詢頁面
│   ├── layout.tsx               # 全域版面配置與 Metadata
│   ├── use-language.ts          # 繁中／英文雙語切換 Hook
│   ├── use-interface-effects.ts # 互動與動態視覺效果 Hook
│   └── *.css                    # 全域樣式、對比度與動畫樣式
├── db/                          # Drizzle ORM 資料庫連線與 Schema
├── drizzle/                     # 資料庫遷移紀錄
├── worker/                      # Cloudflare Workers 入口（vinext）
├── public/                      # 靜態資源與介面截圖
├── tests/                       # 渲染結果自動化測試
├── vercel.json                  # Vercel 部署設定
└── vite.config.ts               # Vite / vinext 建置設定
```

---

## 本地開發與測試

環境需求：**Node.js >= 22.13**

```bash
# 安裝依賴
npm install

# 啟動本地開發伺服器（vinext dev）
npm run dev

# 建置生產版本
npm run build

# 啟動生產伺服器
npm run start

# 執行建置與渲染測試
npm test

# 程式碼檢查
npm run lint
```

### 部署
- **Vercel**：已配置 `vercel.json`（`npx next build`），推送至主分支即可自動部署。
- **Cloudflare Workers**：可透過 `vinext` 與 `worker/index.ts` 部署至 Cloudflare Workers 環境。

---

## 使用提醒

- 請僅於皮膚完整、無傷口或過敏的部位貼附；若受傷或症狀持續未改善，請優先諮詢醫療專業人員。
- 本應用為肌貼貼附操作定位輔助工具，非傷勢診斷或醫療器材。
- 使用過程中若出現搔癢、紅腫或疼痛加劇等不適，請立即移除貼布並讓皮膚休息。

---

## 作者

Sean — [作品集](https://yoya9933.page)
