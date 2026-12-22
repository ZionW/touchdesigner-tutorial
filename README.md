# TouchDesigner 節點圖鑑

網站：**https://zionw.github.io/touchdesigner-tutorial/**

語言：[中文](https://zionw.github.io/touchdesigner-tutorial/)｜[English](https://zionw.github.io/touchdesigner-tutorial/en.html)｜[日本語](https://zionw.github.io/touchdesigner-tutorial/ja.html)｜[한국어](https://zionw.github.io/touchdesigner-tutorial/ko.html)（譯文由 AI 產生，未經母語人士校對）

> **本頁面內容皆為 AI 生成，內容尚未確認完畢。使用前請查證官方文件，並在 TouchDesigner 裡實際測試。**

繁體中文的 TouchDesigner 教學網頁，用實際軟體截圖說明每個步驟，附可下載的範例檔。

- [基礎](https://zionw.github.io/touchdesigner-tutorial/#basics)：介面、快捷鍵與參數
- [光雕設定](https://zionw.github.io/touchdesigner-tutorial/#mapping)：Corner Pin 對位與 kantanMapper
- [粒子系統](https://zionw.github.io/touchdesigner-tutorial/#particles)：用 POP 製作 8000 顆粒子
- [動態海報](https://zionw.github.io/touchdesigner-tutorial/#poster)：會流動的 4:5 海報
- [互動](https://zionw.github.io/touchdesigner-tutorial/#interaction)：滑鼠、攝影機、Arduino 與 ESP32
- [音像](https://zionw.github.io/touchdesigner-tutorial/#av)：分析聲音、Ableton Link、TDAbleton、MIDI 與 OSC
- [節點圖鑑](https://zionw.github.io/touchdesigner-tutorial/#nodes)：655 種節點的用途、參數與預設值，可搜尋。127 個常用節點附詳細說明，全部參數都有中文對照。87 個節點附 TouchDesigner 實際算出的結果圖，另有 7 個常見組合配方（殘影、音樂跳動、感測器去抖動、綠幕去背、Instancing、粒子、發光標題），各附結果與節點網路截圖
- [AI 與 MCP](https://zionw.github.io/touchdesigner-tutorial/#mcp)：安裝 TouchDesigner MCP，用 AI 操作軟體
- [範例檔](https://zionw.github.io/touchdesigner-tutorial/#files)：七個 `.tox`，也可以從 [`downloads/`](downloads) 取得

## 測試環境

- 截圖與範例檔來自 macOS 的 TouchDesigner 2025.32820 與 2025.33550（Non-Commercial）。範例檔需要 2025 版以上。
- 投影機輸出、即時攝影機、實體 Arduino 與 ESP32 開發板，以及 Windows 都沒有實測。
- 音像分頁以 Ableton Live 12.1.5 Suite 與 TDAbleton 2.6.9 實測，虛擬音訊與虛擬 MIDI 驅動程式沒有實測。

## 在自己的電腦開啟

```
python3 -m http.server 8000
```

再用瀏覽器打開 http://localhost:8000/ 。

## 版權

非官方教學。TouchDesigner 的軟體介面、圖示與內建素材的著作權屬 Derivative，不隨本倉庫授權。[touchdesigner-mcp](https://github.com/8beeeaaat/touchdesigner-mcp) 由 8beeeaaat 開發，採 MIT 授權。Ableton 與 Live 是 Ableton AG 的商標，截圖中的介面著作權屬 Ableton。
