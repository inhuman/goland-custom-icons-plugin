# GoLand Custom Icons Plugin - Документация

Этот каталог содержит полную документацию по разработке плагина для GoLand, который позволяет назначать кастомные иконки для папок и файлов на уровне проекта.

## Структура документации

### [01-overview.md](./docs/01-overview.md)
**Обзор проекта**
- Цели и задачи
- Описание проблемы
- Функциональные и нефункциональные требования
- Технический стек
- Высокоуровневая архитектура
- Оценка времени разработки
- Риски и ограничения

**Для кого**: Все заинтересованные стороны, product owner, архитектор

---

### [02-technical-architecture.md](./docs/02-technical-architecture.md)
**Техническая архитектура**
- Детальная структура проекта
- Описание всех компонентов:
    - Services (IconConfigService, IconProviderService, IconCacheService, IconLibraryService)
    - Providers (CustomIconProvider)
    - Models (IconConfig, IconRule, IconMapping)
    - Utils (PathMatcher, IconLoader, SvgValidator)
- Модели данных с примерами кода
- Plugin.xml конфигурация
- Build configuration (Gradle)
- Диаграммы взаимодействия

**Для кого**: Разработчики, технические лиды

---

### [03-ui-components.md](./docs/03-ui-components.md)
**UI компоненты**
- Context Menu Actions (SetIconAction, RemoveIconAction)
- Icon Picker Dialog - диалог выбора иконок
- Icon Manager Tool Window - панель управления
- Add/Edit Rule Dialogs
- Settings Page
- UI Mockups и скриншоты
- UX Flow диаграммы

**Для кого**: UI/UX дизайнеры, фронтенд разработчики

---

### [04-icon-library.md](./docs/04-icon-library.md)
**Библиотека иконок**
- Структура библиотеки (40 для папок, 30 для файлов)
- Категории иконок:
    - Shapes (геометрические формы)
    - Semantic (семантические)
    - Go-specific (специфичные для Go)
    - Config files
- Спецификация SVG
- Dark mode поддержка
- Предустановленные наборы (Presets)
- Генерация цветовых вариантов
- Импорт/экспорт кастомных иконок
- Marketplace интеграция (будущее)

**Для кого**: Дизайнеры, разработчики UI

---

### [05-implementation-plan.md](./docs/05-implementation-plan.md)
**Детальный план реализации**
- Разбивка на 3 этапа (MVP, Extended, Advanced)
- Подневный план на 12 дней:
    - День 1: Инфраструктура
    - День 2: Icon Provider
    - День 3: Тестирование MVP
    - День 4: Диалог выбора иконок
    - День 5: Поиск и preview
    - День 6: Glob паттерны
    - День 7: Tool Window
    - День 8: Regex и Priority
    - День 9: Кастомные иконки
    - День 10: Presets
    - День 11: Settings
    - День 12: Финальное тестирование
- Checklist перед релизом
- Post-release roadmap (v1.1, v2.0)
- Риски и митигации
- Метрики успеха

**Для кого**: Project manager, разработчики, тимлид

---

### [06-testing-strategy.md](./docs/06-testing-strategy.md)
**Стратегия тестирования**
- Unit тесты (Models, Services, Utils)
- Integration тесты (Provider, Workflow)
- UI тесты (Dialogs, Actions)
- Performance тесты (Benchmarks)
- Manual test cases
- Тестирование совместимости (OS, IDE версии, темы)
- Test coverage цели (80%+)
- CI/CD integration (GitHub Actions)
- Bug tracking процесс
- Quality gates

**Для кого**: QA engineer, разработчики, тестировщики

---

## Quick Start для разработчиков

### 1. Прочитать в порядке:
1. `01-overview.md` - понять цели и требования
2. `02-technical-architecture.md` - изучить архитектуру
3. `05-implementation-plan.md` - понять порядок разработки

### 2. Начать разработку:
```bash
# Клонировать template
git clone https://github.com/JetBrains/intellij-platform-plugin-template

# Настроить build.gradle.kts согласно 02-technical-architecture.md

# Создать структуру пакетов
mkdir -p src/main/kotlin/com/cloudrunner/customicons/{services,providers,ui,models,utils}

# Создать plugin.xml

# Начать с День 1 задач из 05-implementation-plan.md
```

### 3. Следовать плану:
- Каждый день - соответствующие задачи из `05-implementation-plan.md`
- Писать тесты согласно `06-testing-strategy.md`
- Создавать UI согласно `03-ui-components.md`
- Добавлять иконки согласно `04-icon-library.md`

---

## FAQ

### Q: Сколько времени займет разработка?
**A**: 12-16 дней чистого времени:
- MVP: 2-3 дня
- Extended: 3-4 дня
- Advanced: 4-5 дней
- Testing & Polish: 3-4 дня

### Q: Какие требования к разработчику?
**A**:
- Kotlin (intermediate+)
- IntelliJ Platform SDK (базовые знания)
- Swing/UI (базовые знания)
- Git, Gradle

### Q: Можно ли разрабатывать в команде?
**A**: Да, можно распараллелить:
- Developer 1: Services & Provider
- Developer 2: UI Components
- Designer: Icon Library
- QA: Testing Strategy

### Q: Какие риски?
**A**: См. раздел "Риски и митигации" в `01-overview.md`
Основные:
- API limitations
- Performance с большим количеством правил
- Конфликты с другими плагинами

### Q: Когда можно начинать использовать?
**A**: MVP (День 3) уже будет базово рабочим

---

## Changelog

### 2024-12-05
- Создана полная документация
- 6 документов с детальным описанием
- Готов к началу разработки

---

## Контакты и feedback

Вопросы и предложения:
- GitHub Issues: [ссылка]
- Email: [email]
- Telegram: [handle]

---

## License

[License information]

---

**Статус**: ✅ Документация готова, можно начинать разработку

**Следующий шаг**: Начать с задач из Дня 1 в `05-implementation-plan.md`
