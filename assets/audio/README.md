# 八站繁體中文語音導覽

每站一份原創繁體中文逐字稿。站頁中可展開閱讀，[narration.csv](narration.csv) 收錄合成輸入、實測時長、音檔位置與 SHA-256。播放器使用本站 MP3，不連語音服務、無背景音樂、無金鑰。

## 渲染與再散布依據

採用 [Luigi/PrimeTTS v2.1 模型卡](https://huggingface.co/Luigi/PrimeTTS)，使用 16 kHz MB-iSTFT-VITS 三聲線模型的 Anchen（sid 1）。發布者將權重列為 [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0)，模型卡「Credits & licenses」載明三種預設合成聲線的來源。以本站原創稿本機推論，交付成品語音，不含模型、參考錄音、現成朗讀、音樂或第三方文章。模型授權沒有為這些輸出另設僅供個人、禁止商用或禁止再散布條款。這份說明記錄可將本批成品隨本站公開提供播放、下載的依據，並未向讀者另行授予第三人聲音人格權。

以 pypinyin 將中文轉為注音；對「帕德嫩、查士丁尼、狄奧多拉、穹頂、肋拱、格凹、夾層、承重、德紹」等逐詞設定讀音，以模型的注音、聲調與空白交錯輸入 ONNX Runtime CPU。逐句合成後加短暫停頓，以 FFmpeg 調整速度與響度，輸出單聲道 24 kHz、64 kbps MP3。各頁標籤顯示四捨五入至秒的實際片長，精確值見 CSV。
