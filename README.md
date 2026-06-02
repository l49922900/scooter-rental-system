## MyGO!!!我的行動租車網站

- 這是我的獨立開發的個人專案，它的名字是「MyGO!!!我的行動租車網站」，這個專案將機車租賃店家常用的功能給數位化，為店家提供一個方便使用與管理的平台，旨在解決以下痛點:

    1.許多機車租賃店家至今仍在使用傳統紙筆紀錄方式，這造成了許多不便，比如資料管理上的困難，
        店家要查找某筆資料時需在一堆文件裡翻找。
  
    2.對客戶來說，他們不能及時下訂單，需要打電話或實際造訪店家才能下訂，這造成許多不便。

- 這個專案有以下業務功能，以解決上述痛點:

    1.業務功能特點:讓商家管理車輛並註記維修資訊。比如可以將機車標註為維修中，並分配專人進行維修。維修中的機車不會進行出租。

    2.前台:註冊登入、預約租車、個人訂單管理。
  
    3.後台:會員管理、車輛資訊、車輛維修、訂單管理、流量監控。

## 技術棧 (Tech Stack)

本專案主要使用以下技術進行開發：

* **後端語言**：Java
* **後端框架**：Spring Boot、Spring MVC
* **安全性與登入驗證**：Spring Security、BCrypt 密碼加密
* **資料存取**：Spring Data JPA、JDBC
* **資料庫**：MySQL
* **模板引擎**：Thymeleaf
* **專案建置工具**：Maven
* **容器化與環境設定**：Docker、Docker Compose
* **版本控制**：Git、GitHub
* **前端頁面**：HTML、CSS、Thymeleaf templates
* **設定管理**：使用 `.env.example` 與 `docker-compose.example.yml` 作為環境設定範本，避免將本機密碼與機敏資訊提交至 GitHub

## 系統架構 (System Architecture)

本專案採用 Spring Boot Web MVC 架構，依照 Controller、Service、Repository 分層設計，將使用者請求、商業邏輯與資料存取責任拆分，讓程式結構較容易維護與擴充。

```text
使用者瀏覽器
    ↓
Thymeleaf 頁面
    ↓
Controller 層
處理使用者請求、表單送出與頁面路由
    ↓
Service 層
處理租車預約、車輛狀態、會員管理、維修管理等商業邏輯
    ↓
Repository 層
透過 Spring Data JPA / JDBC 存取資料庫
    ↓
MySQL 資料庫
儲存會員、車輛、預約、訂單與維修資料
```

系統中前台主要提供一般使用者註冊登入、瀏覽車輛、預約租車與管理個人訂單；後台則提供管理者進行會員管理、車輛資訊維護、車輛維修狀態調整、訂單管理與流量監控。登入與權限控管由 Spring Security 負責，密碼使用 BCrypt 進行雜湊處理，避免直接儲存明文密碼。

在資料存取方面，專案同時使用 Spring Data JPA 與 JDBC。Spring Data JPA 用於一般資料表操作與實體關聯處理，JDBC 則用於較需要明確控制 SQL 查詢流程的資料存取情境。環境設定部分提供 Dockerfile、`.env.example` 與 `docker-compose.example.yml`，方便建立本地開發環境，同時避免將實際帳號密碼提交到版本控制中。

## 專案亮點 (Project Highlights)

* 採用 Controller、Service、Repository 分層架構，將請求處理、商業邏輯與資料存取拆分。
* 實作會員註冊、登入驗證與 BCrypt 密碼加密，避免儲存明文密碼。
* 支援車輛狀態管理，可將車輛標記為維修中，避免維修車輛被預約出租。
* 提供前台與後台功能，涵蓋使用者租車流程與管理者維護流程。
* 使用 Spring Data JPA 與 JDBC 處理資料存取，練習不同資料操作方式。
* 提供 Docker 與 Docker Compose 範例設定，方便建立本地開發環境。
* 使用 `.env.example` 管理環境變數範本，避免將本機機敏資訊提交至 GitHub。



## 資料庫結構 (ER Model)

以下是專案的資料庫 ER 模型圖：

![ER Model](ER_MODEL.jpg)
