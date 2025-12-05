# UI Компоненты

## Обзор UI

Плагин предоставляет следующие UI элементы:
1. Context Menu Actions - действия в контекстном меню
2. Icon Picker Dialog - диалог выбора иконки
3. Icon Manager Tool Window - панель управления иконками
4. Settings Page - страница настроек плагина

## 1. Context Menu Actions

### SetIconAction

Действие "Set Custom Icon" в контекстном меню Project View

```kotlin
package com.cloudrunner.customicons.ui.actions

import com.intellij.openapi.actionSystem.AnAction
import com.intellij.openapi.actionSystem.AnActionEvent
import com.intellij.openapi.actionSystem.CommonDataKeys
import com.intellij.openapi.project.Project
import com.intellij.psi.PsiDirectory
import com.intellij.psi.PsiFile
import com.cloudrunner.customicons.ui.dialogs.IconPickerDialog
import com.cloudrunner.customicons.services.IconConfigService
import com.cloudrunner.customicons.models.IconRule
import com.cloudrunner.customicons.models.RuleType

class SetIconAction : AnAction("Set Custom Icon", "Назначить кастомную иконку", null) {

    override fun actionPerformed(e: AnActionEvent) {
        val project = e.project ?: return
        val element = e.getData(CommonDataKeys.PSI_ELEMENT) ?: return

        val isDirectory = element is PsiDirectory
        val name = when (element) {
            is PsiDirectory -> element.name
            is PsiFile -> element.name
            else -> return
        }

        // Показать диалог выбора иконки
        val dialog = IconPickerDialog(project, name, isDirectory)
        if (dialog.showAndGet()) {
            val selectedIcon = dialog.selectedIcon ?: return

            // Создать правило
            val rule = IconRule(
                type = RuleType.EXACT,
                pattern = name,
                icon = selectedIcon,
                priority = 100,
                isDirectory = isDirectory,
                description = "Custom icon for $name"
            )

            // Сохранить правило
            val configService = project.getService(IconConfigService::class.java)
            configService.addRule(rule)

            // Обновить UI
            refreshProjectView(project)
        }
    }

    override fun update(e: AnActionEvent) {
        val element = e.getData(CommonDataKeys.PSI_ELEMENT)
        e.presentation.isEnabledAndVisible = element is PsiDirectory || element is PsiFile
    }

    private fun refreshProjectView(project: Project) {
        // Обновить отображение Project View
        val cacheService = project.getService(IconCacheService::class.java)
        cacheService.clear()

        // Trigger UI refresh
        ProjectView.getInstance(project).currentProjectViewPane?.updateFromRoot(true)
    }
}
```

### RemoveIconAction

Действие "Remove Custom Icon" для удаления назначенной иконки

```kotlin
package com.cloudrunner.customicons.ui.actions

import com.intellij.openapi.actionSystem.AnAction
import com.intellij.openapi.actionSystem.AnActionEvent
import com.intellij.openapi.actionSystem.CommonDataKeys
import com.intellij.psi.PsiDirectory
import com.intellij.psi.PsiFile
import com.cloudrunner.customicons.services.IconConfigService

class RemoveIconAction : AnAction("Remove Custom Icon", "Удалить кастомную иконку", null) {

    override fun actionPerformed(e: AnActionEvent) {
        val project = e.project ?: return
        val element = e.getData(CommonDataKeys.PSI_ELEMENT) ?: return

        val name = when (element) {
            is PsiDirectory -> element.name
            is PsiFile -> element.name
            else -> return
        }

        val configService = project.getService(IconConfigService::class.java)

        // Найти и удалить правило
        val rules = configService.getRules()
        val ruleToRemove = rules.find { it.pattern == name }

        if (ruleToRemove != null) {
            configService.removeRule(ruleToRemove.id)
            refreshProjectView(project)
        }
    }

    override fun update(e: AnActionEvent) {
        val project = e.project ?: return
        val element = e.getData(CommonDataKeys.PSI_ELEMENT)

        if (element !is PsiDirectory && element !is PsiFile) {
            e.presentation.isEnabledAndVisible = false
            return
        }

        val name = when (element) {
            is PsiDirectory -> element.name
            is PsiFile -> element.name
            else -> null
        }

        // Показать только если есть назначенная иконка
        val configService = project.getService(IconConfigService::class.java)
        val hasCustomIcon = configService.getRules().any { it.pattern == name }

        e.presentation.isEnabledAndVisible = hasCustomIcon
    }
}
```

## 2. Icon Picker Dialog

Диалог выбора иконки с preview и поиском

```kotlin
package com.cloudrunner.customicons.ui.dialogs

import com.intellij.openapi.project.Project
import com.intellij.openapi.ui.DialogWrapper
import com.intellij.ui.components.JBList
import com.intellij.ui.components.JBScrollPane
import com.intellij.ui.components.JBTextField
import com.intellij.util.ui.JBUI
import com.cloudrunner.customicons.services.IconLibraryService
import java.awt.BorderLayout
import java.awt.Dimension
import java.awt.GridLayout
import javax.swing.*

class IconPickerDialog(
    private val project: Project,
    private val targetName: String,
    private val isDirectory: Boolean
) : DialogWrapper(project) {

    var selectedIcon: String? = null
        private set

    private val iconLibrary = project.getService(IconLibraryService::class.java)
    private val searchField = JBTextField()
    private val iconList = JBList<IconInfo>()
    private val previewPanel = JPanel(BorderLayout())
    private var allIcons: List<IconInfo> = emptyList()

    init {
        title = "Select Icon for: $targetName"
        init()
        loadIcons()
    }

    override fun createCenterPanel(): JComponent {
        val mainPanel = JPanel(BorderLayout(10, 10))
        mainPanel.border = JBUI.Borders.empty(10)
        mainPanel.preferredSize = Dimension(800, 600)

        // Поисковая панель
        val searchPanel = JPanel(BorderLayout())
        searchPanel.add(JLabel("Search: "), BorderLayout.WEST)
        searchPanel.add(searchField, BorderLayout.CENTER)
        searchField.addActionListener { filterIcons() }

        // Список иконок
        iconList.cellRenderer = IconListCellRenderer()
        iconList.layoutOrientation = JList.HORIZONTAL_WRAP
        iconList.visibleRowCount = -1
        iconList.addListSelectionListener {
            updatePreview()
        }

        val scrollPane = JBScrollPane(iconList)

        // Панель предпросмотра
        previewPanel.preferredSize = Dimension(200, 600)
        previewPanel.border = JBUI.Borders.empty(10)

        // Layout
        mainPanel.add(searchPanel, BorderLayout.NORTH)
        mainPanel.add(scrollPane, BorderLayout.CENTER)
        mainPanel.add(previewPanel, BorderLayout.EAST)

        return mainPanel
    }

    private fun loadIcons() {
        allIcons = iconLibrary.getAvailableIcons()
            .filter { icon ->
                if (isDirectory) {
                    icon.category == "Folder Icons"
                } else {
                    icon.category == "File Icons"
                }
            }

        updateIconList(allIcons)
    }

    private fun filterIcons() {
        val query = searchField.text.lowercase()
        val filtered = if (query.isEmpty()) {
            allIcons
        } else {
            allIcons.filter { it.name.lowercase().contains(query) }
        }
        updateIconList(filtered)
    }

    private fun updateIconList(icons: List<IconInfo>) {
        val model = DefaultListModel<IconInfo>()
        icons.forEach { model.addElement(it) }
        iconList.model = model
    }

    private fun updatePreview() {
        val selected = iconList.selectedValue ?: return

        previewPanel.removeAll()

        val panel = JPanel()
        panel.layout = BoxLayout(panel, BoxLayout.Y_AXIS)

        // Иконка большого размера
        val iconLabel = JLabel(IconLoader.loadIcon(selected.path, 64))
        iconLabel.alignmentX = JComponent.CENTER_ALIGNMENT

        // Информация
        val nameLabel = JLabel(selected.name)
        nameLabel.alignmentX = JComponent.CENTER_ALIGNMENT
        nameLabel.font = nameLabel.font.deriveFont(16f)

        val categoryLabel = JLabel(selected.category)
        categoryLabel.alignmentX = JComponent.CENTER_ALIGNMENT

        panel.add(Box.createVerticalStrut(20))
        panel.add(iconLabel)
        panel.add(Box.createVerticalStrut(10))
        panel.add(nameLabel)
        panel.add(Box.createVerticalStrut(5))
        panel.add(categoryLabel)

        previewPanel.add(panel, BorderLayout.NORTH)
        previewPanel.revalidate()
        previewPanel.repaint()
    }

    override fun doOKAction() {
        val selected = iconList.selectedValue
        if (selected != null) {
            selectedIcon = selected.path
            super.doOKAction()
        }
    }

    /**
     * Custom cell renderer для отображения иконок в списке
     */
    private class IconListCellRenderer : DefaultListCellRenderer() {
        override fun getListCellRendererComponent(
            list: JList<*>?,
            value: Any?,
            index: Int,
            isSelected: Boolean,
            cellHasFocus: Boolean
        ): Component {
            val label = super.getListCellRendererComponent(
                list, value, index, isSelected, cellHasFocus
            ) as JLabel

            if (value is IconInfo) {
                label.icon = IconLoader.loadIcon(value.path, 32)
                label.text = value.name
                label.horizontalTextPosition = SwingConstants.CENTER
                label.verticalTextPosition = SwingConstants.BOTTOM
                label.border = JBUI.Borders.empty(5)
            }

            return label
        }
    }
}
```

## 3. Icon Manager Tool Window

Панель управления всеми правилами иконок

```kotlin
package com.cloudrunner.customicons.ui.toolwindow

import com.intellij.openapi.project.Project
import com.intellij.openapi.wm.ToolWindow
import com.intellij.openapi.wm.ToolWindowFactory
import com.intellij.ui.content.ContentFactory
import com.intellij.ui.table.JBTable
import com.intellij.ui.components.JBScrollPane
import com.cloudrunner.customicons.services.IconConfigService
import com.cloudrunner.customicons.models.IconRule
import java.awt.BorderLayout
import javax.swing.*
import javax.swing.table.AbstractTableModel

class IconManagerToolWindowFactory : ToolWindowFactory {
    override fun createToolWindowContent(project: Project, toolWindow: ToolWindow) {
        val content = IconManagerToolWindow(project)
        val contentFactory = ContentFactory.getInstance()
        val contentTab = contentFactory.createContent(content.getContent(), "", false)
        toolWindow.contentManager.addContent(contentTab)
    }
}

class IconManagerToolWindow(private val project: Project) {

    private val configService = project.getService(IconConfigService::class.java)
    private val tableModel = IconRulesTableModel()
    private val table = JBTable(tableModel)

    fun getContent(): JComponent {
        val panel = JPanel(BorderLayout())

        // Таблица правил
        table.setShowGrid(true)
        val scrollPane = JBScrollPane(table)

        // Панель кнопок
        val buttonPanel = JPanel()
        buttonPanel.layout = BoxLayout(buttonPanel, BoxLayout.X_AXIS)

        val addButton = JButton("Add Rule")
        addButton.addActionListener { addRule() }

        val editButton = JButton("Edit")
        editButton.addActionListener { editRule() }

        val deleteButton = JButton("Delete")
        deleteButton.addActionListener { deleteRule() }

        val refreshButton = JButton("Refresh")
        refreshButton.addActionListener { refresh() }

        buttonPanel.add(addButton)
        buttonPanel.add(Box.createHorizontalStrut(5))
        buttonPanel.add(editButton)
        buttonPanel.add(Box.createHorizontalStrut(5))
        buttonPanel.add(deleteButton)
        buttonPanel.add(Box.createHorizontalGlue())
        buttonPanel.add(refreshButton)

        panel.add(scrollPane, BorderLayout.CENTER)
        panel.add(buttonPanel, BorderLayout.SOUTH)

        refresh()
        return panel
    }

    private fun refresh() {
        val rules = configService.getRules()
        tableModel.setRules(rules)
    }

    private fun addRule() {
        val dialog = AddRuleDialog(project)
        if (dialog.showAndGet()) {
            val rule = dialog.getRule()
            if (rule != null) {
                configService.addRule(rule)
                refresh()
            }
        }
    }

    private fun editRule() {
        val selectedRow = table.selectedRow
        if (selectedRow >= 0) {
            val rule = tableModel.getRule(selectedRow)
            val dialog = EditRuleDialog(project, rule)
            if (dialog.showAndGet()) {
                val updatedRule = dialog.getRule()
                if (updatedRule != null) {
                    configService.removeRule(rule.id)
                    configService.addRule(updatedRule)
                    refresh()
                }
            }
        }
    }

    private fun deleteRule() {
        val selectedRow = table.selectedRow
        if (selectedRow >= 0) {
            val rule = tableModel.getRule(selectedRow)
            val result = JOptionPane.showConfirmDialog(
                table,
                "Delete rule for '${rule.pattern}'?",
                "Confirm Delete",
                JOptionPane.YES_NO_OPTION
            )
            if (result == JOptionPane.YES_OPTION) {
                configService.removeRule(rule.id)
                refresh()
            }
        }
    }

    /**
     * Table Model для отображения правил
     */
    private class IconRulesTableModel : AbstractTableModel() {
        private val columns = arrayOf("Pattern", "Type", "Icon", "Priority", "Target", "Description")
        private var rules: List<IconRule> = emptyList()

        fun setRules(newRules: List<IconRule>) {
            rules = newRules
            fireTableDataChanged()
        }

        fun getRule(row: Int): IconRule = rules[row]

        override fun getRowCount(): Int = rules.size
        override fun getColumnCount(): Int = columns.size
        override fun getColumnName(column: Int): String = columns[column]

        override fun getValueAt(rowIndex: Int, columnIndex: Int): Any {
            val rule = rules[rowIndex]
            return when (columnIndex) {
                0 -> rule.pattern
                1 -> rule.type.name
                2 -> rule.icon
                3 -> rule.priority
                4 -> if (rule.isDirectory) "Directory" else "File"
                5 -> rule.description ?: ""
                else -> ""
            }
        }
    }
}
```

## 4. Add/Edit Rule Dialog

Диалог добавления/редактирования правила

```kotlin
package com.cloudrunner.customicons.ui.dialogs

import com.intellij.openapi.project.Project
import com.intellij.openapi.ui.DialogWrapper
import com.intellij.openapi.ui.ComboBox
import com.intellij.ui.components.JBTextField
import com.cloudrunner.customicons.models.IconRule
import com.cloudrunner.customicons.models.RuleType
import java.awt.GridBagConstraints
import java.awt.GridBagLayout
import javax.swing.*

class AddRuleDialog(project: Project) : DialogWrapper(project) {

    private val patternField = JBTextField()
    private val typeCombo = ComboBox(RuleType.values())
    private val prioritySpinner = JSpinner(SpinnerNumberModel(50, 0, 100, 1))
    private val targetCombo = ComboBox(arrayOf("Directory", "File"))
    private val descriptionField = JBTextField()
    private val iconButton = JButton("Select Icon...")
    private var selectedIcon: String? = null

    init {
        title = "Add Icon Rule"
        init()

        iconButton.addActionListener {
            val iconDialog = IconPickerDialog(project, "Rule", true)
            if (iconDialog.showAndGet()) {
                selectedIcon = iconDialog.selectedIcon
                iconButton.text = "Icon: ${selectedIcon?.substringAfterLast('/') ?: "None"}"
            }
        }
    }

    override fun createCenterPanel(): JComponent {
        val panel = JPanel(GridBagLayout())
        val gbc = GridBagConstraints()
        gbc.fill = GridBagConstraints.HORIZONTAL
        gbc.gridx = 0
        gbc.gridy = 0
        gbc.weightx = 0.0
        gbc.insets = JBUI.Insets(5)

        // Pattern
        panel.add(JLabel("Pattern:"), gbc)
        gbc.gridx = 1
        gbc.weightx = 1.0
        panel.add(patternField, gbc)

        // Type
        gbc.gridx = 0
        gbc.gridy++
        gbc.weightx = 0.0
        panel.add(JLabel("Type:"), gbc)
        gbc.gridx = 1
        gbc.weightx = 1.0
        panel.add(typeCombo, gbc)

        // Icon
        gbc.gridx = 0
        gbc.gridy++
        gbc.weightx = 0.0
        panel.add(JLabel("Icon:"), gbc)
        gbc.gridx = 1
        gbc.weightx = 1.0
        panel.add(iconButton, gbc)

        // Priority
        gbc.gridx = 0
        gbc.gridy++
        gbc.weightx = 0.0
        panel.add(JLabel("Priority:"), gbc)
        gbc.gridx = 1
        gbc.weightx = 1.0
        panel.add(prioritySpinner, gbc)

        // Target
        gbc.gridx = 0
        gbc.gridy++
        gbc.weightx = 0.0
        panel.add(JLabel("Target:"), gbc)
        gbc.gridx = 1
        gbc.weightx = 1.0
        panel.add(targetCombo, gbc)

        // Description
        gbc.gridx = 0
        gbc.gridy++
        gbc.weightx = 0.0
        panel.add(JLabel("Description:"), gbc)
        gbc.gridx = 1
        gbc.weightx = 1.0
        panel.add(descriptionField, gbc)

        return panel
    }

    fun getRule(): IconRule? {
        val pattern = patternField.text
        val icon = selectedIcon

        if (pattern.isEmpty() || icon == null) {
            return null
        }

        return IconRule(
            type = typeCombo.item,
            pattern = pattern,
            icon = icon,
            priority = prioritySpinner.value as Int,
            isDirectory = targetCombo.item == "Directory",
            description = descriptionField.text.ifEmpty { null }
        )
    }
}

class EditRuleDialog(project: Project, rule: IconRule) : AddRuleDialog(project) {
    init {
        title = "Edit Icon Rule"
        // Заполнить поля значениями из rule
    }
}
```

## 5. Settings Page

Страница настроек плагина в Settings

```kotlin
package com.cloudrunner.customicons.ui.settings

import com.intellij.openapi.options.Configurable
import com.intellij.openapi.project.Project
import com.cloudrunner.customicons.services.IconConfigService
import javax.swing.*

class CustomIconsSettingsConfigurable(private val project: Project) : Configurable {

    private val configService = project.getService(IconConfigService::class.java)
    private val enabledCheckbox = JCheckBox("Enable Custom Icons for this project")

    override fun getDisplayName(): String = "Custom Icons"

    override fun createComponent(): JComponent {
        val panel = JPanel()
        panel.layout = BoxLayout(panel, BoxLayout.Y_AXIS)

        panel.add(enabledCheckbox)
        panel.add(Box.createVerticalStrut(10))
        panel.add(JLabel("Manage icon rules in the Custom Icons tool window."))

        return panel
    }

    override fun isModified(): Boolean {
        return enabledCheckbox.isSelected != configService.config.enabled
    }

    override fun apply() {
        configService.setEnabled(enabledCheckbox.isSelected)
    }

    override fun reset() {
        enabledCheckbox.isSelected = configService.config.enabled
    }
}
```

## UI Screenshots (Mockups)

### Icon Picker Dialog
```
┌─────────────────────────────────────────────────────────────┐
│ Select Icon for: internal                            [x]    │
├─────────────────────────────────────────────────────────────┤
│ Search: [________________]                                   │
├─────────────────────────────────────────────┬───────────────┤
│ ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐   │               │
│ │  ○  │ │  ◇  │ │  □  │ │  △  │ │  ⬡  │   │    Preview    │
│ └─────┘ └─────┘ └─────┘ └─────┘ └─────┘   │               │
│ circle  diamond square triangle hexagon    │   ┌───────┐   │
│                                              │   │   ○   │   │
│ ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐   │   │       │   │
│ │  ★  │ │  🔒  │ │  ⚙  │ │  📦  │ │  🗄  │   │   └───────┘   │
│ └─────┘ └─────┘ └─────┘ └─────┘ └─────┘   │               │
│  star    lock    gear     box   database   │    Circle     │
│                                              │  Folder Icon  │
│                                              │               │
├─────────────────────────────────────────────┴───────────────┤
│                              [Cancel] [OK]                   │
└─────────────────────────────────────────────────────────────┘
```

### Icon Manager Tool Window
```
┌───────────────────────────────────────────────────────────────┐
│ Custom Icons                                              [-][x]│
├───────────────────────────────────────────────────────────────┤
│ Pattern    │ Type  │ Icon         │ Priority │ Target │ Desc │
│────────────┼───────┼──────────────┼──────────┼────────┼──────│
│ internal   │ EXACT │ circle.svg   │ 100      │ Dir    │      │
│ api        │ EXACT │ diamond.svg  │ 100      │ Dir    │      │
│ *_test.go  │ GLOB  │ test.svg     │ 50       │ File   │      │
│ cmd        │ EXACT │ terminal.svg │ 90       │ Dir    │      │
│────────────┴───────┴──────────────┴──────────┴────────┴──────│
│ [Add Rule] [Edit] [Delete]                        [Refresh]  │
└───────────────────────────────────────────────────────────────┘
```

## UX Flow

### Назначить иконку папке:
1. Правый клик на папке → "Set Custom Icon"
2. Открывается IconPickerDialog с grid иконок
3. Пользователь вводит поиск или скроллит
4. Клик на иконку показывает preview справа
5. OK → Иконка применяется, Project View обновляется

### Управление правилами:
1. View → Tool Windows → Custom Icons
2. Показывает таблицу всех правил
3. Можно добавить/редактировать/удалить
4. Изменения применяются немедленно

### Отключить для проекта:
1. Settings → Tools → Custom Icons
2. Снять checkbox "Enable Custom Icons"
3. Apply → все иконки возвращаются к дефолтным

## Следующий документ

См. `04-icon-library.md` для описания встроенной библиотеки иконок
