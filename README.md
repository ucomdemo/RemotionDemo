# RemotionDemo｜ChatGPT Desktop App 外掛介紹

這是用 **ChatGPT** 建立的課程範例網站，示範如何把 **Remotion** 製作的動畫放在網頁首屏（Hero）。課程使用 Gmail、Google Calendar 與 Google Drive 的模擬資料，帶初學者整理一份會前小抄。

## Hero 動畫

一隻橘貓在 10 秒內演出 ChatGPT 桌面版的五種用法。Remotion 將動畫匯出為 [WebM](media/desktop-paper-cat-v01/desktop-features.webm) 與 [MP4](media/desktop-paper-cat-v01/desktop-features.mp4)，再由 [`index.html`](index.html) 的 `<video>` 元素播放。訪客可以暫停動畫。裝置開啟「減少動態效果」時，頁面會先顯示[靜態封面](media/desktop-paper-cat-v01/poster.jpg)，由訪客決定是否播放。
