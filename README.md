一、專案簡介

本專案為一個 前後端分離的 CRUD 示範系統，
前端使用 純 HTML / CSS / JavaScript（搭配 Live Server），
後端使用 Node.js + Express 串接 MongoDB，
實作完整的 新增（Create）、查詢（Read）、更新（Update）、刪除（Delete） 功能。

此專案主要目的為熟悉 RESTful API 設計、前後端串接流程，以及 MVC 架構概念。

二、系統架構
 前端

HTML / CSS / JavaScript

使用 fetch() 與後端 API 溝通

Live Server 作為本機前端伺服器

 後端

Node.js

Express.js

MongoDB（使用 Mongoose ODM）

CORS 處理跨來源請求

RESTful API

三、專案資料夾結構
backend/
├─ server.js               # 後端進入點
├─ package.json
├─ .env                    # 環境變數（MongoDB 連線字串）
├─ routes/
│   └─ items.js            # API 路由
├─ controllers/
│   └─ itemController.js   # CRUD 商業邏輯
├─ models/
│   └─ Item.js             # MongoDB Schema
└─ node_modules/

frontend/
└─ index.html              # 前端頁面（Live Server）

四、功能說明（CRUD）
 Create（新增）

新增商品名稱、價格、備註

資料即時寫入 MongoDB

 Read（查詢）

載入並顯示所有資料

支援重新載入資料

 Update（更新）

點擊列表「編輯」可修改資料

更新後即時反映在畫面與資料庫

 Delete（刪除）

刪除指定資料

刪除前提供確認提示