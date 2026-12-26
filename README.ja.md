# ASP.NET Core 基礎から実プロジェクトまで - コードリスト

[English](README.md) | 日本語 | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [Deutsch](README.de.md) | [Español](README.es.md)

## 本書について

『ASP.NET Core 基礎から実プロジェクトまで』は、.NET 8 LTS（ASP.NET Core 8.0 / C# 12）をベースラインとして固定した全景的な実践書です。roadmap.sh の ASP.NET Core 学習ロードマップを骨格に、環境構築から本番デプロイまでを一気通貫で案内し、2 つの実プロジェクトが全書を貫きます。各章のコードはすべて実行可能です（学習ロードマップを参考にしており、公式提携出版物ではありません）。

全 42 章は、ミドルウェアパイプライン、依存性注入、EF Core、Web API などのコアメカニズムから始まり、Identity/JWT/OIDC 認証・認可体系と xUnit/Testcontainers による単体・結合テストの防線を順次実装し、続いて全書を貫くプロジェクト実践に入ります。性能負荷テスト、コンテナ化、CI/CD、可観測性という完全な本番パイプラインを走り切り、マイクロサービス進化ロードマップと .NET Aspire の展望で締めくくります。.NET のバックグラウンドは不要です。任意のバックエンド言語の基礎があれば読み始められ、Java/Spring、Python、フロントエンド出身の転向エンジニア、モダン化を進めたい .NET Framework のベテラン、コンピュータ系の学生に適しています。第 2 章の構文対照と第 32 章の概念マッピングの専章は、Spring Boot などの技術スタックの開発者が既存の経験を転用するのを助け、HTTP と SQL の最小限の必須事項は第 4 章で補完します。全書はプログラミングをゼロから教えるものではありません。

## 本書の特徴

**第一に、バージョンベースラインを .NET 8 LTS に固定しています。** すべての例は .NET 8 LTS（ASP.NET Core 8.0 / C# 12）に基づいて書かれており、本文はバージョン更新によってすぐに古くなることはありません。.NET 9/10 の変更は増分コラムとして紹介します。

**第二に、2 つの実プロジェクトが全書を貫き、「実行可能」は宣伝文句ではなくエンジニアリング上の約束です。** 認証機能は saas-identity-platform-aspnetcore に、全スタックを貫くプロジェクトは lab-management-system-aspnetcore に置かれ、サンプルリポジトリはいずれもタグを固定済みで、clone すればすぐに実行できます。

**第三に、意思決定表駆動の技術選定教育です。** ミドルウェア vs フィルター、EF Core vs Dapper、cookie vs JWT——重要な選択のたびに意思決定表を用意し、どのような場面でどの方式を選ぶべきかを教えます。

**第四に、完全な本番パイプラインで締めくくります。** 第 5 巻では負荷テストデータ、コンテナ化、CI/CD、障害演習を走り切り、コンテナ化・可観測・ロールバック可能な実システムを届け、マイクロサービスへの進化ロードマップを示します。

## ケースリポジトリ

| リポジトリ名 | 説明 |
| :--- | :--- |
| [saas-identity-platform-aspnetcore](https://github.com/zcqiand/saas-identity-platform-aspnetcore) @ v0.3.33-20260928 | ASP.NET Core 8.0 / .NET 8.0 / C# 12 による SaaS マルチテナント・マルチアプリ認証プラットフォーム。マルチテナント、メンバーとロールメニュー、OAuth/OIDC クライアント管理、ログイン保護をカバー |
| [lab-management-system-aspnetcore](https://github.com/zcqiand/lab-management-system-aspnetcore) @ v0.2.32-20260928 | ASP.NET Core 8.0 / .NET 8.0 / C# 12 による建築工事ラボ管理システムの貫通プロジェクト。認証、契約、ディクショナリ、集計レポートなどの業務モジュールをカバー |

> 同梱のサンプルリポジトリは独立して実行可能なプロジェクトで、タグを固定済み、完全なテストと CI を含み、clone すればすぐに実行できます。

## コードリストについて

本書のすべてのコードリストは本ディレクトリに収録されており、原稿中の「代码清单 N-M」の見出しブロックに対応しています。

### 実行環境

```bash
# 環境要件：.NET 8 SDK（サンプルリポジトリは ASP.NET Core 8.0 / C# 12 プロジェクト、本書のリストも同一バージョン）
dotnet --list-sdks
# サンプルリポジトリをクローンし、固定タグに切り替えて依存関係を復元して起動します（ラボ管理システムを例に）
git clone https://github.com/zcqiand/lab-management-system-aspnetcore.git
cd lab-management-system-aspnetcore && git checkout v0.2.32-20260928
dotnet restore
dotnet run --project src
# 個別のリストファイルを実行する：リストの多くはサンプルリポジトリの実コードからの抜粋なので、元のプロジェクトに戻して実行することを推奨します。独立したコンソール系のリストは新しいプロジェクトで検証できます
dotnet new console -o demo
# リストのコードを demo/Program.cs に置き換えてから実行します
dotnet run --project demo
# プロジェクト付属のテストを実行します
dotnet test
```

### ディレクトリ構造

```
src/
├── 代码清单1-* … 代码清单42-*   # 第 1-42 章、合計 189 個のリストファイル（命名「代码清单N-M_ 描述.扩展名」）
└── extracted_code_manifest.json   # 全リストのインデックス（title/lang/chapter_file/line/extracted_file/source）
```
