# Hi, I'm TOYA 👋 嗨,我是 TOYA

Independent developer · Studio: **Go-OnSoft**
獨立開發者 · 工作室:**Go-OnSoft**

20+ years of software development: building systems from scratch, operations & maintenance, and migrating systems across heterogeneous platforms / upgrading architecture.
20 年以上軟體開發經驗:從零規劃開發、系統維運、系統異質平台轉換與架構升級。

🌐 Website 個人網站: **https://toyakyo.github.io/**  
🏠 Go-OnSoft studio site 工作室網站: **https://goonsoft.tw2.nde.tw/index.php**

## Projects 作品

### Apps & tools 應用程式與工具

- 🎮 [LangForge](https://github.com/toyakyo/LangForge) — AI-powered game screenshot translator for Windows
  AI 遊戲截圖翻譯工具
- 🪟 LangForge LiveR (private 私有) — Real-time translation window: reads a game window, recognizes Japanese text and draws the Traditional Chinese translation back in place, running on your own PC (ONNX OCR + Ollama, Rust)
  即時翻譯視窗:讀取遊戲畫面、認出日文並把繁體中文蓋回原位,辨識與翻譯在自己的電腦上執行
- 🌐 LangForge RetroX (private 私有) — Text-localization / translation tool driven by local AI (Ollama), with a graphical front end
  以本機 AI 進行文字在地化的翻譯工具,具圖形介面
- 🔆 [BrightTube](https://github.com/toyakyo/BrightTube) — Chrome extension to adjust YouTube video brightness
  調整 YouTube 影片亮度的 Chrome 擴充功能
- 🗂️ [Desktidy](https://github.com/toyakyo/desktidy) — Windows desktop icon organizer: auto-groups shortcuts into draggable translucent groups (WPF, .NET 10)
  Windows 桌面圖示整理工具:自動分成可拖曳的半透明群組
- 📈 System Monitor (private 私有) — Local dashboard for CPU / memory / network / disk / GPU and local AI tools (FastAPI)
  本機系統與 AI 工具監控儀表板
- 🚚 [AppRelo](https://github.com/toyakyo/apprelo) — Windows tool that moves an installed program's folder to another NTFS drive while keeping the original path working through a junction
  Windows 工具:把已安裝程式的資料夾搬到另一個磁碟,並以連結保留原路徑
- ⌨️ [BopoSwitch](https://github.com/toyakyo/BopoSwitch) — Tiny Rust background tool that fixes Zhuyin accidentally typed in English mode
  Rust 寫的常駐小工具:自動修正英文模式下誤打出的注音亂碼
- 🔌 [PortWatch](https://github.com/toyakyo/PortWatch) — Windows tool showing the capabilities, actual speed and status of every USB port and HDMI / DisplayPort output
  Windows 工具:顯示每個 USB 接頭與 HDMI／DP 輸出的規格、速度和狀態
- 📊 deskaiquota (private 私有) — Always-on-top desktop widget (Tauri v2) showing subscription AI usage quotas and reset times, fed by a companion Chrome extension; personal use
  置頂桌面小工具(Tauri v2):集中顯示訂閱制 AI 的額度與重置時間,搭配 Chrome 擴充功能取得資料(自用)
- 🧩 UpdateHub — Chrome extension that collects announcements from RSS, websites, Facebook and X, tidies them into posts (optional on-device AI rewrite), and publishes them to your own page or group after review
  Chrome 擴充功能:從 RSS、官網、Facebook、X 擷取公告,整理成貼文(可用本機 AI 改寫),審核後發佈到自己的粉專或社團
- 🤖 [Neurodesk](https://github.com/toyakyo/Neurodesk) — Chrome extension for local AI assistants (Ollama, LM Studio, Jan, Chrome's built-in Gemini Nano), with a right-click "send selection to ask" menu
  本地 AI 助手 Chrome 擴充功能,支援 Ollama、LM Studio、Jan、Chrome 內建 Gemini Nano,可從右鍵選單把選取文字帶去提問
- 🈶 cPanel zh-TW — Chrome extension that shows the English cPanel interface in Traditional Chinese through an editable translation table, without changing anything on the server
  Chrome 擴充功能:以可編輯的對照表把英文 cPanel 介面顯示為正體中文,不更動主機端任何設定
- 🛣️ [RoadDig Memorial](https://toyakyo.github.io/project-roaddig.html) (private 私有專案) — Memorial remake of a company Android project I took over in 2012, rewritten in Kotlin + Jetpack Compose on Tainan City open data
  2012 年承接的公司 Android 專案之紀念重製版,以 Kotlin 與 Jetpack Compose 重寫,使用臺南市政府開放資料

### AI & fact-checking AI 與查核

- 🔍 [QuickTruth](https://chromewebstore.google.com/detail/quicktruth/deiajfknpkckimmjkfbgdknfokebjhkk) — Chrome extension showing Cofacts and Taiwan FactCheck Center results next to Facebook posts, plus on-device AI analysis
  在 Facebook 貼文旁顯示查核結果並提供本機 AI 分析的 Chrome 擴充功能
- 🧵 [QuickTruth for Threads](https://chromewebstore.google.com/detail/quicktruth-for-threads/gablocinafnbpcchcilolcmkklhhfbje) — Chrome extension (v1.2.1; zh / en / ja) that breaks down Threads posts with on-device AI, adds a whole-thread tool for reply stance and discussion focus, and prepares copy-only questions for Meta AI; no network requests
  Chrome 擴充功能(v1.2.1,中/英/日):以本機 AI 拆解 Threads 貼文語意、句型與手法,新增「整串」回覆立場與討論焦點分析,並備好給 Meta AI 的提問,無任何對外網路請求
- 🧪 [Factchecker](https://toyakyo.github.io/project-factchecker.html) — Multi-model voting article credibility checker (PHP), predecessor of QuickTruth
  多模型投票式文章可信度查核網站,QuickTruth 的前身實驗
- 🗣️ Multi-Agent Decision System — AI roles hold a meeting in a chosen style and reach a conclusion; OpenRouter, local Ollama or multi-model Fusion
  多位 AI 角色依會議風格討論並做出結論,支援 OpenRouter、本機 Ollama 與多模型綜合
- 🏷️ Grokplater — Chrome extension that collects hashtags from X posts and pre-fills a question for standalone Grok to find trending tags, then verifies popularity with X search
  Chrome 擴充功能:在 X 貼文上收集標籤並預填問題給 Grok,取得熱門主題標籤並以 X 搜尋驗證熱度

### Games & simulation 遊戲與模擬

- 🚦 [Spatial-Flow-Simulation](https://github.com/toyakyo/Spatial-Flow-Simulation) — Interactive traffic-signal and indoor pedestrian-flow simulations
  路口號誌與室內人流的互動式模擬
- 🥊 Duel of Echoes (private 私有) — 2D one-on-one fighting game in Godot 4, with all art and audio generated in code
  Godot 4 的 2D 一對一格鬥遊戲,圖像與音效皆由程式生成
- 🏮 Shadowfist Brawlers (private 私有) — Side-scrolling beat-'em-up in Godot 4: 3 fighters, 7 stages, 2-player co-op
  Godot 4 橫向捲軸清版遊戲:3 角色、7 關、雙人同樂
- 🛡️ BraveSquare (private 私有) — Parody terminal JRPG in pure Python with 50 data-driven levels
  純 Python 的終端機 JRPG 惡搞小品,50 個資料驅動關卡
- 🗡️ Echoes of Fate (private 私有) — Martial-arts RPG with a finished 20-chapter script; 8-bit version in progress
  武俠風格 RPG,20 章劇本完稿,8-bit 版製作中
- 🏛️ one-of-113 (private 私有) — Fictional, anonymized single-player legislature simulation built on open data
  虛構、匿名化的單機立法院模擬遊戲,以開放資料為基礎
- 🕹️ [corner-arcade 路邊的電動間](https://goonsoft.tw2.nde.tw/arcade/) — A zero-dependency arcade lobby of ten cabinets in plain HTML / CSS / JavaScript; seven are playable (brawler, falling-block puzzle, two shooters, fighter, 3D racer, finale)
  零依賴的街機大廳網站:十台機台、純原生 HTML / CSS / JavaScript,目前七款可玩(清版動作、落塊消除、兩款射擊、格鬥、3D 賽車、最終回合)
- 🧱 [Stacklaw 疊律方塊](https://goonsoft.tw2.nde.tw/arcade/Lcabinet/game-02/ruleform.html) — Falling-block puzzle where you freely combine five elimination rules, with chain scoring (Godot 4, web build); the rule system and gameplay are my own design
  規則可自由組合的落塊消除遊戲:五條各自獨立的消除法則與連鎖加分(Godot 4 網頁版),玩法與規則系統為自行設計
- 🔢 [1A2B Guess 猜數字](https://play.google.com/store/apps/details?id=tw.goonsoft.abgame.toya) — Classic number-guessing puzzle for Android on Google Play: 21 achievements, records, hints and a scratch pad, 5 languages, offline, no ads
  經典 1A2B 猜數字益智遊戲(Android,已上架 Google Play):21 種成就、歷史紀錄、提示與手寫區,支援 5 種語言,離線、無廣告

## Skills 技能

Kotlin · Jetpack Compose · Godot 4 · C# / WPF · Rust · Tauri · Android · Python · JavaScript · Chrome Extension (MV3) · Generative AI APIs · On-device AI · Local LLMs (Ollama / LM Studio) · GitHub Actions · PHP · SQLite · Simulation · Open data · System design · Operations & maintenance · System migration

## Contact 聯絡

- Email: piscestoya4@gmail.com
- GitHub: [@toyakyo](https://github.com/toyakyo)
- Facebook: [Community 社團](https://www.facebook.com/groups/2150940378645437)
