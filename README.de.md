# ASP.NET Core von den Grundlagen bis zur Praxis - Codelistings

[English](README.md) | [日本語](README.ja.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | Deutsch | [Español](README.es.md)

## Über dieses Buch

„ASP.NET Core von den Grundlagen bis zur Praxis“ ist ein umfassendes Praxisbuch, das auf der Basislinie .NET 8 LTS (ASP.NET Core 8.0 / C# 12) aufsetzt: Mit dem ASP.NET Core-Lernpfad von roadmap.sh als Gerüst führt es Sie vom Environment-Setup bis zur Produktionsbereitstellung, zwei echte Projekte ziehen sich durch das gesamte Buch, und der Code jedes Kapitels ist ausführbar (an den Lernpfad angelehnt, keine offizielle Partnerpublikation).

Das Buch umfasst 42 Kapitel. Es beginnt mit Kernmechanismen wie Middleware-Pipeline, Dependency Injection, EF Core und Web API, setzt dann das Authentifizierungs- und Autorisierungssystem mit Identity/JWT/OIDC sowie eine Unit- und Integrationstest-Abwehrlinie mit xUnit/Testcontainers um und geht anschließend in die durchgängige Projektpraxis über: die vollständige Produktionskette aus Lasttests, Containerisierung, CI/CD und Observability, abgerundet mit einem Fahrplan zur Microservice-Evolution und einem Ausblick auf .NET Aspire. Sie benötigen keinen .NET-Hintergrund: Grundkenntnisse in einer beliebigen Backend-Sprache reichen aus, um mit dem Lesen zu beginnen. Das Buch eignet sich für Quereinsteiger aus Java/Spring, Python oder dem Frontend, für .NET Framework-Veteranen, die modernisieren möchten, und für Informatikstudierende; die Syntaxgegenüberstellung in Kapitel 2 und die eigene Konzeptzuordnung in Kapitel 32 helfen Entwicklern von Spring Boot und anderen Stacks, vorhandene Erfahrung zu übertragen, und die minimalen Grundlagen von HTTP und SQL werden in Kapitel 4 ergänzt. Das Buch bringt Programmieren nicht bei null bei.

## Merkmale dieses Buchs

**Erstens: Die Versionsbasislinie ist auf .NET 8 LTS festgelegt.** Alle Beispiele basieren auf .NET 8 LTS (ASP.NET Core 8.0 / C# 12), sodass der Haupttext nicht durch Versionswechsel schnell veraltet; die Änderungen in .NET 9/10 werden in inkrementellen Kolumnen dargestellt.

**Zweitens: Zwei echte Projekte ziehen sich durch das Buch, und „ausführbar“ ist ein Engineering-Versprechen, kein Werbeslogan.** Die Authentifizierungsfähigkeiten stecken in saas-identity-platform-aspnetcore, das durchgängige Full-Stack-Projekt in lab-management-system-aspnetcore; beide Fall-Repositories haben eingefrorene Tags — klonen und loslegen.

**Drittens: Technologieauswahl anhand von Entscheidungstabellen.** Middleware vs. Filter, EF Core vs. Dapper, Cookie vs. JWT — für jede wichtige Abwägung gibt es eine Entscheidungstabelle, die zeigt, welche Option Sie in welcher Situation wählen.

**Viertens: Der Abschluss ist die vollständige Produktionskette.** Band 5 durchläuft Lasttestdaten, Containerisierung, CI/CD und Störungsübungen, liefert ein echtes System, das containerisiert, beobachtbar und rollback-fähig ist, und zeigt einen Weg zur Microservice-Architektur auf.

## Fall-Repositories

| Repository | Beschreibung |
| :--- | :--- |
| [saas-identity-platform-aspnetcore](https://github.com/zcqiand/saas-identity-platform-aspnetcore) @ v0.3.33-20260928 | SaaS-Plattform für Mandantenfähigkeit und mehrere Apps auf Basis von ASP.NET Core 8.0 / .NET 8.0 / C# 12, mit Mandantenfähigkeit, Mitgliedern und Rollenmenüs, OAuth/OIDC-Clientverwaltung und Login-Schutz |
| [lab-management-system-aspnetcore](https://github.com/zcqiand/lab-management-system-aspnetcore) @ v0.2.32-20260928 | Durchgängiges Projekt eines Bauingenieur-Laborverwaltungssystems auf Basis von ASP.NET Core 8.0 / .NET 8.0 / C# 12, mit Geschäftsmodulen wie Authentifizierung, Verträgen, Katalogwörterbüchern und Sammelberichten |

> Die begleitenden Fall-Repositories sind eigenständig ausführbare Projekte mit eingefrorenen Tags, vollständigen Tests und CI — klonen und starten.

## Zu den Codelistings

Alle Codelistings dieses Buchs sind in diesem Verzeichnis gesammelt und entsprechen den Titelblöcken "代码清单 N-M" (Listing N-M) im Manuskript.

### Laufzeitumgebung

```bash
# Voraussetzung: .NET 8 SDK (die Fall-Repositories sind ASP.NET Core 8.0 / C# 12-Projekte; die Listings dieses Buchs haben dieselbe Version)
dotnet --list-sdks
# Fall-Repository klonen, auf den eingefrorenen Tag wechseln, Abhängigkeiten wiederherstellen und starten (Beispiel: Laborverwaltungssystem)
git clone https://github.com/zcqiand/lab-management-system-aspnetcore.git
cd lab-management-system-aspnetcore && git checkout v0.2.32-20260928
dotnet restore
dotnet run --project src
# Einzelne Listing-Datei ausführen: Die meisten Listings sind Auszüge aus echtem Code der Fall-Repositories; Sie sollten sie daher in ihrem Projekt ausführen; eigenständige Konsolen-Listings lassen sich in einem neuen Projekt prüfen
dotnet new console -o demo
# Listing-Code in demo/Program.cs einfügen und dann ausführen
dotnet run --project demo
# Die integrierten Tests des Projekts ausführen
dotnet test
```

### Verzeichnisstruktur

```
src/
├── 代码清单1-* … 代码清单42-*   # Kapitel 1-42, insgesamt 189 Listing-Dateien (benannt als 「代码清单N-M_ 描述.扩展名」, d. h. ListingN-M_description.ext)
└── extracted_code_manifest.json   # Index aller Listings (title/lang/chapter_file/line/extracted_file/source)
```
