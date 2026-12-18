# Claude Code Plugin Collection

A plugin marketplace for [Claude Code](https://claude.ai/code) with specialized audit, validation and documentation skills. Each plugin is hosted in its own GitHub repository and listed in this marketplace.

## Install

```
/plugin marketplace add tx2z/claude-code-commands
/plugin install security-scan@claude-code-commands
```

Replace `security-scan` with any plugin name from the table below. Skills are invoked namespaced by plugin, for example `/security-scan:security-scan`. The `kb-generator` plugin gives `/kb-generator:init-kb` and `/kb-generator:update-kb`.

Each plugin can also be installed from its own repository; its README describes that route and a manual-copy install.

## Updating

```
/plugin marketplace update claude-code-commands
```

## Available Plugins

| Plugin | Description | Repository |
|--------|-------------|------------|
| `security-scan` | OWASP security vulnerability scanner | [claude-code-security-scan](https://github.com/tx2z/claude-code-security-scan) |
| `refactor-scan` | Identify refactoring opportunities and technical debt | [claude-code-refactor-scan](https://github.com/tx2z/claude-code-refactor-scan) |
| `performance-scan` | Detect performance issues and optimization opportunities | [claude-code-performance-scan](https://github.com/tx2z/claude-code-performance-scan) |
| `test-coverage-audit` | Audit test quality beyond line coverage | [claude-code-test-coverage-audit](https://github.com/tx2z/claude-code-test-coverage-audit) |
| `api-validator` | Validate APIs against REST/GraphQL best practices | [claude-code-api-validator](https://github.com/tx2z/claude-code-api-validator) |
| `release-notes` | Generate release notes in multiple formats | [claude-code-release-notes](https://github.com/tx2z/claude-code-release-notes) |
| `kb-generator` | Build and maintain a project knowledge base (`/kb-generator:init-kb`, `/kb-generator:update-kb`) | [claude-code-kb-generator](https://github.com/tx2z/claude-code-kb-generator) |

## Plugin Overview

### security-scan
Comprehensive OWASP security scanning with 11 specialized agents covering:
- OWASP Top 10 (Web)
- OWASP API Security Top 10
- Secret detection
- License compliance
- CVE vulnerability checking
- Docker security

**Modes:** `full`, `quick`, `api-only`, `web-only`, `secrets-only`, `category:A01-A10`, `category:API1-API10`

---

### refactor-scan
Identify refactoring opportunities with 6 agents:
- **REF01** - Code Complexity (cyclomatic, nesting, method length)
- **REF02** - Duplication (copy-paste, DRY violations)
- **REF03** - Design Patterns (factory, strategy, observer opportunities)
- **REF04** - Code Smells (Martin Fowler's catalog)
- **REF05** - Modernization (outdated patterns, upgrades)
- **REF06** - Architecture Debt (circular deps, god objects)

**Modes:** `full`, `quick`, `complexity`, `duplication`, `patterns`, `modernize`, `debt`, `extract`

---

### api-validator
Validate APIs against best practices with 7 agents:
- **API01** - REST Best Practices
- **API02** - GraphQL Best Practices
- **API03** - OpenAPI/Swagger Spec
- **API04** - API Security
- **API05** - API Performance
- **API06** - API Consistency
- **API07** - API Versioning

**Modes:** `full`, `rest`, `graphql`, `openapi`, `security`, `performance`, `versioning`, `consistency`

---

### test-coverage-audit
Audit test quality with 6 agents:
- **TEST01** - Coverage Gaps
- **TEST02** - Test Quality (AAA pattern, isolation)
- **TEST03** - Mutation Testing Analysis
- **TEST04** - Flaky Tests Detection
- **TEST05** - Test Performance
- **TEST06** - Test Organization

**Modes:** `full`, `gaps`, `quality`, `unit`, `integration`, `e2e`, `mutation`, `flaky`, `performance`

---

### performance-scan
Detect performance issues with 7 agents:
- **PERF01** - Algorithm Complexity
- **PERF02** - Memory Issues
- **PERF03** - Database Performance
- **PERF04** - Frontend Performance
- **PERF05** - Network Optimization
- **PERF06** - Async Operations
- **PERF07** - Build/Bundle Analysis

**Modes:** `full`, `quick`, `frontend`, `backend`, `database`, `memory`, `bundle`, `runtime`, `network`

---

### release-notes
Generate release notes in multiple formats with 5 agents:
- **REL01** - Technical Notes (GitHub releases, changelogs)
- **REL02** - Marketing Notes (App Store, user-friendly)
- **REL03** - Internal Notes (team communication)
- **REL04** - Security Notes (CVE disclosures)
- **REL05** - Changelog Maintenance

**Modes:** `technical`, `marketing`, `internal`, `security`, `full`

**Arguments:** `--from=<tag>`, `--to=<tag>`, `--version=<semver>`, `--date=<date>`

---

## Tech Stack Support

All plugins support multiple programming languages and frameworks:

- **TypeScript/JavaScript** - React, Node.js, Next.js, Express, Vue, Angular
- **Python** - Django, FastAPI, Flask
- **PHP** - Laravel, Symfony
- **.NET/C#** - ASP.NET Core, Entity Framework
- **Go** - Gin, Echo, Chi
- **Java** - Spring Boot
- **Rust**

## Contributing

Each plugin is maintained in its own repository. I take issues and pull requests in the specific plugin repository.

## License

All plugins are released under the MIT License.

## Author

Created by [tx2z](https://github.com/tx2z)
