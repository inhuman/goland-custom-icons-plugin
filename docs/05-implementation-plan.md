# План реализации по этапам

## Общая стратегия

Разработка плагина разбита на 3 основных этапа:
1. **MVP** - базовый функционал (2-3 дня)
2. **Extended** - расширенные возможности (3-4 дня)
3. **Advanced** - продвинутые фичи (4-5 дней)

После каждого этапа - тестирование и сбор обратной связи.

---

## ЭТАП 1: MVP (Minimum Viable Product)

**Цель**: Базовый рабочий плагин с минимальным функционалом

**Время**: 2-3 дня

### День 1: Инфраструктура и базовые сервисы

#### Задачи:

1. **Инициализация проекта** (1 час)
   - [ ] Создать Gradle проект с gradle-intellij-plugin
   - [ ] Настроить build.gradle.kts
   - [ ] Настроить plugin.xml
   - [ ] Создать структуру пакетов

2. **Модели данных** (1 час)
   - [ ] IconConfig.kt
   - [ ] IconRule.kt (только EXACT тип)
   - [ ] RuleType enum (только EXACT)
   - [ ] Сериализация/десериализация JSON

3. **IconConfigService** (2 часа)
   - [ ] Инициализация сервиса на уровне проекта
   - [ ] loadConfig() - чтение из .idea/custom-icons.json
   - [ ] saveConfig() - запись в файл
   - [ ] addRule() - добавление правила
   - [ ] removeRule() - удаление правила
   - [ ] getRules() - получение всех правил

4. **Базовая библиотека иконок** (2 часа)
   - [ ] Создать 5 SVG иконок для папок:
     - circle.svg
     - diamond.svg
     - square.svg
     - triangle.svg
     - hexagon.svg
   - [ ] Поместить в src/main/resources/icons/folders/
   - [ ] Протестировать загрузку через IntelliJ IconLoader

5. **Unit тесты** (1 час)
   - [ ] Тесты для IconConfigService
   - [ ] Тесты для сериализации IconConfig

**Deliverable**: Работающий сервис конфигурации с базовой библиотекой иконок

---

### День 2: Icon Provider и Context Menu

#### Задачи:

1. **CustomIconProvider** (3 часа)
   - [ ] Реализовать IconProvider interface
   - [ ] getIcon() метод
   - [ ] Логика поиска подходящего правила (exact match)
   - [ ] Получение относительного пути файла/папки
   - [ ] Загрузка иконки из ресурсов
   - [ ] Регистрация провайдера в plugin.xml

2. **IconCacheService** (1 час)
   - [ ] Простой in-memory кэш (ConcurrentHashMap)
   - [ ] get(), put(), clear() методы
   - [ ] Инвалидация при изменении конфига

3. **SetIconAction** (2 часа)
   - [ ] Context menu action "Set Custom Icon"
   - [ ] Получение выбранного элемента (PsiDirectory/PsiFile)
   - [ ] Показать простой диалог выбора из 5 иконок
   - [ ] Создание и сохранение IconRule
   - [ ] Обновление Project View

4. **RemoveIconAction** (1 час)
   - [ ] Context menu action "Remove Custom Icon"
   - [ ] Показывать только если иконка назначена
   - [ ] Удаление правила
   - [ ] Обновление UI

5. **Integration тесты** (1 час)
   - [ ] Тесты для CustomIconProvider
   - [ ] Тесты для кэширования

**Deliverable**: Работающий плагин с возможностью назначать и удалять иконки через context menu

---

### День 3: Тестирование MVP и багфиксы

#### Задачи:

1. **Тестирование на реальном проекте** (2 часа)
   - [ ] Установить плагин в dev instance GoLand
   - [ ] Протестировать на cloud-runner проекте
   - [ ] Назначить иконки для internal, api, cmd, pkg, tests
   - [ ] Проверить перезагрузку IDE (сохранение конфига)
   - [ ] Проверить производительность

2. **Исправление багов** (3 часа)
   - [ ] Исправить найденные проблемы
   - [ ] Улучшить обработку ошибок
   - [ ] Добавить логирование

3. **Документация MVP** (1 час)
   - [ ] README.md
   - [ ] Инструкция по установке
   - [ ] Примеры использования

**Deliverable**: Стабильный MVP готовый к использованию

---

## ЭТАП 2: Extended Features

**Цель**: Расширенный функционал для удобства использования

**Время**: 3-4 дня

### День 4: Диалог выбора иконок

#### Задачи:

1. **Расширение библиотеки иконок** (2 часа)
   - [ ] Добавить 15 семантических иконок:
     - api.svg, database.svg, config.svg, test.svg
     - docs.svg, internal.svg, pkg.svg, cmd.svg
     - lib.svg, utils.svg, services.svg, middleware.svg
     - models.svg, controllers.svg, routes.svg
   - [ ] Добавить 5 файловых иконок:
     - go-file.svg, go-test.svg, go-mock.svg
     - yaml.svg, json.svg

2. **IconLibraryService** (1 час)
   - [ ] Метод getAvailableIcons()
   - [ ] IconInfo data class
   - [ ] Категоризация иконок

3. **IconPickerDialog - основа** (3 часа)
   - [ ] DialogWrapper наследование
   - [ ] Layout с GridLayout для иконок
   - [ ] Отображение иконок в grid
   - [ ] Выбор иконки кликом
   - [ ] OK/Cancel кнопки

4. **IconListCellRenderer** (1 час)
   - [ ] Custom renderer для отображения иконок
   - [ ] Иконка + название
   - [ ] Highlighting при выборе

**Deliverable**: Красивый диалог выбора иконок с 25+ вариантами

---

### День 5: Поиск и preview в диалоге

#### Задачи:

1. **Поиск в диалоге** (2 часа)
   - [ ] JBTextField для поиска
   - [ ] Фильтрация по имени иконки
   - [ ] Real-time обновление списка

2. **Preview панель** (2 часа)
   - [ ] Правая панель для preview
   - [ ] Показ выбранной иконки в большом размере
   - [ ] Отображение имени и категории
   - [ ] Дополнительная информация

3. **Улучшения UX** (2 часа)
   - [ ] Keyboard navigation (стрелки, Enter)
   - [ ] Double-click для выбора
   - [ ] Запоминание последнего выбора
   - [ ] Разделение по категориям (tabs?)

4. **Интеграция в SetIconAction** (1 час)
   - [ ] Заменить простой диалог на IconPickerDialog
   - [ ] Тестирование

**Deliverable**: Полнофункциональный диалог выбора иконок

---

### День 6: Поддержка glob паттернов

#### Задачи:

1. **Расширение RuleType** (1 час)
   - [ ] Добавить GLOB тип
   - [ ] Обновить IconRule model

2. **PathMatcher utility** (2 часа)
   - [ ] matchesGlob() метод
   - [ ] Использование FileSystems.getDefault().getPathMatcher()
   - [ ] Unit тесты для паттернов:
     - *_test.go
     - mock_*.go
     - *.yaml

3. **Обновление CustomIconProvider** (1 час)
   - [ ] Поддержка glob matching
   - [ ] Приоритеты (exact > glob)

4. **UI для добавления glob правил** (2 часа)
   - [ ] Добавить опцию "Advanced Rule" в context menu
   - [ ] Простой диалог для ввода паттерна
   - [ ] Выбор типа (Exact / Glob)
   - [ ] Валидация паттерна

5. **Тестирование** (1 час)
   - [ ] Тесты для glob matching
   - [ ] Интеграционные тесты

**Deliverable**: Поддержка glob паттернов для файлов (*_test.go и т.д.)

---

### День 7: Icon Manager Tool Window

#### Задачи:

1. **IconManagerToolWindow основа** (2 часа)
   - [ ] ToolWindowFactory
   - [ ] JBTable для отображения правил
   - [ ] IconRulesTableModel
   - [ ] Колонки: Pattern, Type, Icon, Priority, Target

2. **CRUD операции** (3 часа)
   - [ ] Add Rule кнопка → диалог
   - [ ] Edit Rule кнопка
   - [ ] Delete Rule кнопка
   - [ ] Refresh кнопка

3. **AddRuleDialog** (2 часа)
   - [ ] Форма с полями:
     - Pattern (text field)
     - Type (combo box)
     - Icon (кнопка выбора)
     - Priority (spinner)
     - Target (Directory/File)
   - [ ] Валидация
   - [ ] Интеграция с IconPickerDialog

4. **Регистрация в plugin.xml** (0.5 часа)
   - [ ] Добавить toolWindow extension
   - [ ] Иконка для tool window

**Deliverable**: Tool Window для управления всеми правилами проекта

---

## ЭТАП 3: Advanced Features

**Цель**: Продвинутые возможности и полировка

**Время**: 4-5 дней

### День 8: Regex поддержка и Priority система

#### Задачи:

1. **Regex поддержка** (2 часа)
   - [ ] Добавить REGEX тип в RuleType
   - [ ] matchesRegex() в PathMatcher
   - [ ] Валидация regex паттернов
   - [ ] UI для добавления regex правил

2. **PATH тип** (1 час)
   - [ ] Добавить PATH тип
   - [ ] Matching по полному пути от корня
   - [ ] Примеры: /internal/*, /cmd/server/*

3. **Priority система** (2 часа)
   - [ ] Сортировка правил по priority
   - [ ] Логика выбора при нескольких совпадениях
   - [ ] UI для изменения priority
   - [ ] Drag & drop для изменения порядка в таблице

4. **Оптимизация поиска** (2 часа)
   - [ ] Индексирование правил
   - [ ] Кэширование результатов matching
   - [ ] Benchmark тесты

**Deliverable**: Полная поддержка всех типов правил с приоритетами

---

### День 9: Кастомные иконки

#### Задачи:

1. **Upload custom SVG** (3 часа)
   - [ ] IconUploadDialog
   - [ ] File chooser для SVG
   - [ ] Preview загруженной иконки
   - [ ] SVG валидация (SvgValidator)
   - [ ] Сохранение в customIcons секцию конфига

2. **Хранение кастомных иконок** (2 часа)
   - [ ] Base64 encoding SVG
   - [ ] Сохранение в JSON config
   - [ ] Загрузка из config
   - [ ] Управление кастомными иконками

3. **UI для управления кастомными иконками** (2 часа)
   - [ ] Секция "Custom Icons" в Tool Window
   - [ ] Список загруженных иконок
   - [ ] Delete кнопка
   - [ ] Rename кнопка

**Deliverable**: Возможность загружать и использовать свои SVG иконки

---

### День 10: Presets и экспорт/импорт

#### Задачи:

1. **Presets система** (3 часа)
   - [ ] 4 предустановленных набора:
     - Minimal Shapes
     - Semantic Icons
     - Color Coded
     - Classic Material
   - [ ] UI для выбора preset
   - [ ] Применение preset к проекту
   - [ ] "Reset to preset" функция

2. **Экспорт конфигурации** (2 часа)
   - [ ] Export to JSON file
   - [ ] Включая кастомные иконки
   - [ ] Метаданные (name, author, description)

3. **Импорт конфигурации** (2 часа)
   - [ ] Import from JSON file
   - [ ] Валидация импортируемого файла
   - [ ] Опции импорта:
     - Replace all
     - Merge
     - Add only missing

**Deliverable**: Система presets и возможность делиться конфигурациями

---

### День 11: Settings и полировка

#### Задачи:

1. **Settings page** (2 часа)
   - [ ] CustomIconsSettingsConfigurable
   - [ ] Enable/Disable checkbox
   - [ ] Ссылки на Tool Window
   - [ ] About информация

2. **Улучшения производительности** (2 часа)
   - [ ] Профилирование
   - [ ] Оптимизация кэша
   - [ ] Lazy loading иконок
   - [ ] Batch updates UI

3. **Error handling** (1 час)
   - [ ] Graceful degradation при ошибках
   - [ ] Уведомления пользователя
   - [ ] Логирование в IDE log

4. **Notifications** (1 час)
   - [ ] "Icon set applied" notification
   - [ ] "Rule added" notification
   - [ ] Error notifications

**Deliverable**: Полностью настраиваемый и отполированный плагин

---

### День 12: Тестирование и документация

#### Задачи:

1. **Comprehensive testing** (3 часа)
   - [ ] E2E тесты всех фич
   - [ ] Тестирование на разных проектах
   - [ ] Тестирование производительности
   - [ ] Тестирование на разных темах IDE

2. **Исправление багов** (3 часа)
   - [ ] Баг-фикс найденных проблем
   - [ ] Code review
   - [ ] Рефакторинг

3. **Документация** (2 часа)
   - [ ] README.md с примерами
   - [ ] CHANGELOG.md
   - [ ] User Guide
   - [ ] Developer Guide (для contributors)

**Deliverable**: Стабильная версия 1.0.0 готовая к релизу

---

## Checklist перед релизом

### Функциональность
- [ ] Назначение иконок через context menu
- [ ] Удаление иконок
- [ ] Поддержка Exact/Glob/Regex/Path правил
- [ ] Priority система
- [ ] Tool Window с CRUD операциями
- [ ] Диалог выбора иконок с поиском и preview
- [ ] Загрузка кастомных SVG
- [ ] Presets
- [ ] Экспорт/импорт конфигурации
- [ ] Settings page

### Качество
- [ ] Все unit тесты проходят
- [ ] Интеграционные тесты проходят
- [ ] Нет memory leaks
- [ ] Производительность приемлемая (< 100ms на getIcon())
- [ ] Работает на разных темах IDE (Light/Dark/High Contrast)
- [ ] Нет конфликтов с другими плагинами

### Документация
- [ ] README.md
- [ ] Скриншоты
- [ ] Video демонстрация
- [ ] Changelog
- [ ] License

### Публикация
- [ ] Версия в plugin.xml
- [ ] Описание для JetBrains Marketplace
- [ ] Категории и теги
- [ ] Скриншоты для marketplace
- [ ] Build плагина (.jar)

---

## Post-Release план

### Версия 1.1 (через 1-2 месяца)
- [ ] Marketplace для icon sets
- [ ] Drag & drop иконок из файлового менеджера
- [ ] Анимированные иконки (опционально)
- [ ] Темы иконок (light/dark автопереключение)
- [ ] Shortcuts для быстрого назначения иконок
- [ ] Поддержка других JetBrains IDE (не только GoLand)

### Версия 2.0 (через 6 месяцев)
- [ ] Cloud sync конфигураций
- [ ] Team sharing через VCS
- [ ] AI-powered icon suggestions
- [ ] Иконки на основе содержимого файла/папки
- [ ] Integration с git (показ статуса в иконке)

---

## Риски и митигации

| Риск | Вероятность | Влияние | Митигация |
|------|-------------|---------|-----------|
| IconProvider API limitations | Средняя | Высокое | Прототип на ранней стадии, изучение API |
| Производительность с большим количеством правил | Средняя | Среднее | Кэширование, индексация, оптимизация |
| Конфликты с другими плагинами иконок | Низкая | Среднее | Система приоритетов, возможность отключения |
| SVG rendering проблемы | Средняя | Низкое | Fallback на PNG, валидация SVG |
| Сложность UI | Низкая | Низкое | Итеративный дизайн, user feedback |

---

## Метрики успеха

### Технические метрики
- Время загрузки иконки: < 10ms
- Размер кэша: < 50MB
- Время открытия Project View: без заметной задержки
- Memory footprint: < 20MB

### Пользовательские метрики
- Установки в первый месяц: 100+
- Рейтинг в Marketplace: 4.0+
- Issues на GitHub: < 10 открытых
- Положительные отзывы: 80%+

---

## Следующий документ

См. `06-testing-strategy.md` для детальной стратегии тестирования
