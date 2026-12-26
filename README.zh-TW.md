# ASP.NET Core 從入門到專案實踐 - 程式碼清單

[English](README.md) | [日本語](README.ja.md) | [简体中文](README.zh-CN.md) | 繁體中文 | [Deutsch](README.de.md) | [Español](README.es.md)

## 關於本書

《ASP.NET Core 從入門到專案實踐》是一本基線鎖定 .NET 8 LTS（ASP.NET Core 8.0 / C# 12）的全景實戰書：以 roadmap.sh ASP.NET Core 學習主線為骨架，帶你從環境搭建一路走到生產部署，兩個真實專案貫穿全書，每章程式碼可執行（學習路線對標，非官方合作出版物）。

全書 42 章，從中介軟體管道、依賴注入、EF Core 與 Web API 等核心機制講起，依次落地 Identity/JWT/OIDC 認證授權體系與 xUnit/Testcontainers 單元+整合測試防線，再進入貫穿專案實戰，走完效能壓測、容器化、CI/CD 與可觀測性的完整生產鏈路，收於微服務演進路線與 .NET Aspire 展望。你不需要 .NET 背景：具備任意一門後端語言基礎即可開讀，Java/Spring、Python 或前端背景的轉軌工程師、想完成現代化的 .NET Framework 老兵、計算機在校生都適合；第 2 章語法對照與第 32 章概念對映專章幫 Spring Boot 等技術棧開發者平移已有經驗，HTTP 與 SQL 的最小必備在第 4 章補齊，全書不從零教程式設計。

## 本書特點

**第一，版本基線鎖定 .NET 8 LTS。** 所有示例基於 .NET 8 LTS（ASP.NET Core 8.0 / C# 12）寫作，正文不因版本迭代快速過時，.NET 9/10 的變化以增量專欄呈現。

**第二，兩個真實專案貫穿，「可執行」是工程承諾而非宣傳語。** 認證能力落在 saas-identity-platform-aspnetcore，全棧貫穿專案落在 lab-management-system-aspnetcore，案例倉均已凍結 tag，clone 即跑。

**第三，決策表驅動的選型教學。** 中介軟體 vs 過濾器、EF Core vs Dapper、cookie vs JWT——每處關鍵取捨都給決策表，教你在什麼場景選什麼方案。

**第四，完整生產鏈路收尾。** 卷五走完壓測資料、容器化、CI/CD 與故障演練，交付一個容器化、可觀測、可回滾的真實系統，並給出向微服務演進的路線。

## 案例倉庫

| 倉庫名 | 說明 |
| :--- | :--- |
| [saas-identity-platform-aspnetcore](https://github.com/zcqiand/saas-identity-platform-aspnetcore) @ v0.3.33-20260928 | 基於 ASP.NET Core 8.0 / .NET 8.0 / C# 12 的 SaaS 多租戶多應用身份平臺，覆蓋多租戶、成員與角色選單、OAuth/OIDC 客戶端管理與登入防護 |
| [lab-management-system-aspnetcore](https://github.com/zcqiand/lab-management-system-aspnetcore) @ v0.2.32-20260928 | 基於 ASP.NET Core 8.0 / .NET 8.0 / C# 12 的建築工程實驗室管理系統貫穿專案，覆蓋認證、合同、目錄字典與彙總報表等業務模組 |

> 配套案例倉庫為獨立可跑工程，已凍結 tag，含完整測試與 CI，clone 即跑。

## 程式碼清單說明

本書所有程式碼清單均收錄於本目錄，對應書稿中「程式碼清單 N-M」標題塊。

### 執行環境

```bash
# 环境要求：.NET 8 SDK（案例仓库为 ASP.NET Core 8.0 / C# 12 工程，本书清单与之同版本）
dotnet --list-sdks
# 克隆案例仓库、切到冻结 tag 后还原依赖并启动（以实验室管理系统为例）
git clone https://github.com/zcqiand/lab-management-system-aspnetcore.git
cd lab-management-system-aspnetcore && git checkout v0.2.32-20260928
dotnet restore
dotnet run --project src
# 运行单个清单文件：清单多为案例仓实码摘录，建议放回所属工程运行；独立控制台类清单可新建工程验证
dotnet new console -o demo
# 将清单代码替换 demo/Program.cs 后执行
dotnet run --project demo
# 运行工程自带测试
dotnet test
```

### 目錄結構

```
src/
├── 代码清单1-* … 代码清单42-*   # 第 1-42 章，共 245 个清单文件（命名「代码清单N-M_ 描述.扩展名」）
└── extracted_code_manifest.json   # 全部清单索引（title/lang/chapter_file/line/extracted_file/source）
```
