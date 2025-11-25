---
file: .memory-bank/index.md
description: 'Memory Bank — краткая навигация по документации AI-KOD (C4 + MBB)'
purpose: 'Быстрый вход: куда смотреть и зачем. Короткие аннотации ко всем ключевым разделам.'
version: 6.1.0
date: 2025-09-15
status: 'ACTIVE'
c4_level: 'L1'
implementation_files:
  - .memory-bank/docs/index.md
  - .memory-bank/docs/product.md
  - .memory-bank/docs/architecture.md
  - .memory-bank/onboarding.md
tags: [memory-bank, documentation, architecture, navigation, ai-kod, c4]
parent: null
related_files:
  - .memory-bank/mbb/index.md
  - .memory-bank/onboarding.md
history:
  - version: 6.1.0
    date: 2025-09-15
    changes: Optimized index with L1 System files, удалены legacy ссылки, добавлена C4 навигация
  - version: 6.1.0
    date: 2025-09-15
    changes: V6.0 MBB decomposition - 22 files >800 lines decomposed into 66 specialized modules
---

# 🧠 Memory Bank — краткая навигация

Документация системы структурирована по подходу C4, ведется по принципам MBB:
- атомарные дуо файлы,
- индексные файлы с аннотированными ссылками,
- единый источник правды,
- чёткая иерархия структурирования C4 (L1→L2→L3).

## 🚀 Быстрый старт
- [Onboarding](onboarding.md) — быстрый тур (15 минут); с чего начать и где что искать.
- [Memory Bank Bible (MBB)](mbb/index.md) — стандарты структуры и аннотаций; как писать и поддерживать документацию (MBB=Memory bank bible).

## L1 — Системный уровень
- [Product Overview](docs/product.md) — что это и для кого; читать для общего контекста.
- [System Architecture](docs/architecture.md) — контейнеры, технологии, data‑flow; читать для общей схемы.
- [Project Structure](docs/structure.md) — монорепо и раскладка директорий; читать для навигации по коду.
- [Container Interactions](docs/interactions.md) — коммуникации API/Orchestrator/Workers/Dashboard; читать для интеграций.
- [Glossary](docs/glossary.md) — термины (FQN, StageRef, события); читать, чтобы говорить на одном языке.
- [Testing Strategy](docs/tests-docs/strategy/index.md) — уровни тестов, покрытия и tooling; читать для QA и разработчиков.
- [Observability & Logging](docs/orchestrator/observability/index.md) — единый обзор логов, метрик, SSE и PriorityDiagnostics Service.
- [Logs Observability](docs/orchestrator/observability/logs.md) — единый слой провайдеров (event/pm2), метрики и мониторинг стриминга.
- [Priority Event Flow](docs/orchestrator/event-flow/handler-pipeline.md) — обработка JOB/STEP событий, lease guard и связывание с Navigation.

## L2 — Контейнеры
- [Orchestrator](docs/orchestrator/index.md) — V7 архитектура исполнения (event bus, navigation, visibility); читать для core‑логики.
  - Быстрые ссылки: [Architecture V7](docs/orchestrator/architecture-v7.md), [Event Bus](docs/orchestrator/event-bus/index.md), [Event Flow](docs/orchestrator/event-flow/index.md), [Domain Model](docs/orchestrator/domain/index.md), [Event System API](docs/orchestrator/event-system-api.md)
- [Server (API)](docs/api/index.md) — REST, DI, фабрики роутов; читать для внешнего интерфейса и интеграции.
  - Быстрая ссылка: [Logs API](docs/api/logs.md) — универсальный REST/SSE доступ к логам.
- [Worker](docs/worker/index.md) — чистое исполнение job’ов, heartbeat и observability; читать для работы с воркерами.
- [Clients](docs/clients/index.md) — интерфейсы для инженеров (CLI) и агентов (MCP stdio server).
  - CLI (`apps/cli`) — API-first инструмент запуска/мониторинга workflow; читать: [CLI](docs/clients/cli/index.md), [CLI Logs Streaming](docs/clients/cli/logs.md), [CLI Contract](docs/clients/cli/contract.md).
  - MCP Server (`apps/mcp-server`) — stdio Model Context Protocol для LLM агентов; читать: [MCP](docs/clients/mcp/index.md), [MCP Logs Streaming](docs/clients/mcp/logs.md), [MCP Contract](docs/clients/mcp/contract.md).
  - Практический синтаксис и параметры: [Workflow Guides — Syntax](guides/workflows/syntax.md).
- [Dashboard](docs/dashboard/index.md) — экраны, API и real‑time; читать для UI/мониторинга.
- [Shared Packages](docs/(packages)/index.md) — общие библиотеки (`@ai-kod/*`); читать для understanding reuse слоёв.
  - [@ai-kod/common](docs/(packages)/common/index.md) — типы, утилиты, файловый контекст.
  - [@ai-kod/workflow](docs/(packages)/workflow/index.md) — загрузка YAML, DSL, паттерны исполнения.
  - [@ai-kod/config](docs/(packages)/config/index.md) — env schema и facade конфигурации.
  - [@ai-kod/redis](docs/(packages)/redis/index.md) — единый Redis слой, heartbeat, queue helpers.
  - [@ai-kod/logger](docs/(packages)/logger/index.md) — унифицированный Winston + Redis Streams логгер.
  - [@ai-kod/errors](docs/(packages)/errors/index.md) — типизированная иерархия ошибок и recovery helpers.
  - [@ai-kod/events-api](docs/(packages)/events-api/index.md) — типобезопасная эмиссия и подписка событий.
  - [@ai-kod/agent-service](docs/(packages)/agent-service/index.md) — фасад управления агентами для runtime/CLI.
  - [@ai-kod/workers](docs/(packages)/workers/index.md) — утилиты и типы worker контейнера.
  - [@ai-kod/workflow-graph](docs/(packages)/workflow-graph/index.md) — генерация графа workflow и layout.
  - [@ai-kod/workflow-lint](docs/(packages)/workflow-lint/index.md) — набор правил и CLI для linting workflow.
  - [@ai-kod/workflow-validation](docs/(packages)/workflow-validation/index.md) — модульный движок проверки workflow.
  - [@ai-kod/command-registry](docs/(packages)/command-registry/index.md) — единый контракт команд для CLI/MCP.
  - [@ai-kod/api-client](docs/(packages)/api-client/index.md) · [api-client-react](docs/(packages)/api-client-react/index.md) — REST/SSE клиент и React hooks.

## 🧭 Пользовательская документация :: использование системы с точки зрения пользователей
- [Guides](guides/index.md) — пользовательские how-to и best practices для работы с платформой.

## 🗄️ Архив
- [Archive](archive/) — исторические версии и устаревшие разделы; читать для ретроспективы и миграций.

## 🎯 Навигация по ролям
- Разработчики: Architecture → Orchestrator → API
- QA: Testing Strategy → Validation → Error System
- DevOps: Structure → Interactions → Tech
- PM: Product → Epics → Architecture

**Memory Bank** обеспечивает быстрый и точный доступ к знаниям: краткие аннотации, единый источник правды и актуальные ссылки.
