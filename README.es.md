# ASP.NET Core de cero a la práctica - Listados de código

[English](README.md) | [日本語](README.ja.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [Deutsch](README.de.md) | Español

## Sobre este libro

«ASP.NET Core de cero a la práctica» es un libro práctico integral anclado a la línea base .NET 8 LTS (ASP.NET Core 8.0 / C# 12): con la ruta de aprendizaje de ASP.NET Core de roadmap.sh como esqueleto, te lleva desde la configuración del entorno hasta el despliegue en producción, dos proyectos reales recorren todo el libro y el código de cada capítulo es ejecutable (alineado con la ruta de aprendizaje, no es una publicación oficial asociada).

A lo largo de 42 capítulos, el libro comienza con los mecanismos centrales como el pipeline de middleware, la inyección de dependencias, EF Core y Web API; después implementa el sistema de autenticación y autorización Identity/JWT/OIDC junto con una línea de defensa de pruebas unitarias y de integración basada en xUnit/Testcontainers, y luego entra en la práctica de proyectos integrales: el ciclo de producción completo de pruebas de carga, contenerización, CI/CD y observabilidad, cerrando con una hoja de ruta de evolución a microservicios y una perspectiva de .NET Aspire. No necesitas experiencia en .NET: basta con tener fundamentos en cualquier lenguaje de backend para empezar. Es adecuado para ingenieros en transición desde Java/Spring, Python o frontend, veteranos de .NET Framework que quieran modernizarse y estudiantes de informática; la comparación de sintaxis del capítulo 2 y el capítulo dedicado de mapeo conceptual del capítulo 32 ayudan a los desarrolladores de Spring Boot y otros stacks a transferir su experiencia existente, y lo mínimo indispensable de HTTP y SQL se cubre en el capítulo 4. El libro no enseña programación desde cero.

## Características del libro

**Primero, la línea de base de versión está fijada en .NET 8 LTS.** Todos los ejemplos se escriben sobre .NET 8 LTS (ASP.NET Core 8.0 / C# 12), por lo que el texto principal no queda obsoleto rápidamente con las nuevas versiones; los cambios de .NET 9/10 se presentan en columnas incrementales.

**Segundo, dos proyectos reales recorren el libro, y «ejecutable» es un compromiso de ingeniería, no un eslogan.** Las capacidades de autenticación residen en saas-identity-platform-aspnetcore, el proyecto integral full-stack reside en lab-management-system-aspnetcore, y ambos repositorios de ejemplo tienen etiquetas congeladas: clona y ejecuta.

**Tercero, enseñanza de selección guiada por tablas de decisión.** Middleware vs. filtros, EF Core vs. Dapper, cookie vs. JWT: cada compromiso clave incluye una tabla de decisión que te enseña qué opción elegir en cada escenario.

**Cuarto, cierre con el ciclo de producción completo.** El volumen 5 recorre datos de pruebas de carga, contenerización, CI/CD y simulacros de fallos, entregando un sistema real contenerizado, observable y reversible, además de una ruta de evolución hacia microservicios.

## Repositorios de ejemplo

| Repositorio | Descripción |
| :--- | :--- |
| [saas-identity-platform-aspnetcore](https://github.com/zcqiand/saas-identity-platform-aspnetcore) @ v0.3.33-20260928 | Plataforma de identidad SaaS multiinquilino y multiaplicación basada en ASP.NET Core 8.0 / .NET 8.0 / C# 12, que cubre multiinquilino, miembros y menús de roles, gestión de clientes OAuth/OIDC y protección de inicio de sesión |
| [lab-management-system-aspnetcore](https://github.com/zcqiand/lab-management-system-aspnetcore) @ v0.2.32-20260928 | Proyecto integral de sistema de gestión de laboratorios de ingeniería de construcción basado en ASP.NET Core 8.0 / .NET 8.0 / C# 12, que cubre módulos de negocio como autenticación, contratos, diccionarios de catálogo e informes resumidos |

> Los repositorios de ejemplo que acompañan al libro son proyectos independientes y ejecutables, con etiquetas congeladas, pruebas completas y CI: clona y ejecuta.

## Sobre los listados de código

Todos los listados de código del libro están recopilados en este directorio y corresponden a los bloques de título "代码清单 N-M" (Listado N-M) del manuscrito.

### Entorno de ejecución

```bash
# Requisito de entorno: .NET 8 SDK (los repositorios de ejemplo son proyectos de ASP.NET Core 8.0 / C# 12; los listados de este libro usan la misma versión)
dotnet --list-sdks
# Clona el repositorio de ejemplo, cambia a la etiqueta congelada, restaura las dependencias e inicia (tomando el sistema de gestión de laboratorios como ejemplo)
git clone https://github.com/zcqiand/lab-management-system-aspnetcore.git
cd lab-management-system-aspnetcore && git checkout v0.2.32-20260928
dotnet restore
dotnet run --project src
# Ejecutar un archivo de listado individual: la mayoría de los listados son extractos de código real de los repositorios de ejemplo, por lo que se recomienda devolverlos a su proyecto para ejecutarlos; los listados de consola independientes pueden verificarse en un proyecto nuevo
dotnet new console -o demo
# Reemplaza demo/Program.cs con el código del listado y ejecuta
dotnet run --project demo
# Ejecuta las pruebas incluidas en el proyecto
dotnet test
```

### Estructura de directorios

```
src/
├── 代码清单1-* … 代码清单42-*   # Capítulos 1-42, 189 archivos de listado en total (nombrados 「代码清单N-M_ 描述.扩展名」, es decir, ListingN-M_description.ext)
└── extracted_code_manifest.json   # Índice de todos los listados (title/lang/chapter_file/line/extracted_file/source)
```
