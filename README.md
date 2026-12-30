# ASP.NET Core from Basics to Practice - Code Listings

## 📖 Buy the Book · 购买本书

This repository is the companion code for the book. All editions & purchase links: **[https://author.xiangru.uk/books/aspnet-core](https://author.xiangru.uk/books/aspnet-core)**

- Kindle（繁體中文）: https://www.amazon.com/dp/B0HLV92JV4

English | [日本語](README.ja.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [Deutsch](README.de.md) | [Español](README.es.md)

## About This Book

"ASP.NET Core from Basics to Practice" is a comprehensive hands-on book pinned to the .NET 8 LTS baseline (ASP.NET Core 8.0 / C# 12): built on the roadmap.sh ASP.NET Core learning path as its skeleton, it takes you from environment setup all the way to production deployment, with two real projects running through the entire book and runnable code in every chapter (the learning path is aligned with, not an officially affiliated publication).

Across 42 chapters, the book starts with core mechanisms such as the middleware pipeline, dependency injection, EF Core, and Web API, then implements the Identity/JWT/OIDC authentication and authorization system along with a unit and integration testing defense line built on xUnit/Testcontainers, before moving into the end-to-end project practice: the complete production pipeline of load testing, containerization, CI/CD, and observability, closing with a microservices evolution roadmap and an outlook on .NET Aspire. You do not need a .NET background: a foundation in any backend language is enough to start. It suits career-switching engineers from Java/Spring, Python, or frontend backgrounds, .NET Framework veterans aiming to modernize, and computer science students; the syntax comparison in Chapter 2 and the dedicated concept mapping in Chapter 32 help developers from Spring Boot and other stacks transfer their existing experience, and the minimal essentials of HTTP and SQL are covered in Chapter 4. The book does not teach programming from scratch.

## What Makes This Book Different

**First, the version baseline is pinned to .NET 8 LTS.** All examples are written against .NET 8 LTS (ASP.NET Core 8.0 / C# 12), so the main text does not become outdated quickly with version releases; changes in .NET 9/10 are presented in incremental sidebars.

**Second, two real projects run through the book, and "runnable" is an engineering commitment, not a slogan.** Authentication capabilities live in saas-identity-platform-aspnetcore, the end-to-end full-stack project lives in lab-management-system-aspnetcore, and both case repositories have frozen tags — clone and run.

**Third, decision-table-driven technology selection.** Middleware vs. filters, EF Core vs. Dapper, cookie vs. JWT — every key trade-off comes with a decision table that teaches you which option to choose in which scenario.

**Fourth, the book closes with the full production pipeline.** Volume 5 covers load-test data, containerization, CI/CD, and fault drills, delivering a real system that is containerized, observable, and rollback-ready, along with a roadmap toward microservices.

## Case Repositories

| Repository | Description |
| :--- | :--- |
| [saas-identity-platform-aspnetcore](https://github.com/zcqiand/saas-identity-platform-aspnetcore) @ v0.3.33-20260928 | SaaS multi-tenant multi-app identity platform built on ASP.NET Core 8.0 / .NET 8.0 / C# 12, covering multi-tenancy, members and role menus, OAuth/OIDC client management, and login protection |
| [lab-management-system-aspnetcore](https://github.com/zcqiand/lab-management-system-aspnetcore) @ v0.2.32-20260928 | Construction-engineering lab management system built on ASP.NET Core 8.0 / .NET 8.0 / C# 12, the end-to-end project covering business modules such as authentication, contracts, catalog dictionaries, and summary reports |

> The companion case repositories are stand-alone runnable projects with frozen tags, complete tests and CI included — clone and run.

## About the Code Listings

All code listings in this book are collected in this directory, corresponding to the "代码清单 N-M" (Listing N-M) caption blocks in the manuscript.

### Environment

```bash
# Environment requirement: .NET 8 SDK (the case repositories are ASP.NET Core 8.0 / C# 12 projects; the listings in this book use the same version)
dotnet --list-sdks
# Clone the case repository, check out the frozen tag, restore dependencies, and run (using the lab management system as an example)
git clone https://github.com/zcqiand/lab-management-system-aspnetcore.git
cd lab-management-system-aspnetcore && git checkout v0.2.32-20260928
dotnet restore
dotnet run --project src
# Run a single listing file: most listings are excerpts of real code from the case repositories, so running them back in their project is recommended; stand-alone console listings can be verified in a new project
dotnet new console -o demo
# Replace demo/Program.cs with the listing code, then run
dotnet run --project demo
# Run the project's built-in tests
dotnet test
```

### Directory Structure

```
src/
├── 代码清单1-* … 代码清单42-*   # Chapters 1-42, 189 listing files in total (named 「代码清单N-M_ 描述.扩展名」, i.e. ListingN-M_description.ext)
└── extracted_code_manifest.json   # Index of all listings (title/lang/chapter_file/line/extracted_file/source)
```
