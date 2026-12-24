# 小象識字樂園

給小學一年級的識字遊戲：闖關練習筆順，玩複習挑戰、造詞挑戰、一字多音，賺金幣照顧自己的小象（餵食、穿衣、抱抱、洗澡、玩耍、清便便）。

## 線上玩

https://kikichang1206.github.io/elephant-land/

手機、平板（iPhone 的 Safari 也可以）直接打開網址就能玩。

**當成 App 用（iPhone）**：用 Safari 打開網址 → 點下方「分享」→「加入主畫面」。之後從桌面的小象圖示打開，會是全螢幕、沒有網址列。
注意：iPhone 上「主畫面 App」和「Safari」的進度是分開存的，建議固定從主畫面圖示打開。

## 怎麼開啟（本機）

用瀏覽器直接開啟 `index.html` 就可以玩，不需要安裝任何東西（`chars.js` 要和 `index.html` 放在同一個資料夾）。
需要連網載入 [Hanzi Writer](https://hanziwriter.org/) 程式（jsDelivr）。
約 270 個一年級常用字的筆順資料已經內建在 `chars.js`；不在裡面的字，會再從網路查詢。

## 檔案

- `index.html`：遊戲本體（單一檔案）
- `chars.js`：內建的筆順資料，來自 [hanzi-writer-data](https://github.com/chanind/hanzi-writer-data)（Arphic Public License）
- `zy.js`：常用字注音（家長新增字時自動帶入），來自 Unicode Unihan 的讀音（台灣讀音優先，經 [unicode-pinyin](https://www.npmjs.com/package/unicode-pinyin)，MIT；資料 © Unicode, Inc.，Unicode License v3），並依教育部讀音修正部分兩岸差異字
- `設計說明.md`：各頁面的設計、規則和數值

## 資料儲存

進度只存在這台裝置的瀏覽器（localStorage，key：`elephantLand`），不會上傳到任何伺服器。
家長專區可以匯出備份文字（複製保存），之後再貼回來匯入。

第一次開啟時，如果瀏覽器裡有舊版「筆順小達人」（`strokeStars`）或「小象養成記」（`elephantGame`）的進度，會自動搬過來。
