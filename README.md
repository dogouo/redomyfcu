<h1 align="center">這不是行動逢甲</h1>

<p align="center">
  下一堂課在哪上？哪份作業快截止了？<br>
  給逢甲同學的非官方校園 App，整合課表、打卡與 iLearn 作業。
</p>

<p align="center">
  <a href="https://github.com/dogouo/redomyfcu/releases/download/android_v1.2.1/app-release.apk"><img src="docs/ui/v1.2.1/download-android.svg" width="43%" alt="下載 Android 正式版 APK，v1.2.1 建置 6"></a>
  &nbsp;
  <a href="https://github.com/dogouo/redomyfcu/releases/download/ios_v1.2.1/Runner-v1.2.1-beta-unsigned.ipa"><img src="docs/ui/v1.2.1/download-ios.svg" width="43%" alt="下載 iOS Beta 無簽名 IPA，v1.2.1 建置 6"></a>
</p>

<p align="center">
  <a href="#download">安裝與更新</a> · <a href="#tour">功能圖解</a> · <a href="#faq">常見問題</a> · <a href="https://github.com/dogouo/redomyfcu/releases">歷次發行</a>
</p>

<a id="download"></a>
## 下載與安裝

**[下載 Android APK](https://github.com/dogouo/redomyfcu/releases/download/android_v1.2.1/app-release.apk)**　Android 7.0 以上，下載後開啟 `app-release.apk` 安裝。[正式版更新說明](https://github.com/dogouo/redomyfcu/releases/tag/android_v1.2.1)

> [!IMPORTANT]
> **Android 舊版使用者請直接覆蓋安裝，保留 App 資料。** v1.2.0 建置 4 修正了更新後顯示「找不到密碼」的問題。只要舊版加密資料仍可讀，首次啟動就會自動恢復。先解除安裝或清除資料可能讓密碼和備忘錄無法恢復。

**[下載 iOS IPA](https://github.com/dogouo/redomyfcu/releases/download/ios_v1.2.1/Runner-v1.2.1-beta-unsigned.ipa)**　適用於 iOS 15.0 以上的 ARM64 真機。**IPA 未簽名，需自行簽署後安裝。** [Beta 更新說明](https://github.com/dogouo/redomyfcu/releases/tag/ios_v1.2.1)

iOS Beta 建置 6 尚未完成 iPhone 實機驗證。打卡後，請在校方系統確認出席紀錄。

## v1.2.1 更新重點

- **跟手滑動**　按住左右拖，頁面內容會跟著手指移動，桌布和懸浮導覽列留在原位。想留在這頁，拉回起點再放開就好。
- **減少誤觸**　打開 iLearn 校方網頁後，左右拖動只操作網頁。關閉網頁就能繼續滑動切換分頁。
- **上課中提示**　每日和整週課表都會標出正在上的課。下課後會自動解除高光，連堂課的休息時間也會暫停標示。
- **iLearn**　搜尋教材和作業時會重用相同內容，作業總覽也能更快接續查詢下一筆狀態。
- **減少背景耗用**　離開分頁後會暫停隱藏頁面的動畫。課表只在需要時更新，靜止時不再持續繪製。

<a id="tour"></a>
## 十張圖看懂校園日常

第一次開啟時，用自己的 NID 登入並載入課表。點底部的懸浮導覽列，或在主要頁面左右滑動，就能切換課表、打卡、iLearn、行事曆和設定。

圖卡使用 v1.2.0 的 Flutter 測試環境與 Android 模擬器示範資料。點任一張圖可查看原尺寸 PNG。

### 出門前，先看今天要去哪間教室

<p align="center">
  <a href="docs/ui/v1.2.0/01-campus.png"><img src="docs/ui/v1.2.0/preview/01-campus.webp" width="48%" alt="01 校園日常，從懸浮導覽列切換課表、打卡、iLearn、行事曆與設定"></a>
  <a href="docs/ui/v1.2.0/02-timetable.png"><img src="docs/ui/v1.2.0/preview/02-timetable.webp" width="48%" alt="02 我的課表，切換每日與整週檢視，點課程編輯備忘錄"></a>
</p>

- **查教室與空堂**　每日課表會合併連堂課程，標出正在上課的節次。點「整週」就能比較每天的空堂。
- **記下課堂交代的事**　點課程卡片，寫下下次要帶的模型、講義或分組進度。加退選後，可到「設定 → 更新課表」重新同步。

### 進教室打卡，打開這週的講義

<p align="center">
  <a href="docs/ui/v1.2.0/03-check-in.png"><img src="docs/ui/v1.2.0/preview/03-check-in.webp" width="48%" alt="03 掃碼打卡，在同一頁切換查看今日與歷史打卡紀錄"></a>
  <a href="docs/ui/v1.2.0/04-ilearn.png"><img src="docs/ui/v1.2.0/preview/04-ilearn.webp" width="48%" alt="04 iLearn 我的課程，按週次瀏覽講義、討論區與練習"></a>
</p>

- **核對出席**　進入「打卡 → 掃碼打卡」並允許相機權限。掃描課堂 QR Code 後，切到「打卡紀錄」核對課名、節次與時間。
- **找教材**　在「iLearn → 我的課程」搜尋課名或代碼。進入課程後，可按週次瀏覽，或直接搜尋單元、教材與作業。成績和活動內容依教師開放權限顯示。

> [!NOTE]
> 掃碼時會對裝置上所有已儲存的帳號送出打卡請求。請只保留自己的帳號，並遵守課堂出席規範。

### 下課後，從作業總覽一路到確認繳交

<p align="center">
  <a href="docs/ui/v1.2.0/05-assignments.png"><img src="docs/ui/v1.2.0/preview/05-assignments.webp" width="48%" alt="05 跨課程作業總覽，依待繳、逾期、草稿及已繳狀態篩選"></a>
  <a href="docs/ui/v1.2.0/06-submit.png"><img src="docs/ui/v1.2.0/preview/06-submit.webp" width="48%" alt="06 作業詳情與檔案選擇畫面，檢查限制後在 App 內繳交"></a>
</p>

1. 在「iLearn → 總覽 → 作業總覽」查看各科截止時間。用「待繳」找出還沒交的作業，用「草稿」找出還需要確認的作業。
2. 開啟作業，先看說明、附件和檔案限制。支援檔案上傳且開放繳交的作業，可點「繳交作業 → 選擇檔案」。
3. 送出後確認狀態。**「草稿」仍需正式繳交**，若課程要求同意聲明，請完成確認，再檢查是否顯示「已繳交」。

### 選課看行事曆，約同學看好友課表

<p align="center">
  <a href="docs/ui/v1.2.0/07-calendar.png"><img src="docs/ui/v1.2.0/preview/07-calendar.webp" width="48%" alt="07 校園行事曆，選擇教務、選課或暑修，再指定學年和學期"></a>
  <a href="docs/ui/v1.2.0/08-friends.png"><img src="docs/ui/v1.2.0/preview/08-friends.webp" width="48%" alt="08 好友課表，管理匯入的課表並查看同堂好友人數"></a>
</p>

- **校園行事曆**　要查加退選時間，請在底部「行事曆」選「選課」，再指定學年與學期查看校方 PDF。要查課程期限，則到「iLearn → 行事曆」。
- **好友課表**　從「課表 → 分享我的課表」匯出 `.fcutimetable`，朋友可用「加入好友課表」匯入。回到自己的課表，就能看到同堂好友。課表有異動時，請重新分享最新檔案。

### 把下一堂課放上桌面，換成喜歡的配色

<p align="center">
  <a href="docs/ui/v1.2.0/09-widgets.png"><img src="docs/ui/v1.2.0/preview/09-widgets.webp" width="48%" alt="09 Android 桌面小工具，顯示下一堂課、今日課表與常用捷徑"></a>
  <a href="docs/ui/v1.2.0/10-settings.png"><img src="docs/ui/v1.2.0/preview/10-settings.webp" width="48%" alt="10 設定頁，管理帳號、深淺模式、六種配色和背景圖片"></a>
</p>

- **Android 桌面小工具**　在「設定 → 桌面小工具」選擇下一堂課、今日課表或常用捷徑。從桌面就能開啟打卡、iLearn 和行事曆。
- **個人設定**　可切換深淺模式、六種主題色與背景圖片。帳號管理和「數位逢甲卡」也在設定頁。

<a id="faq"></a>
## 常見問題

<details>
<summary><strong>更新後還是顯示「找不到密碼」，需要刪除帳號嗎？</strong></summary>

請先確認已覆蓋安裝最新版 Android APK，並重新開啟 App。如果原本的加密資料已經遺失或無法讀取，到「設定 → 新增帳號」輸入同一組 NID 和密碼，即可更新該帳號的登入資料。請保留原帳號，避免一併清除課堂備忘錄。

</details>

<details>
<summary><strong>為什麼有的作業只看到校方網頁入口？</strong></summary>

請先確認是否已開放繳交、截止時間及是否允許修改。部分作業類型或課程設定需要在校方網頁完成。若 App 無法確認送出結果，請重新整理或到校方 iLearn 核對，避免重複繳交。

</details>

<details>
<summary><strong>如何切換帳號？移除帳號會清掉什麼？</strong></summary>

到「設定 → 帳號管理」選擇要使用的帳號。移除會清除該帳號在這台裝置的密碼、課表、課堂備忘錄與 iLearn 快取，校方帳號與校方系統裡的資料會保留。

</details>

## 隱私與問題回報

本專案是非官方第三方應用，與逢甲大學無直接關聯。請遵守校方使用規範，出席、作業繳交與選課結果以校方系統紀錄為準。使用本 App 的風險由使用者自行承擔。

- 匯出的課表檔案含有 **NID、課程時間和教室**，只分享給信任的對象。
- 遇到問題可[建立 GitHub Issue](https://github.com/dogouo/redomyfcu/issues/new)。請附上手機型號、系統版本、App 版本、操作步驟與錯誤訊息。公開貼圖前請遮住 NID、姓名及 QR Code，請勿提供密碼或登入權杖。

![License](https://img.shields.io/badge/License-MIT-green)　[查看全部發行版本](https://github.com/dogouo/redomyfcu/releases) · [圖卡圖示授權（Lucide / Feather）](docs/ui/v1.2.0/Lucide-LICENSE.txt)
