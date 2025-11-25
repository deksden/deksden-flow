---
file: '.memory-bank/tech/index.md'
description: 'tech/ - технологический стек, инструменты, стандарты, развертывание и деплой'
purpose: 'Изучить для понимания внешних зависимостей системы, используемых стандартов, и схемы деплоя'
version: '0.1.0'
date: '2025-11-20'
status: 'ACTIVE'
c4_level: 'documentation'
parent: '.memory-bank/index.md'
tags: [ documentation, deploy, tech, dependencies, infrastructure, tooling, standards ]
---

# 📜 Tech :: технологический стек, инструменты, развертывание и деплой

{{

Структура информации в папке:
├── tech/ # 🔧 Technical Stack Documentation
│ ├── infrastructure/ # ADR files for infrastructure
│ ├── dependencies/ # Dependency documentation
│ ├── tooling/ # Development tools
│ ├── standards/ # Technical standards
│ ├── deployment/ # Deployment processes
│ └── index.md # Tech index

Когда мы выделяем какой инфораструктурой пользуемся в проекте (хранилища, системы кеширования и тому подобное), то
описываем каждый элемент инфораструктуры в папке infrastructure/ в виде ADR, объясняя почему был сделан именно такой
выбор.Infrastructure мы используем как во время выполнения системы, так и при разработке.

Dependencies: это внешние пакеты, библиотеки, компоненты которые использует наш код. описываем в этой папке.

Tooling: Это инструмены, которые мы используем в разработке. Сюда не входят системы, которые мы используем в рантайме -
их надо указывать в infrastructure/

Standards: стандарты проекта - стиль кодирования, как пишем тесты и подобное. 

Deployment: описание системы развертывания проекта - как организован деплой, ci/cd, релизы, staging, git flow и подобное.

}}

