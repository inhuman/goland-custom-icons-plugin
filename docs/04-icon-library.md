# Библиотека иконок

## Обзор

Встроенная библиотека иконок предоставляет набор готовых SVG иконок для типичных Go проектов. Иконки организованы по категориям и оптимизированы для использования в IDE.

## Структура библиотеки

```
src/main/resources/icons/
├── folders/              # Иконки для папок (40 шт)
│   ├── shapes/          # Геометрические формы (10 шт)
│   ├── semantic/        # Семантические иконки (20 шт)
│   └── colors/          # Цветные варианты (10 шт)
└── files/               # Иконки для файлов (30 шт)
    ├── go/             # Go специфичные (15 шт)
    ├── config/         # Конфигурационные файлы (10 шт)
    └── misc/           # Разное (5 шт)
```

## Категории иконок

### 1. Folder Icons - Shapes (Геометрические формы)

Простые геометрические формы разных цветов для быстрой визуальной идентификации.

| Имя | Описание | SVG файл | Использование |
|-----|----------|----------|---------------|
| circle | Круг | circle.svg | Общего назначения |
| diamond | Ромб | diamond.svg | Важные папки |
| square | Квадрат | square.svg | Стандартные папки |
| triangle | Треугольник | triangle.svg | Служебные папки |
| hexagon | Шестиугольник | hexagon.svg | Модульные папки |
| star | Звезда | star.svg | Избранные папки |
| pentagon | Пятиугольник | pentagon.svg | Специальные папки |
| octagon | Восьмиугольник | octagon.svg | Конфигурационные |
| cross | Крест | cross.svg | Тестовые папки |
| heart | Сердце | heart.svg | Core функционал |

**Цветовые варианты**: Каждая форма доступна в 5 цветах:
- Blue (#4A90E2)
- Green (#7ED321)
- Orange (#F5A623)
- Red (#D0021B)
- Purple (#BD10E0)

### 2. Folder Icons - Semantic (Семантические)

Иконки с конкретным значением для типичных структур Go проектов.

| Имя | Описание | SVG файл | Типичное использование |
|-----|----------|----------|------------------------|
| api | API символ | api.svg | api/, handlers/ |
| database | База данных | database.svg | db/, models/, repository/ |
| config | Конфигурация | config.svg | config/, configs/ |
| test | Тестирование | test.svg | tests/, test/ |
| docs | Документация | docs.svg | docs/, documentation/ |
| internal | Закрытый замок | internal.svg | internal/ |
| pkg | Пакет/коробка | pkg.svg | pkg/ |
| cmd | Терминал | cmd.svg | cmd/ |
| lib | Библиотека | lib.svg | lib/, libs/ |
| utils | Утилиты | utils.svg | utils/, helpers/ |
| services | Сервисы | services.svg | services/, service/ |
| middleware | Middleware | middleware.svg | middleware/ |
| models | Модели данных | models.svg | models/ |
| controllers | Контроллеры | controllers.svg | controllers/ |
| routes | Маршруты | routes.svg | routes/, router/ |
| migrations | Миграции БД | migrations.svg | migrations/ |
| scripts | Скрипты | scripts.svg | scripts/ |
| assets | Ресурсы | assets.svg | assets/, static/ |
| vendor | Vendor | vendor.svg | vendor/ |
| build | Сборка | build.svg | build/, dist/ |

### 3. File Icons - Go specific

Иконки для различных типов Go файлов.

| Имя | Описание | SVG файл | Паттерн |
|-----|----------|----------|---------|
| go-file | Go файл | go-file.svg | *.go |
| go-test | Go тест | go-test.svg | *_test.go |
| go-mock | Go мок | go-mock.svg | *_mock.go, mock_*.go |
| go-interface | Интерфейс | go-interface.svg | *_interface.go |
| go-impl | Реализация | go-impl.svg | *_impl.go |
| go-main | Main файл | go-main.svg | main.go |
| go-generated | Сгенерированный | go-generated.svg | *.pb.go, *_gen.go |
| go-proto | Protobuf | go-proto.svg | *.proto |
| go-mod | Go module | go-mod.svg | go.mod |
| go-sum | Go sum | go-sum.svg | go.sum |
| go-work | Go workspace | go-work.svg | go.work |

### 4. File Icons - Config files

Иконки для конфигурационных файлов.

| Имя | Описание | SVG файл | Паттерн |
|-----|----------|----------|---------|
| yaml | YAML файл | yaml.svg | *.yaml, *.yml |
| json | JSON файл | json.svg | *.json |
| toml | TOML файл | toml.svg | *.toml |
| env | ENV файл | env.svg | .env*, *.env |
| dockerfile | Dockerfile | dockerfile.svg | Dockerfile* |
| docker-compose | Docker Compose | docker-compose.svg | docker-compose* |
| makefile | Makefile | makefile.svg | Makefile, *.mk |
| shell | Shell script | shell.svg | *.sh |
| sql | SQL файл | sql.svg | *.sql |
| markdown | Markdown | markdown.svg | *.md |

### 5. File Icons - Misc

Различные иконки.

| Имя | Описание | SVG файл |
|-----|----------|----------|
| readme | README файл | readme.svg |
| license | LICENSE файл | license.svg |
| gitignore | .gitignore | gitignore.svg |
| changelog | CHANGELOG | changelog.svg |
| certificate | Сертификат | certificate.svg |

## Спецификация SVG иконок

### Требования к SVG файлам

```xml
<!-- Пример: circle.svg -->
<svg xmlns="http://www.w3.org/2000/svg"
     viewBox="0 0 16 16"
     width="16"
     height="16">
  <circle cx="8" cy="8" r="6" fill="#4A90E2" stroke="#FFFFFF" stroke-width="1"/>
</svg>
```

**Обязательные требования:**
- Размер viewBox: `0 0 16 16` (16x16 пикселей)
- Без внешних зависимостей
- Оптимизированный SVG (минимальный размер)
- Поддержка dark mode через CSS переменные (опционально)

### Dark Mode поддержка

```xml
<!-- Пример с поддержкой dark mode -->
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 16 16">
  <style>
    .icon-fill { fill: #4A90E2; }
    .icon-stroke { stroke: #FFFFFF; }

    @media (prefers-color-scheme: dark) {
      .icon-fill { fill: #64B5F6; }
      .icon-stroke { stroke: #1E1E1E; }
    }
  </style>
  <circle cx="8" cy="8" r="6" class="icon-fill" stroke-width="1" class="icon-stroke"/>
</svg>
```

## Предустановленные наборы (Presets)

Готовые наборы правил для быстрой настройки.

### Preset 1: Minimal Shapes

Минималистичный набор с геометрическими формами.

```json
{
  "name": "Minimal Shapes",
  "description": "Простые геометрические формы разных цветов",
  "rules": [
    { "pattern": "internal", "icon": "circle-blue.svg" },
    { "pattern": "api", "icon": "diamond-green.svg" },
    { "pattern": "cmd", "icon": "square-orange.svg" },
    { "pattern": "pkg", "icon": "hexagon-purple.svg" },
    { "pattern": "tests", "icon": "triangle-red.svg" }
  ]
}
```

### Preset 2: Semantic Icons

Семантические иконки с явным значением.

```json
{
  "name": "Semantic Icons",
  "description": "Иконки с явным смыслом для стандартных Go структур",
  "rules": [
    { "pattern": "internal", "icon": "internal.svg" },
    { "pattern": "api", "icon": "api.svg" },
    { "pattern": "cmd", "icon": "cmd.svg" },
    { "pattern": "pkg", "icon": "pkg.svg" },
    { "pattern": "models", "icon": "models.svg" },
    { "pattern": "services", "icon": "services.svg" },
    { "pattern": "config", "icon": "config.svg" },
    { "pattern": "tests", "icon": "test.svg" },
    { "pattern": "*_test.go", "icon": "go-test.svg", "isDirectory": false },
    { "pattern": "*_mock.go", "icon": "go-mock.svg", "isDirectory": false }
  ]
}
```

### Preset 3: Color Coded

Цветовое кодирование по типу функционала.

```json
{
  "name": "Color Coded",
  "description": "Цветовое кодирование: синий=core, зеленый=API, оранжевый=tools, красный=tests",
  "rules": [
    { "pattern": "internal", "icon": "circle-blue.svg" },
    { "pattern": "pkg", "icon": "circle-blue.svg" },
    { "pattern": "api", "icon": "diamond-green.svg" },
    { "pattern": "handlers", "icon": "diamond-green.svg" },
    { "pattern": "cmd", "icon": "square-orange.svg" },
    { "pattern": "scripts", "icon": "square-orange.svg" },
    { "pattern": "tests", "icon": "triangle-red.svg" },
    { "pattern": "test", "icon": "triangle-red.svg" }
  ]
}
```

### Preset 4: Classic Material

В стиле Material Design.

```json
{
  "name": "Classic Material",
  "description": "Стиль Material Design с иконками из Material Icons",
  "rules": [
    { "pattern": "internal", "icon": "material-folder-lock.svg" },
    { "pattern": "api", "icon": "material-api.svg" },
    { "pattern": "cmd", "icon": "material-terminal.svg" },
    { "pattern": "config", "icon": "material-settings.svg" },
    { "pattern": "models", "icon": "material-database.svg" }
  ]
}
```

## Генерация иконок

### Script для генерации вариантов цветов

```kotlin
// GenerateColorVariants.kt
object IconGenerator {
    private val colors = mapOf(
        "blue" to "#4A90E2",
        "green" to "#7ED321",
        "orange" to "#F5A623",
        "red" to "#D0021B",
        "purple" to "#BD10E0"
    )

    private val shapes = listOf(
        "circle", "diamond", "square", "triangle",
        "hexagon", "star", "pentagon", "octagon"
    )

    fun generateColorVariants(outputDir: Path) {
        shapes.forEach { shape ->
            colors.forEach { (colorName, colorHex) ->
                val svg = generateShapeSvg(shape, colorHex)
                val fileName = "${shape}-${colorName}.svg"
                Files.writeString(outputDir.resolve(fileName), svg)
            }
        }
    }

    private fun generateShapeSvg(shape: String, color: String): String {
        val path = when (shape) {
            "circle" -> """<circle cx="8" cy="8" r="6"/>"""
            "diamond" -> """<path d="M8 2 L14 8 L8 14 L2 8 Z"/>"""
            "square" -> """<rect x="3" y="3" width="10" height="10"/>"""
            "triangle" -> """<path d="M8 2 L14 14 L2 14 Z"/>"""
            "hexagon" -> """<path d="M8 2 L13 5 L13 11 L8 14 L3 11 L3 5 Z"/>"""
            "star" -> """<path d="M8 2 L10 6 L14 7 L11 10 L12 14 L8 12 L4 14 L5 10 L2 7 L6 6 Z"/>"""
            else -> ""
        }

        return """
            <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 16 16" width="16" height="16">
              <style>
                .shape { fill: $color; stroke: #FFFFFF; stroke-width: 1; }
              </style>
              $path
            </svg>
        """.trimIndent()
    }
}
```

## Импорт кастомных иконок

### Поддерживаемые форматы

1. **SVG** (рекомендуется)
   - Любой валидный SVG файл
   - Автоматическое масштабирование до 16x16

2. **PNG** (fallback)
   - Размеры: 16x16, 32x32, 64x64
   - Автоматическая генерация @2x версий

### Валидация SVG

```kotlin
object SvgValidator {
    fun validate(svgContent: String): ValidationResult {
        val issues = mutableListOf<String>()

        // Проверка размера
        if (svgContent.length > 50_000) {
            issues.add("SVG file too large (>50KB)")
        }

        // Проверка на внешние зависимости
        if (svgContent.contains("xlink:href") ||
            svgContent.contains("<use")) {
            issues.add("External references not allowed")
        }

        // Проверка на скрипты
        if (svgContent.contains("<script")) {
            issues.add("Scripts not allowed in SVG")
        }

        // Проверка viewBox
        if (!svgContent.contains("viewBox")) {
            issues.add("viewBox attribute is required")
        }

        return if (issues.isEmpty()) {
            ValidationResult.Success
        } else {
            ValidationResult.Failure(issues)
        }
    }
}
```

## Экспорт/Импорт наборов

### Формат экспорта

```json
{
  "name": "My Custom Icon Set",
  "version": "1.0",
  "author": "username",
  "description": "Description of the icon set",
  "rules": [
    {
      "pattern": "internal",
      "type": "EXACT",
      "icon": "custom-lock.svg",
      "priority": 100,
      "isDirectory": true
    }
  ],
  "icons": {
    "custom-lock.svg": "data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53..."
  }
}
```

### Импорт набора

```kotlin
class IconSetImporter(private val project: Project) {

    fun importFromFile(file: File): ImportResult {
        val json = file.readText()
        val iconSet = Json.decodeFromString<IconSet>(json)

        // Валидация
        val validation = validateIconSet(iconSet)
        if (!validation.isValid) {
            return ImportResult.Failure(validation.errors)
        }

        // Импорт иконок
        iconSet.icons.forEach { (name, base64Data) ->
            saveCustomIcon(name, base64Data)
        }

        // Импорт правил
        val configService = project.getService(IconConfigService::class.java)
        iconSet.rules.forEach { rule ->
            configService.addRule(rule)
        }

        return ImportResult.Success(iconSet.rules.size)
    }
}
```

## Marketplace интеграция (будущее)

Возможность публиковать и скачивать наборы иконок из общего репозитория.

### Icon Set Repository API

```
GET  /api/v1/icon-sets              # Список наборов
GET  /api/v1/icon-sets/{id}         # Детали набора
POST /api/v1/icon-sets              # Загрузить набор
GET  /api/v1/icon-sets/{id}/download # Скачать набор
```

### UI для Marketplace

- Браузер наборов с preview
- Рейтинги и отзывы
- Поиск и фильтрация
- One-click install

## Следующий документ

См. `05-implementation-plan.md` для детального плана реализации по этапам
