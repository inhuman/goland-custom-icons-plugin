# Техническая архитектура плагина

## Структура проекта

```
goland-custom-icons-plugin/
├── build.gradle.kts                 # Gradle конфигурация
├── gradle.properties                # Свойства Gradle
├── settings.gradle.kts              # Настройки Gradle
├── src/
│   ├── main/
│   │   ├── kotlin/
│   │   │   └── com/
│   │   │       └── cloudrunner/
│   │   │           └── customicons/
│   │   │               ├── CustomIconsPlugin.kt         # Главный класс плагина
│   │   │               ├── services/                    # Сервисы
│   │   │               │   ├── IconConfigService.kt
│   │   │               │   ├── IconProviderService.kt
│   │   │               │   ├── IconCacheService.kt
│   │   │               │   └── IconLibraryService.kt
│   │   │               ├── providers/                   # Провайдеры
│   │   │               │   └── CustomIconProvider.kt
│   │   │               ├── ui/                          # UI компоненты
│   │   │               │   ├── actions/
│   │   │               │   │   ├── SetIconAction.kt
│   │   │               │   │   ├── RemoveIconAction.kt
│   │   │               │   │   └── ManageIconsAction.kt
│   │   │               │   ├── dialogs/
│   │   │               │   │   ├── IconPickerDialog.kt
│   │   │               │   │   └── IconUploadDialog.kt
│   │   │               │   └── toolwindow/
│   │   │               │       └── IconManagerToolWindow.kt
│   │   │               ├── models/                      # Модели данных
│   │   │               │   ├── IconConfig.kt
│   │   │               │   ├── IconRule.kt
│   │   │               │   ├── IconMapping.kt
│   │   │               │   └── IconType.kt
│   │   │               ├── utils/                       # Утилиты
│   │   │               │   ├── IconLoader.kt
│   │   │               │   ├── PathMatcher.kt
│   │   │               │   └── SvgUtils.kt
│   │   │               └── listeners/                   # Слушатели событий
│   │   │                   └── ConfigChangeListener.kt
│   │   └── resources/
│   │       ├── META-INF/
│   │       │   └── plugin.xml                          # Манифест плагина
│   │       └── icons/                                  # Встроенные иконки
│   │           ├── folders/
│   │           │   ├── circle.svg
│   │           │   ├── diamond.svg
│   │           │   ├── square.svg
│   │           │   ├── triangle.svg
│   │           │   ├── hexagon.svg
│   │           │   ├── star.svg
│   │           │   ├── lock.svg
│   │           │   ├── gear.svg
│   │           │   ├── box.svg
│   │           │   └── database.svg
│   │           └── files/
│   │               ├── go-file.svg
│   │               ├── test-file.svg
│   │               ├── mock-file.svg
│   │               ├── api-file.svg
│   │               └── config-file.svg
│   └── test/
│       └── kotlin/
│           └── com/
│               └── cloudrunner/
│                   └── customicons/
│                       ├── services/
│                       ├── utils/
│                       └── models/
└── README.md
```

## Основные компоненты

### 1. CustomIconsPlugin (Главный класс)

```kotlin
package com.cloudrunner.customicons

import com.intellij.openapi.components.Service
import com.intellij.openapi.project.Project
import com.intellij.openapi.startup.StartupActivity

/**
 * Главный класс плагина, инициализирует сервисы при запуске проекта
 */
class CustomIconsPlugin : StartupActivity {
    override fun runActivity(project: Project) {
        // Инициализация сервисов
        val configService = project.getService(IconConfigService::class.java)
        val providerService = project.getService(IconProviderService::class.java)

        // Загрузка конфигурации
        configService.loadConfig()

        // Регистрация провайдера иконок
        providerService.register()
    }
}
```

### 2. IconConfigService

**Ответственность**: Управление конфигурацией проекта

```kotlin
package com.cloudrunner.customicons.services

import com.intellij.openapi.components.Service
import com.intellij.openapi.components.State
import com.intellij.openapi.components.Storage
import com.intellij.openapi.project.Project
import com.cloudrunner.customicons.models.IconConfig
import java.nio.file.Paths

@Service(Service.Level.PROJECT)
@State(
    name = "CustomIconsConfig",
    storages = [Storage("custom-icons.xml")]
)
class IconConfigService(private val project: Project) {
    private var config: IconConfig = IconConfig()
    private val configFile = Paths.get(project.basePath, ".idea", "custom-icons.json")

    /**
     * Загрузить конфигурацию из файла
     */
    fun loadConfig(): IconConfig {
        // Реализация чтения JSON
        return config
    }

    /**
     * Сохранить конфигурацию в файл
     */
    fun saveConfig(newConfig: IconConfig) {
        config = newConfig
        // Реализация записи JSON
    }

    /**
     * Добавить правило для иконки
     */
    fun addRule(rule: IconRule) {
        config.rules.add(rule)
        saveConfig(config)
    }

    /**
     * Удалить правило
     */
    fun removeRule(ruleId: String) {
        config.rules.removeIf { it.id == ruleId }
        saveConfig(config)
    }

    /**
     * Получить все правила
     */
    fun getRules(): List<IconRule> = config.rules.sortedByDescending { it.priority }

    /**
     * Включить/выключить плагин для проекта
     */
    fun setEnabled(enabled: Boolean) {
        config.enabled = enabled
        saveConfig(config)
    }
}
```

### 3. IconProviderService

**Ответственность**: Предоставление иконок для файлов и папок

```kotlin
package com.cloudrunner.customicons.services

import com.intellij.ide.IconProvider
import com.intellij.openapi.components.Service
import com.intellij.openapi.project.Project
import com.intellij.psi.PsiElement
import com.cloudrunner.customicons.providers.CustomIconProvider
import javax.swing.Icon

@Service(Service.Level.PROJECT)
class IconProviderService(private val project: Project) {
    private val provider = CustomIconProvider(project)

    /**
     * Зарегистрировать провайдер иконок
     */
    fun register() {
        // Регистрация в системе
    }

    /**
     * Получить иконку для элемента
     */
    fun getIcon(element: PsiElement): Icon? {
        return provider.getIcon(element, 0)
    }
}
```

### 4. CustomIconProvider

**Ответственность**: Реализация IconProvider API

```kotlin
package com.cloudrunner.customicons.providers

import com.intellij.ide.IconProvider
import com.intellij.openapi.project.Project
import com.intellij.psi.PsiElement
import com.intellij.psi.PsiDirectory
import com.intellij.psi.PsiFile
import com.cloudrunner.customicons.services.IconConfigService
import com.cloudrunner.customicons.services.IconCacheService
import com.cloudrunner.customicons.utils.PathMatcher
import javax.swing.Icon

class CustomIconProvider(private val project: Project) : IconProvider() {

    private val configService = project.getService(IconConfigService::class.java)
    private val cacheService = project.getService(IconCacheService::class.java)
    private val pathMatcher = PathMatcher()

    override fun getIcon(element: PsiElement, flags: Int): Icon? {
        if (!configService.config.enabled) {
            return null
        }

        val virtualFile = when (element) {
            is PsiDirectory -> element.virtualFile
            is PsiFile -> element.virtualFile
            else -> return null
        }

        val relativePath = getRelativePath(virtualFile)

        // Проверяем кэш
        cacheService.get(relativePath)?.let { return it }

        // Ищем подходящее правило
        val matchingRule = findMatchingRule(relativePath, element is PsiDirectory)

        return matchingRule?.let { rule ->
            val icon = loadIcon(rule.icon)
            cacheService.put(relativePath, icon)
            icon
        }
    }

    private fun findMatchingRule(path: String, isDirectory: Boolean): IconRule? {
        val rules = configService.getRules()

        for (rule in rules) {
            if (pathMatcher.matches(path, rule)) {
                return rule
            }
        }

        return null
    }

    private fun loadIcon(iconPath: String): Icon {
        // Загрузка иконки из ресурсов или кастомного пути
        return IconLoader.loadIcon(iconPath)
    }

    private fun getRelativePath(virtualFile: VirtualFile): String {
        return virtualFile.path.removePrefix(project.basePath ?: "")
    }
}
```

### 5. IconCacheService

**Ответственность**: Кэширование загруженных иконок

```kotlin
package com.cloudrunner.customicons.services

import com.intellij.openapi.components.Service
import com.intellij.openapi.project.Project
import java.util.concurrent.ConcurrentHashMap
import javax.swing.Icon

@Service(Service.Level.PROJECT)
class IconCacheService(private val project: Project) {
    private val cache = ConcurrentHashMap<String, Icon>()

    /**
     * Получить иконку из кэша
     */
    fun get(path: String): Icon? = cache[path]

    /**
     * Добавить иконку в кэш
     */
    fun put(path: String, icon: Icon) {
        cache[path] = icon
    }

    /**
     * Очистить весь кэш
     */
    fun clear() {
        cache.clear()
    }

    /**
     * Инвалидировать конкретный путь
     */
    fun invalidate(path: String) {
        cache.remove(path)
    }

    /**
     * Получить размер кэша
     */
    fun size(): Int = cache.size
}
```

### 6. IconLibraryService

**Ответственность**: Управление библиотекой иконок

```kotlin
package com.cloudrunner.customicons.services

import com.intellij.openapi.components.Service
import com.intellij.openapi.project.Project
import javax.swing.Icon

@Service(Service.Level.PROJECT)
class IconLibraryService(private val project: Project) {

    /**
     * Получить список всех доступных иконок
     */
    fun getAvailableIcons(): List<IconInfo> {
        return listOf(
            IconInfo("circle", "Folder Icons", "/icons/folders/circle.svg"),
            IconInfo("diamond", "Folder Icons", "/icons/folders/diamond.svg"),
            IconInfo("square", "Folder Icons", "/icons/folders/square.svg"),
            // ... остальные
        )
    }

    /**
     * Загрузить кастомную иконку
     */
    fun uploadCustomIcon(name: String, svgContent: String): String {
        // Сохранить в конфигурацию проекта
        return name
    }

    /**
     * Удалить кастомную иконку
     */
    fun removeCustomIcon(name: String) {
        // Удалить из конфигурации
    }
}

data class IconInfo(
    val name: String,
    val category: String,
    val path: String
)
```

## Модели данных

### IconConfig

```kotlin
package com.cloudrunner.customicons.models

import kotlinx.serialization.Serializable

@Serializable
data class IconConfig(
    val version: String = "1.0",
    var enabled: Boolean = true,
    val rules: MutableList<IconRule> = mutableListOf(),
    val customIcons: MutableMap<String, String> = mutableMapOf()
)
```

### IconRule

```kotlin
package com.cloudrunner.customicons.models

import kotlinx.serialization.Serializable
import java.util.UUID

@Serializable
data class IconRule(
    val id: String = UUID.randomUUID().toString(),
    val type: RuleType,
    val pattern: String,           // Паттерн для matching (имя, glob, regex)
    val icon: String,               // Путь к иконке
    val priority: Int = 50,         // Приоритет (выше = важнее)
    val isDirectory: Boolean = true, // Применяется к папкам или файлам
    val description: String? = null  // Описание правила
)

enum class RuleType {
    EXACT,      // Точное совпадение имени
    GLOB,       // Glob паттерн (*.go, test_*)
    REGEX,      // Регулярное выражение
    PATH        // Полный путь от корня проекта
}
```

### IconMapping

```kotlin
package com.cloudrunner.customicons.models

data class IconMapping(
    val path: String,
    val icon: String,
    val ruleId: String
)
```

## Утилиты

### PathMatcher

```kotlin
package com.cloudrunner.customicons.utils

import com.cloudrunner.customicons.models.IconRule
import com.cloudrunner.customicons.models.RuleType
import java.nio.file.FileSystems
import java.nio.file.PathMatcher as NioPathMatcher

class PathMatcher {

    fun matches(path: String, rule: IconRule): Boolean {
        return when (rule.type) {
            RuleType.EXACT -> matchesExact(path, rule.pattern)
            RuleType.GLOB -> matchesGlob(path, rule.pattern)
            RuleType.REGEX -> matchesRegex(path, rule.pattern)
            RuleType.PATH -> matchesPath(path, rule.pattern)
        }
    }

    private fun matchesExact(path: String, pattern: String): Boolean {
        val fileName = path.substringAfterLast('/')
        return fileName == pattern
    }

    private fun matchesGlob(path: String, pattern: String): Boolean {
        val matcher: NioPathMatcher = FileSystems.getDefault()
            .getPathMatcher("glob:$pattern")
        return matcher.matches(Paths.get(path.substringAfterLast('/')))
    }

    private fun matchesRegex(path: String, pattern: String): Boolean {
        return Regex(pattern).matches(path)
    }

    private fun matchesPath(path: String, pattern: String): Boolean {
        return path.startsWith(pattern)
    }
}
```

### IconLoader

```kotlin
package com.cloudrunner.customicons.utils

import com.intellij.openapi.util.IconLoader as IntellijIconLoader
import javax.swing.Icon

object IconLoader {

    /**
     * Загрузить иконку из ресурсов или кастомного пути
     */
    fun loadIcon(iconPath: String): Icon {
        return if (iconPath.startsWith("/icons/")) {
            // Встроенная иконка
            IntellijIconLoader.getIcon(iconPath, IconLoader::class.java)
        } else {
            // Кастомная иконка (base64 или file path)
            loadCustomIcon(iconPath)
        }
    }

    private fun loadCustomIcon(iconPath: String): Icon {
        // Реализация загрузки кастомной иконки
        // Может быть base64 SVG или путь к файлу
        TODO("Implement custom icon loading")
    }
}
```

## Plugin.xml конфигурация

```xml
<idea-plugin>
    <id>com.cloudrunner.custom-icons</id>
    <name>Custom Project Icons</name>
    <vendor email="support@example.com" url="https://example.com">Cloud Runner</vendor>

    <description><![CDATA[
        Позволяет назначать кастомные иконки для папок и файлов на уровне проекта.

        Особенности:
        - Per-project конфигурация
        - Гибкая система правил (exact, glob, regex)
        - Библиотека встроенных иконок
        - Поддержка кастомных SVG иконок
        - Удобный UI для управления
    ]]></description>

    <depends>com.intellij.modules.platform</depends>
    <depends>com.intellij.modules.go</depends>

    <!-- Services -->
    <extensions defaultExtensionNs="com.intellij">
        <projectService serviceImplementation="com.cloudrunner.customicons.services.IconConfigService"/>
        <projectService serviceImplementation="com.cloudrunner.customicons.services.IconProviderService"/>
        <projectService serviceImplementation="com.cloudrunner.customicons.services.IconCacheService"/>
        <projectService serviceImplementation="com.cloudrunner.customicons.services.IconLibraryService"/>

        <!-- Icon Provider -->
        <iconProvider implementation="com.cloudrunner.customicons.providers.CustomIconProvider"/>

        <!-- Tool Window -->
        <toolWindow id="Custom Icons"
                    anchor="right"
                    factoryClass="com.cloudrunner.customicons.ui.toolwindow.IconManagerToolWindowFactory"/>
    </extensions>

    <!-- Actions -->
    <actions>
        <action id="CustomIcons.SetIcon"
                class="com.cloudrunner.customicons.ui.actions.SetIconAction"
                text="Set Custom Icon"
                description="Назначить кастомную иконку">
            <add-to-group group-id="ProjectViewPopupMenu" anchor="last"/>
        </action>

        <action id="CustomIcons.RemoveIcon"
                class="com.cloudrunner.customicons.ui.actions.RemoveIconAction"
                text="Remove Custom Icon"
                description="Удалить кастомную иконку">
            <add-to-group group-id="ProjectViewPopupMenu" anchor="last"/>
        </action>

        <action id="CustomIcons.ManageIcons"
                class="com.cloudrunner.customicons.ui.actions.ManageIconsAction"
                text="Manage Custom Icons..."
                description="Открыть менеджер иконок">
            <add-to-group group-id="ToolsMenu" anchor="last"/>
        </action>
    </actions>

    <!-- Startup Activity -->
    <extensions defaultExtensionNs="com.intellij">
        <postStartupActivity implementation="com.cloudrunner.customicons.CustomIconsPlugin"/>
    </extensions>
</idea-plugin>
```

## Build Configuration (build.gradle.kts)

```kotlin
plugins {
    id("org.jetbrains.kotlin.jvm") version "1.9.0"
    id("org.jetbrains.intellij") version "1.16.0"
    id("org.jetbrains.kotlin.plugin.serialization") version "1.9.0"
}

group = "com.cloudrunner"
version = "1.0.0"

repositories {
    mavenCentral()
}

dependencies {
    implementation("org.jetbrains.kotlinx:kotlinx-serialization-json:1.6.0")
    testImplementation("junit:junit:4.13.2")
    testImplementation("org.mockito:mockito-core:5.3.1")
}

intellij {
    version.set("2023.1")
    type.set("GO") // GoLand
    plugins.set(listOf("org.jetbrains.plugins.go"))
}

tasks {
    patchPluginXml {
        sinceBuild.set("231")
        untilBuild.set("241.*")
    }

    buildSearchableOptions {
        enabled = false
    }
}
```

## Диаграмма взаимодействия компонентов

```
User Action (Right Click)
    ↓
SetIconAction
    ↓
IconPickerDialog (Show UI)
    ↓
IconLibraryService (Get available icons)
    ↓
User selects icon
    ↓
IconConfigService (Add/Update rule)
    ↓
Save to custom-icons.json
    ↓
IconCacheService (Clear cache)
    ↓
IDE refreshes file tree
    ↓
CustomIconProvider.getIcon()
    ↓
PathMatcher (Find matching rule)
    ↓
IconLoader (Load icon)
    ↓
Display custom icon in UI
```

## Следующий документ

См. `03-ui-components.md` для детального описания UI компонентов
