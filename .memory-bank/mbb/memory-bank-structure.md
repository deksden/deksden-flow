# Memory Bank Structure

Структура мемори банка:

```
.memory-bank/
├── docs/                       # 📚 Документация о коде системы, структураирвана по С4 (L1. L2, L3)
│   ├── index.md                # Master documentation index
│   └── ... /          
├── mbb/                        # 📜 Memory Bank Bible: принципы, правила ведения мемори-банка
│   ├── index.md                # MBB index
│   ├── principles.md           # Core MBB principles
│   ├── frontmatter.md
│   └── cross-references.md
├── tech/                       # 🔧 Technical Stack Documentation
│   ├── infrastructure/         # ADR files for infrastructure
│   ├── dependencies/           # Dependency documentation
│   ├── tooling/                # Development tools
│   ├── standards/              # Technical standards
│   ├── deployment/             # Deployment processes
│   └── index.md                # Deployment index
├── testing/                    # Test Documentation
│   ├── strategy/               # Testing strategies
│   ├── unit/                   # Unit test documentation
│   ├── e2e/                    # E2E test documentation
│   ├── helpers/                # Test utilities
│   └── index.md                # Test index
├── guides/                     # Документация для пользователей системы (про её использование)
├── commands/                   # 💬 Custom Commands amd prompts for AI Agents (do not index)
├── flow/                       # 💬 Общая инфрмация о процессе разработки
└── archive/                    # 🗄️ Legacy & Historical Documentation (archived)
```

> **Обозначение скобок.** Каталоги, записанные в круглых скобках `(<name>)/`, используются для смысловых группировок
> (meta folders). Они помогают собирать несколько пакетов или подпроектов вместе, но **не** представляют самостоятельный
> контейнер или уровень C4. Такая запись даёт ближайшему индексу чёткий контекст и не ломает иерархию `parent/child` в
> других разделах.
