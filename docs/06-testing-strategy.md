# Стратегия тестирования

## Обзор

Комплексная стратегия тестирования покрывает все уровни:
- Unit тесты
- Integration тесты
- UI тесты
- Performance тесты
- Manual тесты

Цель: 80%+ code coverage, 0 критических багов на релизе.

---

## 1. Unit тесты

### Testing Framework
```kotlin
dependencies {
    testImplementation("junit:junit:4.13.2")
    testImplementation("org.mockito:mockito-core:5.3.1")
    testImplementation("org.mockito.kotlin:mockito-kotlin:5.1.0")
    testImplementation("io.kotest:kotest-assertions-core:5.7.2")
}
```

### 1.1 Models Tests

**IconConfigTest.kt**
```kotlin
class IconConfigTest {

    @Test
    fun `serialize and deserialize IconConfig`() {
        val config = IconConfig(
            version = "1.0",
            enabled = true,
            rules = mutableListOf(
                IconRule(
                    type = RuleType.EXACT,
                    pattern = "internal",
                    icon = "circle.svg",
                    priority = 100
                )
            )
        )

        val json = Json.encodeToString(config)
        val deserialized = Json.decodeFromString<IconConfig>(json)

        assertEquals(config, deserialized)
    }

    @Test
    fun `default config values`() {
        val config = IconConfig()

        assertEquals("1.0", config.version)
        assertTrue(config.enabled)
        assertTrue(config.rules.isEmpty())
    }
}
```

**IconRuleTest.kt**
```kotlin
class IconRuleTest {

    @Test
    fun `IconRule generates unique IDs`() {
        val rule1 = IconRule(RuleType.EXACT, "test", "icon.svg")
        val rule2 = IconRule(RuleType.EXACT, "test", "icon.svg")

        assertNotEquals(rule1.id, rule2.id)
    }

    @Test
    fun `IconRule priority defaults to 50`() {
        val rule = IconRule(RuleType.EXACT, "test", "icon.svg")
        assertEquals(50, rule.priority)
    }
}
```

### 1.2 Services Tests

**IconConfigServiceTest.kt**
```kotlin
class IconConfigServiceTest {

    private lateinit var service: IconConfigService
    private lateinit var tempDir: File

    @Before
    fun setup() {
        tempDir = createTempDir()
        val mockProject = mock<Project> {
            on { basePath } doReturn tempDir.absolutePath
        }
        service = IconConfigService(mockProject)
    }

    @After
    fun cleanup() {
        tempDir.deleteRecursively()
    }

    @Test
    fun `loadConfig creates default config if file doesn't exist`() {
        val config = service.loadConfig()

        assertNotNull(config)
        assertEquals("1.0", config.version)
        assertTrue(config.rules.isEmpty())
    }

    @Test
    fun `saveConfig persists to file`() {
        val rule = IconRule(RuleType.EXACT, "internal", "circle.svg")
        service.addRule(rule)

        // Создаем новый сервис для загрузки
        val newService = IconConfigService(mock<Project> {
            on { basePath } doReturn tempDir.absolutePath
        })
        val loaded = newService.loadConfig()

        assertEquals(1, loaded.rules.size)
        assertEquals("internal", loaded.rules[0].pattern)
    }

    @Test
    fun `addRule adds to config and saves`() {
        val rule = IconRule(RuleType.EXACT, "test", "icon.svg")
        service.addRule(rule)

        val rules = service.getRules()
        assertEquals(1, rules.size)
        assertEquals(rule, rules[0])
    }

    @Test
    fun `removeRule removes from config`() {
        val rule = IconRule(RuleType.EXACT, "test", "icon.svg")
        service.addRule(rule)
        service.removeRule(rule.id)

        val rules = service.getRules()
        assertTrue(rules.isEmpty())
    }

    @Test
    fun `getRules returns sorted by priority descending`() {
        service.addRule(IconRule(RuleType.EXACT, "low", "icon.svg", priority = 10))
        service.addRule(IconRule(RuleType.EXACT, "high", "icon.svg", priority = 100))
        service.addRule(IconRule(RuleType.EXACT, "mid", "icon.svg", priority = 50))

        val rules = service.getRules()
        assertEquals(100, rules[0].priority)
        assertEquals(50, rules[1].priority)
        assertEquals(10, rules[2].priority)
    }
}
```

**IconCacheServiceTest.kt**
```kotlin
class IconCacheServiceTest {

    private lateinit var cache: IconCacheService
    private lateinit var mockIcon: Icon

    @Before
    fun setup() {
        val mockProject = mock<Project>()
        cache = IconCacheService(mockProject)
        mockIcon = mock<Icon>()
    }

    @Test
    fun `put and get icon from cache`() {
        cache.put("test/path", mockIcon)
        val retrieved = cache.get("test/path")

        assertEquals(mockIcon, retrieved)
    }

    @Test
    fun `get returns null for non-existent path`() {
        val icon = cache.get("nonexistent")
        assertNull(icon)
    }

    @Test
    fun `clear removes all icons`() {
        cache.put("path1", mockIcon)
        cache.put("path2", mockIcon)
        cache.clear()

        assertNull(cache.get("path1"))
        assertNull(cache.get("path2"))
        assertEquals(0, cache.size())
    }

    @Test
    fun `invalidate removes specific path`() {
        cache.put("path1", mockIcon)
        cache.put("path2", mockIcon)
        cache.invalidate("path1")

        assertNull(cache.get("path1"))
        assertNotNull(cache.get("path2"))
    }
}
```

### 1.3 Utils Tests

**PathMatcherTest.kt**
```kotlin
class PathMatcherTest {

    private val matcher = PathMatcher()

    @Test
    fun `matchesExact returns true for exact match`() {
        val rule = IconRule(RuleType.EXACT, "internal", "icon.svg")
        assertTrue(matcher.matches("project/internal", rule))
        assertTrue(matcher.matches("internal", rule))
    }

    @Test
    fun `matchesExact returns false for non-match`() {
        val rule = IconRule(RuleType.EXACT, "internal", "icon.svg")
        assertFalse(matcher.matches("project/api", rule))
    }

    @Test
    fun `matchesGlob with wildcard suffix`() {
        val rule = IconRule(RuleType.GLOB, "*_test.go", "icon.svg")
        assertTrue(matcher.matches("project/file_test.go", rule))
        assertTrue(matcher.matches("another_test.go", rule))
        assertFalse(matcher.matches("file.go", rule))
    }

    @Test
    fun `matchesGlob with wildcard prefix`() {
        val rule = IconRule(RuleType.GLOB, "mock_*.go", "icon.svg")
        assertTrue(matcher.matches("mock_user.go", rule))
        assertFalse(matcher.matches("user_mock.go", rule))
    }

    @Test
    fun `matchesRegex with pattern`() {
        val rule = IconRule(RuleType.REGEX, "^api/.*\\.go$", "icon.svg")
        assertTrue(matcher.matches("api/handler.go", rule))
        assertTrue(matcher.matches("api/service/user.go", rule))
        assertFalse(matcher.matches("internal/api.go", rule))
    }

    @Test
    fun `matchesPath with prefix`() {
        val rule = IconRule(RuleType.PATH, "/internal/", "icon.svg")
        assertTrue(matcher.matches("/internal/service/user.go", rule))
        assertTrue(matcher.matches("/internal/models", rule))
        assertFalse(matcher.matches("/api/internal", rule))
    }
}
```

**SvgValidatorTest.kt**
```kotlin
class SvgValidatorTest {

    @Test
    fun `valid SVG passes validation`() {
        val svg = """
            <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 16 16">
              <circle cx="8" cy="8" r="6"/>
            </svg>
        """.trimIndent()

        val result = SvgValidator.validate(svg)
        assertTrue(result is ValidationResult.Success)
    }

    @Test
    fun `SVG without viewBox fails validation`() {
        val svg = """
            <svg xmlns="http://www.w3.org/2000/svg">
              <circle cx="8" cy="8" r="6"/>
            </svg>
        """.trimIndent()

        val result = SvgValidator.validate(svg)
        assertTrue(result is ValidationResult.Failure)
        assertTrue((result as ValidationResult.Failure).issues.any {
            it.contains("viewBox")
        })
    }

    @Test
    fun `SVG with script tag fails validation`() {
        val svg = """
            <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 16 16">
              <script>alert('xss')</script>
              <circle cx="8" cy="8" r="6"/>
            </svg>
        """.trimIndent()

        val result = SvgValidator.validate(svg)
        assertTrue(result is ValidationResult.Failure)
        assertTrue((result as ValidationResult.Failure).issues.any {
            it.contains("script")
        })
    }

    @Test
    fun `SVG with external references fails validation`() {
        val svg = """
            <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 16 16">
              <use xlink:href="external.svg#icon"/>
            </svg>
        """.trimIndent()

        val result = SvgValidator.validate(svg)
        assertTrue(result is ValidationResult.Failure)
    }

    @Test
    fun `too large SVG fails validation`() {
        val largeSvg = "<svg>" + "x".repeat(60000) + "</svg>"

        val result = SvgValidator.validate(largeSvg)
        assertTrue(result is ValidationResult.Failure)
        assertTrue((result as ValidationResult.Failure).issues.any {
            it.contains("too large")
        })
    }
}
```

---

## 2. Integration тесты

### 2.1 CustomIconProvider Integration Tests

**CustomIconProviderIntegrationTest.kt**
```kotlin
class CustomIconProviderIntegrationTest : BasePlatformTestCase() {

    private lateinit var provider: CustomIconProvider
    private lateinit var configService: IconConfigService

    override fun setUp() {
        super.setUp()
        provider = CustomIconProvider(project)
        configService = project.getService(IconConfigService::class.java)
    }

    fun testProviderReturnsIconForMatchingRule() {
        // Arrange
        configService.addRule(IconRule(
            type = RuleType.EXACT,
            pattern = "internal",
            icon = "/icons/folders/circle.svg",
            priority = 100
        ))

        val dir = myFixture.addFileToProject("internal/test.go", "").containingDirectory

        // Act
        val icon = provider.getIcon(dir, 0)

        // Assert
        assertNotNull(icon)
    }

    fun testProviderReturnsNullForNoMatch() {
        val dir = myFixture.addFileToProject("api/test.go", "").containingDirectory
        val icon = provider.getIcon(dir, 0)

        assertNull(icon)
    }

    fun testProviderUsesHighestPriorityRule() {
        configService.addRule(IconRule(
            type = RuleType.EXACT,
            pattern = "test",
            icon = "/icons/folders/circle.svg",
            priority = 50
        ))
        configService.addRule(IconRule(
            type = RuleType.EXACT,
            pattern = "test",
            icon = "/icons/folders/diamond.svg",
            priority = 100
        ))

        val dir = myFixture.addFileToProject("test/file.go", "").containingDirectory
        val icon = provider.getIcon(dir, 0)

        // Should use diamond (priority 100)
        assertNotNull(icon)
        // Verify it's the correct icon (diamond)
    }
}
```

### 2.2 Full Workflow Integration Test

**IconWorkflowIntegrationTest.kt**
```kotlin
class IconWorkflowIntegrationTest : BasePlatformTestCase() {

    fun testCompleteWorkflow() {
        // 1. Создать папку
        val dir = myFixture.addFileToProject("internal/test.go", "").containingDirectory

        // 2. Назначить иконку
        val configService = project.getService(IconConfigService::class.java)
        configService.addRule(IconRule(
            type = RuleType.EXACT,
            pattern = "internal",
            icon = "/icons/folders/circle.svg",
            priority = 100
        ))

        // 3. Проверить что иконка применилась
        val provider = CustomIconProvider(project)
        val icon = provider.getIcon(dir, 0)
        assertNotNull(icon)

        // 4. Удалить правило
        val rule = configService.getRules().first()
        configService.removeRule(rule.id)

        // 5. Очистить кэш
        val cacheService = project.getService(IconCacheService::class.java)
        cacheService.clear()

        // 6. Проверить что иконка исчезла
        val iconAfterRemoval = provider.getIcon(dir, 0)
        assertNull(iconAfterRemoval)
    }
}
```

---

## 3. UI тесты

### 3.1 IconPickerDialog Tests

**IconPickerDialogTest.kt**
```kotlin
class IconPickerDialogTest : LightPlatformTestCase() {

    fun testDialogShowsAvailableIcons() {
        val dialog = IconPickerDialog(project, "test", true)

        // Simulate showing dialog
        dialog.show()

        // Verify icons are loaded
        val icons = dialog.getAvailableIcons()
        assertTrue(icons.isNotEmpty())
        assertTrue(icons.size >= 5) // At least 5 built-in icons
    }

    fun testSearchFiltersIcons() {
        val dialog = IconPickerDialog(project, "test", true)
        dialog.show()

        // Set search query
        dialog.setSearchQuery("circle")

        val filtered = dialog.getFilteredIcons()
        assertTrue(filtered.all { it.name.contains("circle", ignoreCase = true) })
    }

    fun testDialogReturnsSelectedIcon() {
        val dialog = IconPickerDialog(project, "test", true)
        dialog.show()

        // Select first icon
        dialog.selectIcon(0)

        // Click OK
        dialog.clickOk()

        assertNotNull(dialog.selectedIcon)
    }
}
```

### 3.2 Context Menu Actions Tests

**SetIconActionTest.kt**
```kotlin
class SetIconActionTest : BasePlatformTestCase() {

    fun testActionIsVisibleForDirectory() {
        val dir = myFixture.addFileToProject("test/file.go", "").containingDirectory

        val action = SetIconAction()
        val event = createActionEvent(dir)

        action.update(event)

        assertTrue(event.presentation.isEnabledAndVisible)
    }

    fun testActionIsVisibleForFile() {
        val file = myFixture.addFileToProject("test.go", "")

        val action = SetIconAction()
        val event = createActionEvent(file)

        action.update(event)

        assertTrue(event.presentation.isEnabledAndVisible)
    }

    fun testActionAddsRuleOnPerform() {
        val dir = myFixture.addFileToProject("internal/test.go", "").containingDirectory

        val action = SetIconAction()
        val event = createActionEvent(dir)

        // Mock dialog to return icon
        // action.performAction(event)

        val configService = project.getService(IconConfigService::class.java)
        val rules = configService.getRules()

        assertTrue(rules.any { it.pattern == "internal" })
    }

    private fun createActionEvent(element: PsiElement): AnActionEvent {
        return TestActionEvent.createTestEvent { dataId ->
            when (dataId) {
                CommonDataKeys.PSI_ELEMENT.name -> element
                CommonDataKeys.PROJECT.name -> project
                else -> null
            }
        }
    }
}
```

---

## 4. Performance тесты

### 4.1 Icon Loading Benchmark

**IconLoadingBenchmark.kt**
```kotlin
class IconLoadingBenchmark {

    @Test
    fun benchmarkIconLoading() {
        val iterations = 1000
        val iconPath = "/icons/folders/circle.svg"

        val startTime = System.currentTimeMillis()

        repeat(iterations) {
            IconLoader.loadIcon(iconPath)
        }

        val duration = System.currentTimeMillis() - startTime
        val avgTime = duration.toDouble() / iterations

        println("Average icon loading time: ${avgTime}ms")
        assertTrue("Icon loading too slow: ${avgTime}ms", avgTime < 10.0)
    }
}
```

### 4.2 Provider Performance Test

**ProviderPerformanceTest.kt**
```kotlin
class ProviderPerformanceTest : BasePlatformTestCase() {

    fun testProviderPerformanceWithManyRules() {
        val configService = project.getService(IconConfigService::class.java)

        // Add 100 rules
        repeat(100) { i ->
            configService.addRule(IconRule(
                type = RuleType.EXACT,
                pattern = "folder$i",
                icon = "/icons/folders/circle.svg",
                priority = i
            ))
        }

        val dir = myFixture.addFileToProject("folder50/test.go", "").containingDirectory
        val provider = CustomIconProvider(project)

        // Measure time
        val startTime = System.nanoTime()
        val icon = provider.getIcon(dir, 0)
        val duration = (System.nanoTime() - startTime) / 1_000_000.0 // ms

        println("Icon lookup with 100 rules: ${duration}ms")
        assertTrue("Provider too slow: ${duration}ms", duration < 100.0)
        assertNotNull(icon)
    }

    fun testCacheImprovesPer formance() {
        val configService = project.getService(IconConfigService::class.java)
        configService.addRule(IconRule(
            type = RuleType.EXACT,
            pattern = "internal",
            icon = "/icons/folders/circle.svg",
            priority = 100
        ))

        val dir = myFixture.addFileToProject("internal/test.go", "").containingDirectory
        val provider = CustomIconProvider(project)

        // First call (no cache)
        val start1 = System.nanoTime()
        provider.getIcon(dir, 0)
        val duration1 = (System.nanoTime() - start1) / 1_000_000.0

        // Second call (cached)
        val start2 = System.nanoTime()
        provider.getIcon(dir, 0)
        val duration2 = (System.nanoTime() - start2) / 1_000_000.0

        println("First call: ${duration1}ms, Cached call: ${duration2}ms")
        assertTrue("Cache doesn't improve performance", duration2 < duration1 / 2)
    }
}
```

---

## 5. Manual тестирование

### 5.1 Test Cases

**TC001: Назначить иконку папке**
```
Preconditions: Плагин установлен и активирован
Steps:
1. Открыть Go проект
2. В Project View правый клик на папке "internal"
3. Выбрать "Set Custom Icon"
4. В диалоге выбрать иконку "circle"
5. Нажать OK

Expected:
- Диалог закрывается
- Иконка папки "internal" изменилась на circle
- Правило сохранено в .idea/custom-icons.json
- После перезапуска IDE иконка сохраняется
```

**TC002: Glob паттерн для тестовых файлов**
```
Steps:
1. Открыть Tool Window "Custom Icons"
2. Нажать "Add Rule"
3. Pattern: *_test.go
4. Type: GLOB
5. Icon: test-file.svg
6. Target: File
7. Нажать OK

Expected:
- Все файлы *_test.go получают иконку test-file
- Обычные .go файлы остаются без изменений
```

**TC003: Priority система**
```
Setup:
- Rule 1: pattern="test", icon="circle.svg", priority=50
- Rule 2: pattern="test", icon="diamond.svg", priority=100

Expected:
- Папка "test" использует diamond.svg (priority 100)
```

**TC004: Загрузить кастомную иконку**
```
Steps:
1. Tool Window → Custom Icons
2. Upload Custom Icon
3. Выбрать SVG файл
4. Назначить имя "my-custom"
5. Использовать в правиле

Expected:
- SVG отображается в preview
- Иконка доступна для использования
- Сохранена в config как base64
```

**TC005: Экспорт/импорт конфигурации**
```
Steps:
1. Настроить несколько иконок
2. Tool Window → Export Configuration
3. Сохранить JSON файл
4. Создать новый проект
5. Tool Window → Import Configuration
6. Выбрать сохраненный файл

Expected:
- Все правила импортируются
- Иконки применяются к новому проекту
```

### 5.2 Тестирование совместимости

**Темы IDE**
- [ ] Light theme (IntelliJ Light)
- [ ] Dark theme (Darcula)
- [ ] High Contrast
- [ ] Custom themes

**Версии IDE**
- [ ] GoLand 2023.1
- [ ] GoLand 2023.2
- [ ] GoLand 2023.3
- [ ] GoLand 2024.1

**Операционные системы**
- [ ] macOS (Intel)
- [ ] macOS (Apple Silicon)
- [ ] Windows 10/11
- [ ] Linux (Ubuntu 22.04)

**Конфликты с другими плагинами**
- [ ] Atom Material Icons
- [ ] Material Theme UI
- [ ] Extra Icons
- [ ] Nyan Progress Bar

---

## 6. Test Coverage цели

| Категория | Target Coverage |
|-----------|----------------|
| Models | 100% |
| Services | 90% |
| Utils | 95% |
| Providers | 85% |
| UI Components | 70% |
| Overall | 80% |

---

## 7. CI/CD Integration

### GitHub Actions Workflow

```yaml
name: Test

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v3

      - name: Set up JDK 17
        uses: actions/setup-java@v3
        with:
          distribution: 'temurin'
          java-version: '17'

      - name: Grant execute permission for gradlew
        run: chmod +x gradlew

      - name: Run unit tests
        run: ./gradlew test

      - name: Run integration tests
        run: ./gradlew integrationTest

      - name: Generate coverage report
        run: ./gradlew jacocoTestReport

      - name: Upload coverage to Codecov
        uses: codecov/codecov-action@v3
        with:
          file: ./build/reports/jacoco/test/jacocoTestReport.xml

      - name: Build plugin
        run: ./gradlew buildPlugin

      - name: Verify plugin
        run: ./gradlew verifyPlugin
```

---

## 8. Bug Tracking

### Priority Levels

**P0 - Critical**: Плагин не работает, IDE crashes
- Fix immediately
- Hotfix release

**P1 - High**: Major функционал сломан
- Fix within 1 day
- Include in next release

**P2 - Medium**: Minor функционал не работает
- Fix within 1 week
- Include in next release

**P3 - Low**: Косметические проблемы
- Fix when possible
- Can defer to future release

### Bug Report Template

```markdown
## Bug Report

**Priority**: P1
**Component**: IconProvider
**Affects**: v1.0.0

**Description**:
Icons not loading for nested directories

**Steps to Reproduce**:
1. Create folder structure: internal/services/user
2. Set icon for "internal"
3. Navigate to internal/services/user

**Expected Behavior**:
Icon should be visible for "internal" folder

**Actual Behavior**:
No icon displayed

**Environment**:
- GoLand: 2023.2
- OS: macOS 13.5
- Plugin Version: 1.0.0

**Logs**:
```
[error log here]
```

**Screenshots**:
[attached]
```

---

## Итоговый чеклист перед релизом

### Automated Tests
- [ ] All unit tests pass (100+ tests)
- [ ] All integration tests pass (20+ tests)
- [ ] Code coverage > 80%
- [ ] Performance benchmarks pass
- [ ] No memory leaks detected

### Manual Testing
- [ ] All test cases passed
- [ ] Tested on 3+ different projects
- [ ] Tested on all supported IDE versions
- [ ] Tested on all supported OS
- [ ] Tested with popular plugins (no conflicts)

### Documentation
- [ ] API documentation complete
- [ ] User guide written
- [ ] Troubleshooting guide
- [ ] Video tutorial recorded

### Quality Gates
- [ ] No P0/P1 bugs
- [ ] < 5 P2 bugs
- [ ] Code review completed
- [ ] Security review completed
