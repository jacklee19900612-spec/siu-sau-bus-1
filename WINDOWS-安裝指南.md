# 小秀上村巴士 iOS 版 — Windows 安裝指南（冇 Mac 都裝到）

你冇 Mac 都可以裝到原生 iOS 版，方法分三步：

1. **GitHub 雲端編譯**：將項目上載去你自己嘅 GitHub，GitHub 嘅 Mac 伺服器會幫你編譯出一個「未簽名 IPA」安裝檔。
2. **Windows 簽名安裝**：用 Sideloadly 以你自己嘅 Apple ID 簽名，再經 USB 裝入 iPhone。
3. **iPhone 開啟信任**：開開發者模式同信任你嘅 Apple ID，就可以開 app。

全程免費（用免費 Apple ID），第一次大約需要 20–30 分鐘，之後每 7 日用 Sideloadly 再撳一次 Start 續簽就得（見最後「重要限制」）。

> ⚠️ **密碼安全**：Apple ID 密碼只可以入喺 Sideloadly／Apple 官方頁面，
> **唔好俾任何人，包括 Muse**。GitHub 密碼亦一樣，唔好話俾任何人知。
> 如果唔放心，可以另外開一個後備 Apple ID 專門用嚟簽名。

準備嘢：Windows 電腦、iPhone（iOS 16 或以上）、可傳輸數據嘅 USB 線、
Apple ID、電郵（開 GitHub 帳戶用）。

---

## 第一步：GitHub 雲端編譯未簽名 IPA

### 1.1 開 GitHub 帳戶同新項目（Repository）

1. 用瀏覽器去 **github.com**，撳 **Sign up** 用電郵註冊（已有帳戶就 **Sign in**）。
2. 登入後撳右上角 **＋ → New repository**。
3. **Repository name** 入：`siu-sau-bus`
4. 揀 **Private**（私人）定 **Public**（公開）？
   - **Private（建議）**：原始碼只有你自己睇到。免費帳戶每月有免費 Actions
     運算額度（約等於 2,000 分鐘 Linux 時間；macOS 伺服器約以 10 倍速度
     扣除額度，即每月大約夠跑 190 分鐘 macOS）。呢個 app 編譯一次只需
     幾分鐘，額度綽綽有餘，唔使俾錢。留意唔好無故重複撳好多次 Run。
   - **Public**：Actions 免費無限用，但成個項目原始碼（包括背景相）會公開，
     任何人都可以睇同下載。唔介意先好揀。
   - 無論邊種，**唔好**將 Apple ID 密碼或者任何密碼放上 GitHub。
5. 其他選項唔使改（**唔好**剔 "Add a README file"），撳 **Create repository**。

### 1.2 上載項目檔案

1. 先喺 Windows 解壓 `SiuSauBus-iOS.zip`。解壓後打開資料夾，你應該見到：
   `SiuSauBus.xcodeproj`、`SiuSauBus` 資料夾、`.github` 資料夾、
   `README.md`、`WINDOWS-安裝指南.md` 等檔案。
   - 如果見唔到 `.github` 資料夾，係因為 Windows 預設隱藏咗佢：
     喺檔案總管上面揀 **檢視 → 顯示 → 隱藏的項目**，剔選之後就會出現。
2. 返去 GitHub 你個 repository 頁面，撳 **uploading an existing file**
   （新 repository 頁面中間有呢句連結；如果已經有檔案，就撳
   **Add file → Upload files**）。
3. 將解壓資料夾入面**所有檔案同資料夾全選**（Ctrl+A），拖入 GitHub
   上載區。**重點**：
   - `.github` 資料夾必須一齊上載，入面嘅 workflow 先係雲端編譯嘅關鍵。
   - **唔好**上載 `SiuSauBus-iOS.zip` 本身，要上載解壓後嘅內容。
   - 上載完成後，repository 首頁應該直接見到 `SiuSauBus.xcodeproj`
     同 `.github`，**唔可以**多包一層 `ios-bus-dashboard` 資料夾；
     如果包多咗一層，Actions 會搵唔到 workflow，要刪走重新上載正確結構。
4. 拉到頁面底部，撳 **Commit changes**。

> 如果網頁拖放上載唔到 `.github` 隱藏資料夾，改用 **GitHub Desktop**
> （desktop.github.com 免費下載）：
> 1. 安裝後登入你嘅 GitHub 帳戶，揀 **Clone a repository**，揀 `siu-sau-bus`，
>    記住佢 clone 去邊個資料夾。
> 2. 將解壓後所有檔案（包括 `.github`，記得先顯示隱藏項目）複製入
>    clone 出嚟嗰個資料夾。
> 3. 返 GitHub Desktop，左下角 Summary 隨便寫一句（例如 `add project`），
>    撳 **Commit to main**，再撳上面 **Push origin**。
>
> 熟悉指令嘅亦可以用 git：喺解壓資料夾開 PowerShell，執行
> `git init`、`git add .`、`git commit -m "add project"`、
> `git branch -M main`、
> `git remote add origin https://github.com/你嘅用戶名/siu-sau-bus.git`、
> `git push -u origin main`。

### 1.3 執行編譯同下載 IPA

1. 喺 repository 頁面上面撳 **Actions** 分頁。
   - 如果 GitHub 問係咪啟用 workflows，撳 **I understand my workflows,
     enable them**。
2. 左邊揀 **Build unsigned iOS IPA**，再撳右邊 **Run workflow**
   → 保持 Branch 係 `main` → 撳綠色 **Run workflow**。
   （上載嗰陣如果已經自動跑咗一次，就唔使再撳。）
3. 等幾分鐘，黃色圓圈轉做綠色剔號 ✅ 就係編譯成功。
   撳入嗰次運行，拉到最底 **Artifacts** 區，撳
   **SiuSauBus-unsigned-ipa** 下載。
4. 下載返嚟係一個 zip，解壓後得到 **`SiuSauBus-unsigned.ipa`**，
   呢個就係安裝檔。留意：呢個 IPA 未簽名，**唔可以**直接喺 iPhone 撳開，
   要做埋第二步簽名。
5. 如果運行變紅色 ❌ 失敗：撳入去，再撳紅色嗰步展開 log，
   將錯誤訊息影相俾 Muse，唔好自己亂改檔案再試好多次（會浪費免費額度）。

---

## 第二步：Windows 用 Sideloadly 簽名安裝

### 2.1 安裝前置軟件（只做一次）

1. **iTunes 同 iCloud（Apple 官網版）**：Sideloadly 需要呢兩個程式嘅
   「網頁版」，**Microsoft Store 版唔得**。
   - 如果你部電腦已經有 Microsoft Store 版 iTunes／iCloud，
     先去 **設定 → 應用程式** 將佢哋卸載。
   - 去 Apple 官網（apple.com）下載 iTunes 同 iCloud 嘅 Windows 版安裝。
     Sideloadly 官網下載頁亦有齊呢啲連結，跟佢啲連結裝就最穩陣。
   - 裝完最好重新開機一次。
2. **Sideloadly**：只去官方網站 **sideloadly.io** 下載 Windows 版
   （一般揀 64-bit），安裝。唔好去其他網站下載，避免假冒程式偷密碼。

### 2.2 簽名同安裝

1. 用 USB 線將 iPhone 駁去 Windows 電腦，解鎖 iPhone，
   彈出「信任呢部電腦？」就撳**信任**並輸入 iPhone 密碼。
2. 開 **Sideloadly**，確認最上面 **iDevice** 欄見到你部 iPhone 名稱。
   見唔到就睇下面「常見錯誤排解」。
3. 將 **`SiuSauBus-unsigned.ipa`** 拖入 Sideloadly 嘅 IPA 欄
   （或者撳 IPA 欄揀檔案）。
4. 喺 **Apple ID** 欄入你嘅 Apple ID 電郵，撳 **Start**。
5. Sideloadly 會彈出要你入 Apple ID 密碼——密碼只會用嚟向 Apple
   申請簽名證書。入完之後，如果你有開雙重認證，Apple 會傳驗證碼去你
   嘅裝置，照 Sideloadly 提示入返個碼。
6. 等佢跑完顯示 **Done**，iPhone 主畫面就會出現「小秀上村巴士」圖示。

---

## 第三步：iPhone 開啟開發者模式同信任

第一次開 app 之前要做呢兩樣（只做一次）：

1. **開發者模式**：iPhone **設定 → 私隱與保安 → 開發者模式** → 開啟
   → 重新開機 → 開機後再確認開啟。
   （如果「開發者模式」選項未出現，通常係裝咗 app 之後先會出現，
   裝完再返嚟睇。）
2. **信任你嘅 Apple ID**：iPhone **設定 → 一般 → VPN 與裝置管理**
   → 揀你嘅 Apple ID → 撳**信任**。
3. 返主畫面撳「小秀上村巴士」圖示，應該開到，左右分欄、
   底部股市同交通（香港電台交通消息）走馬燈自動捲動。
   撳路線旁 ♥ 加入喜愛，喜愛路線尚餘 5 分鐘到站時會聲音提示「尚餘5分鐘到站」（只喺 app 開啟時有效，左欄可開關提示聲）。

---

## 重要限制（免費 Apple ID）

- **7 日到期**：免費 Apple ID 簽名嘅 app，7 日後會打唔開。
  到期前後都得，駁返 Windows 電腦，開 Sideloadly，
  用同一個 IPA 同 Apple ID 再撳一次 **Start** 就續簽完成。
  **唔好卸載 app**，直接續簽可以保留自選股票等資料。
- **最多 3 個**：每部 iPhone 同時最多裝 3 個呢類自己簽名嘅 app。
- **App ID 限額**：免費帳戶每 7 日最多註冊 10 個 App ID，
  同一個 app 續簽唔會重複消耗；唔好短時間內裝好多唔同 app。
- 想唔使每星期續簽，可以加入 **Apple Developer Program（每年 US$99）**，
  簽名有效期變 1 年，仲可以用 TestFlight 俾其他人裝。

---

## 常見錯誤排解

- **Sideloadly 見唔到 iPhone**
  → 換條可傳輸數據嘅 USB 線／換 USB 插口；解鎖 iPhone 並撳「信任」；
  確認 iTunes 同 iCloud 係 Apple 官網版（唔係 Microsoft Store 版），
  唔啱就卸載重裝官網版再重新開機。
- **簽名失敗／登入失敗**
  → 檢查 Apple ID 電郵同密碼有冇打錯；雙重認證碼要入最新嗰個；
  如果提示 App ID 限額，等幾日或者刪走唔用嘅側載 app 再試。
- **GitHub Actions 紅色失敗**
  → 撳入運行展開紅色步驟，將 log 影相俾 Muse 跟進；
  同時檢查 repository 根目錄係咪直接有 `SiuSauBus.xcodeproj`
  同 `.github/workflows/build-ipa.yml`，有冇包多一層資料夾。
- **app 裝咗但開唔到，話不受信任**
  → 做第三步：開開發者模式（要重開機）同喺「VPN 與裝置管理」信任。
- **app 用咗一星期突然打唔開**
  → 7 日簽名到期，駁 Windows 用 Sideloadly 再 Start 續簽，唔使卸載。
- **app 入面冇巴士資料**
  → 檢查 iPhone 網絡，撳「⟳ 更新」手動刷新；
  深夜／非服務時間部分路線顯示「暫無預計班次」屬正常。

---

## 之後更新版本點做？

Muse 俾你新版項目 zip 之後：將新檔案上載去 GitHub repository
（覆蓋舊檔），去 Actions 再 Run workflow，下載新 IPA，
再用 Sideloadly Start 一次就更新完成，資料會保留。
