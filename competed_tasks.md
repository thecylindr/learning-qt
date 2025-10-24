# Qt/QML Практические решения

## Решения Фазы 1: Основы QML

### 🟢 Базовый Rectangle с текстом
```qml
// BasicRectangle.qml
import QtQuick 2.15

Rectangle {
    width: 200
    height: 100
    color: "#3498db"  // Основной цвет фона
    radius: 8         // Закругление углов
    border {
        color: "#2c3e50"  // Цвет границы
        width: 2          // Толщина границы
    }
    
    // Текст внутри прямоугольника
    Text {
        anchors.centerIn: parent  // Центрируем текст относительно родителя
        text: "Привет, QML!"
        color: "white"
        font {
            pixelSize: 16
            bold: true
        }
    }
    
    // Включаем эффекты слоя для тени
    layer.enabled: true
    layer.effect: DropShadow {
        transparentBorder: true
        horizontalOffset: 2    // Смещение тени по горизонтали
        verticalOffset: 2      // Смещение тени по вертикали
        radius: 8.0            // Радиус размытия тени
        samples: 17            // Качество тени (больше = лучше качество)
        color: "#40000000"     // Цвет тени (черный с прозрачностью)
    }
}
```
### 🟡 Динамические свойства
```qml
// DynamicProperties.qml
import QtQuick 2.15

Rectangle {
    id: root  // ID для обращения из других элементов
    width: 300
    height: 200
    color: "lightgray"
    
    // Пользовательские свойства - могут изменяться динамически
    property int clickCount: 0        // Счетчик кликов
    property color boxColor: "steelblue"  // Цвет внутреннего прямоугольника
    property real scaleFactor: 1.0    // Масштабный коэффициент
    property bool isActive: false     // Флаг активности
    
    // Внутренний прямоугольник с динамическими свойствами
    Rectangle {
        id: dynamicBox
        width: 100 * root.scaleFactor  // Ширина зависит от scaleFactor
        height: 100 * root.scaleFactor // Высота также масштабируется
        anchors.centerIn: parent       // Центрируем в родителе
        color: root.boxColor           // Цвет берем из свойства родителя
        radius: 5
        
        // Текст для отображения счетчика
        Text {
            anchors.centerIn: parent
            text: `Кликов: ${root.clickCount}`  // Шаблонная строка
            color: "white"
        }
        
        // Поведение для плавного изменения цвета
        Behavior on color {
            ColorAnimation { duration: 300 }  // Анимация за 300 мс
        }
        
        // Поведение для плавного изменения масштаба
        Behavior on scale {
            NumberAnimation { duration: 200 }
        }
    }
    
    // Область для обработки кликов мыши
    MouseArea {
        anchors.fill: parent  // Занимает всю площадь родителя
        
        // Обработчик клика
        onClicked: {
            root.clickCount++  // Увеличиваем счетчик
            // Генерируем случайный цвет
            root.boxColor = Qt.rgba(Math.random(), Math.random(), Math.random(), 1)
            // Случайный масштаб от 0.8 до 1.2
            root.scaleFactor = 0.8 + Math.random() * 0.4
            root.isActive = !root.isActive  // Переключаем флаг
        }
    }
}
```
### 🔴 Компонент ColorBox с анимацией
```qml
// ColorBox.qml
import QtQuick 2.15

Rectangle {
    id: colorBox  // ID компонента
    width: 120
    height: 120
    radius: 10
    
    // === НАСТРАИВАЕМЫЕ СВОЙСТВА ===
    // Эти свойства можно менять при использовании компонента
    
    property color startColor: "#3498db"   // Стандартный цвет
    property color hoverColor: "#2980b9"   // Цвет при наведении
    property color clickColor: "#21618c"   // Цвет при нажатии
    property alias boxText: displayText.text  // Алиас для текста
    property real animationDuration: 300   // Длительность анимации
    
    // Начальный цвет
    color: startColor
    
    // Текстовый элемент
    Text {
        id: displayText
        anchors.centerIn: parent
        color: "white"
        font {
            pixelSize: 14
            bold: true
        }
    }
    
    // === ВИЗУАЛЬНЫЕ ЭФФЕКТЫ ===
    
    // Включаем слой для тени
    layer.enabled: true
    layer.effect: DropShadow {
        transparentBorder: true
        horizontalOffset: 3
        verticalOffset: 3
        radius: 8.0
        samples: 17
        color: "#80000000"  // Полупрозрачный черный
    }
    
    // === АНИМАЦИИ ===
    
    // Плавное изменение цвета
    Behavior on color {
        ColorAnimation { duration: colorBox.animationDuration }
    }
    
    // Плавное изменение масштаба
    Behavior on scale {
        NumberAnimation { duration: 150 }
    }
    
    // === ОБРАБОТКА ВЗАИМОДЕЙСТВИЯ ===
    
    MouseArea {
        id: mouseArea
        anchors.fill: parent
        hoverEnabled: true  // Включаем отслеживание наведения
        
        // Курсор вошел в область
        onEntered: {
            colorBox.color = hoverColor
            colorBox.scale = 1.05  // Увеличиваем немного
        }
        
        // Курсор вышел из области
        onExited: {
            colorBox.color = startColor
            colorBox.scale = 1.0   // Возвращаем исходный размер
        }
        
        // Кнопка мыши нажата
        onPressed: {
            colorBox.color = clickColor
            colorBox.scale = 0.95  // Уменьшаем для эффекта нажатия
        }
        
        // Кнопка мыши отпущена
        onReleased: {
            // Возвращаем соответствующий цвет в зависимости от позиции курсора
            colorBox.color = containsMouse ? hoverColor : startColor
            colorBox.scale = containsMouse ? 1.05 : 1.0
        }
        
        // Клик завершен
        onClicked: {
            console.log("ColorBox clicked:", boxText)
        }
    }
}
```
## Решения Фазы 2: Компоновка и позиционирование
### 🟢 Интерфейс с Row
```qml
// RowLayoutExample.qml
import QtQuick 2.15

Rectangle {
    width: 400
    height: 100
    color: "#f8f9fa"  // Светлый фон
    
    // Контейнер Row располагает элементы в строку
    Row {
        id: colorRow
        anchors.centerIn: parent  // Центрируем всю строку
        spacing: 15  // Расстояние между элементами
        
        // Первый цветной блок
        Rectangle {
            width: 80
            height: 80
            color: "#e74c3c"  // Красный
            radius: 8
            border.color: "#c0392b"  // Темно-красная граница
            border.width: 2
        }
        
        // Второй цветной блок
        Rectangle {
            width: 80
            height: 80
            color: "#2ecc71"  // Зеленый
            radius: 8
            border.color: "#27ae60"  // Темно-зеленая граница
            border.width: 2
        }
        
        // Третий цветной блок
        Rectangle {
            width: 80
            height: 80
            color: "#3498db"  // Синий
            radius: 8
            border.color: "#2980b9"  // Темно-синяя граница
            border.width: 2
        }
    }
}
```
### 🟡 Макет с Column и кнопками перестановки
```qml
// ColumnRearrange.qml
import QtQuick 2.15

Item {
    width: 300
    height: 400
    
    // Массив элементов для отображения
    property var items: ["Элемент 1", "Элемент 2", "Элемент 3", "Элемент 4"]
    
    // Вертикальный контейнер для элементов
    Column {
        id: itemColumn
        anchors {
            top: parent.top
            horizontalCenter: parent.horizontalCenter
            topMargin: 20
        }
        spacing: 10  // Расстояние между элементами
        
        // Repeater создает элементы на основе модели
        Repeater {
            model: items  // Модель - наш массив items
            
            // Делегат - шаблон для каждого элемента
            Rectangle {
                width: 200
                height: 50
                // Чередуем цвета для наглядности
                color: index % 2 === 0 ? "#3498db" : "#2ecc71"
                radius: 5
                
                // Текст элемента
                Text {
                    anchors.centerIn: parent
                    text: modelData  // modelData - текущий элемент массива
                    color: "white"
                    font.pixelSize: 14
                }
                
                // Обработка клика по элементу
                MouseArea {
                    anchors.fill: parent
                    onClicked: rearrangeItems(index)  // Передаем индекс элемента
                }
            }
        }
    }
    
    // Панель управления внизу
    Row {
        anchors {
            bottom: parent.bottom
            horizontalCenter: parent.horizontalCenter
            bottomMargin: 20
        }
        spacing: 10
        
        // Кнопка "Перемешать"
        Rectangle {
            width: 120
            height: 40
            color: "#e67e22"  // Оранжевый
            radius: 5
            
            Text {
                anchors.centerIn: parent
                text: "Перемешать"
                color: "white"
            }
            
            MouseArea {
                anchors.fill: parent
                onClicked: shuffleItems()  // Вызываем функцию перемешивания
            }
        }
        
        // Кнопка "Сбросить"
        Rectangle {
            width: 120
            height: 40
            color: "#9b59b6"  // Фиолетовый
            radius: 5
            
            Text {
                anchors.centerIn: parent
                text: "Сбросить"
                color: "white"
            }
            
            MouseArea {
                anchors.fill: parent
                onClicked: resetItems()  // Вызываем функцию сброса
            }
        }
    }
    
    // === ФУНКЦИИ ДЛЯ УПРАВЛЕНИЯ ЭЛЕМЕНТАМИ ===
    
    // Перемещение элемента в начало
    function rearrangeItems(clickedIndex) {
        var newItems = items.slice()  // Создаем копию массива
        var item = newItems.splice(clickedIndex, 1)[0]  // Удаляем элемент по индексу
        newItems.unshift(item)  // Добавляем его в начало
        items = newItems  // Обновляем массив
    }
    
    // Перемешивание элементов
    function shuffleItems() {
        var newItems = items.slice()  // Копируем массив
        
        // Алгоритм Фишера-Йетса для перемешивания
        for (var i = newItems.length - 1; i > 0; i--) {
            var j = Math.floor(Math.random() * (i + 1))
            var temp = newItems[i]
            newItems[i] = newItems[j]
            newItems[j] = temp
        }
        
        items = newItems  // Обновляем массив
    }
    
    // Сброс к исходному состоянию
    function resetItems() {
        items = ["Элемент 1", "Элемент 2", "Элемент 3", "Элемент 4"]
    }
}
```
### 🔴 Адаптивный Grid
```qml
// AdaptiveGrid.qml
import QtQuick 2.15

Rectangle {
    id: container  // Главный контейнер
    width: 600
    height: 400
    color: "#ecf0f1"  // Светло-серый фон
    
    // === ВЫЧИСЛЯЕМЫЕ СВОЙСТВА ===
    
    // Количество колонок вычисляется динамически
    property int columnCount: calculateColumns()
    // Размер элемента также вычисляется
    property int itemSize: calculateItemSize()
    
    // Функция вычисления количества колонок
    function calculateColumns() {
        var baseWidth = 120  // Базовая ширина элемента
        var availableWidth = width - 40  // Доступная ширина (с учетом отступов)
        // Вычисляем количество колонок, минимум 2
        return Math.max(2, Math.floor(availableWidth / baseWidth))
    }
    
    // Функция вычисления размера элемента
    function calculateItemSize() {
        var availableWidth = width - 40 - (columnCount - 1) * 10  // Учитываем отступы
        return availableWidth / columnCount  // Делим доступную ширину на колонки
    }
    
    // При изменении ширины пересчитываем свойства
    onWidthChanged: {
        columnCount = calculateColumns()
        itemSize = calculateItemSize()
    }
    
    // Сетка для элементов
    Grid {
        id: adaptiveGrid
        anchors.centerIn: parent
        columns: container.columnCount  // Динамическое количество колонок
        spacing: 10  // Расстояние между элементами
        
        // Создаем 12 элементов
        Repeater {
            model: 12
            
            Rectangle {
                width: container.itemSize    // Динамическая ширина
                height: container.itemSize   // Динамическая высота
                color: Qt.rgba(Math.random(), Math.random(), Math.random(), 1)  // Случайный цвет
                radius: 5
                
                // Номер элемента
                Text {
                    anchors.centerIn: parent
                    text: index + 1  // index предоставляется Repeater
                    color: "white"
                    font {
                        // Размер шрифта адаптируется к размеру элемента
                        pixelSize: Math.max(12, container.itemSize * 0.2)
                        bold: true
                    }
                }
                
                // Тень для глубины
                layer.enabled: true
                layer.effect: DropShadow {
                    transparentBorder: true
                    horizontalOffset: 2
                    verticalOffset: 2
                    radius: 5
                    samples: 11
                    color: "#40000000"
                }
            }
        }
    }
    
    // Информационная строка внизу
    Text {
        anchors {
            bottom: parent.bottom
            horizontalCenter: parent.horizontalCenter
            bottomMargin: 10
        }
        text: `Колонок: ${columnCount} | Размер: ${itemSize.toFixed(0)}px`
        color: "#7f8c8d"  // Серый цвет
        font.pixelSize: 12
    }
}
```
## Решения Фазы 3: Интерактивность и события
### 🟢 Rectangle с изменением цвета по клику
```qml
// ClickColorChanger.qml
import QtQuick 2.15

Rectangle {
    width: 150
    height: 150
    color: "lightblue"  // Начальный цвет
    radius: 10
    
    // Массив доступных цветов
    property var colors: ["lightblue", "lightgreen", "lightcoral", "lightyellow", "lightpink"]
    property int colorIndex: 0  // Текущий индекс цвета
    
    // Текст-подсказка
    Text {
        anchors.centerIn: parent
        text: "Нажми меня!"
        font.pixelSize: 14
    }
    
    // Область для кликов
    MouseArea {
        anchors.fill: parent
        
        // Обработчик клика
        onClicked: {
            // Переходим к следующему цвету по кругу
            colorIndex = (colorIndex + 1) % colors.length
            parent.color = colors[colorIndex]  // Обновляем цвет
        }
        
        // При нажатии уменьшаем масштаб для эффекта
        onPressed: parent.scale = 0.95
        
        // При отпускании возвращаем исходный масштаб
        onReleased: parent.scale = 1.0
    }
    
    // Плавное изменение цвета
    Behavior on color {
        ColorAnimation { duration: 300 }  // Анимация за 300 мс
    }
    
    // Плавное изменение масштаба
    Behavior on scale {
        NumberAnimation { duration: 150 }
    }
}
```
### 🟡 Кнопка с анимацией hover/press
```qml
// AnimatedButton.qml
import QtQuick 2.15

Rectangle {
    id: button  // ID для внутренних ссылок
    width: 160
    height: 50
    radius: 8
    
    // === НАСТРАИВАЕМЫЕ СВОЙСТВА ===
    
    property string buttonText: "Кнопка"      // Текст кнопки
    property color normalColor: "#3498db"     // Обычный цвет
    property color hoverColor: "#2980b9"      // Цвет при наведении
    property color pressedColor: "#21618c"    // Цвет при нажатии
    property color textColor: "white"         // Цвет текста
    
    // === СИГНАЛЫ ===
    // Эти сигналы можно обрабатывать при использовании кнопки
    
    signal clicked()   // Вызывается при клике
    signal pressed()   // Вызывается при нажатии
    signal released()  // Вызывается при отпускании
    
    // === ВЫЧИСЛЯЕМЫЙ ЦВЕТ ===
    // Цвет зависит от состояния мыши
    
    color: {
        if (mouseArea.pressed) return pressedColor        // Нажата
        else if (mouseArea.containsMouse) return hoverColor  // Наведена
        else return normalColor                           // Обычное состояние
    }
    
    // Текст кнопки
    Text {
        id: buttonTextItem
        anchors.centerIn: parent
        text: buttonText
        color: textColor
        font {
            pixelSize: 16
            bold: true
        }
    }
    
    // === АНИМАЦИИ ===
    
    // Плавное изменение цвета
    Behavior on color {
        ColorAnimation { duration: 200 }
    }
    
    // Плавное изменение масштаба
    Behavior on scale {
        NumberAnimation { duration: 100 }
    }
    
    // === ВИЗУАЛЬНЫЕ ЭФФЕКТЫ ===
    
    // Включаем тень
    layer.enabled: true
    layer.effect: DropShadow {
        transparentBorder: true
        horizontalOffset: 2
        verticalOffset: 2
        radius: 8
        samples: 17
        color: "#40000000"
    }
    
    // === ОБРАБОТКА ВЗАИМОДЕЙСТВИЯ ===
    
    MouseArea {
        id: mouseArea
        anchors.fill: parent
        hoverEnabled: true  // Включаем отслеживание наведения
        cursorShape: Qt.PointingHandCursor  // Меняем курсор при наведении
        
        // Обработчик клика
        onClicked: {
            button.clicked()  // Испускаем сигнал clicked
        }
        
        // Обработчик нажатия
        onPressed: {
            button.scale = 0.95  // Уменьшаем для эффекта нажатия
            button.pressed()     // Испускаем сигнал pressed
        }
        
        // Обработчик отпускания
        onReleased: {
            button.scale = 1.0   // Возвращаем исходный размер
            button.released()    // Испускаем сигнал released
        }
    }
}
```
### 🔴 Кастомная кнопка с сигналами
```qml
// CustomButton.qml
import QtQuick 2.15

Rectangle {
    id: customButton
    width: 140
    height: 45
    radius: 6
    
    // === НАСТРАИВАЕМЫЕ СВОЙСТВА ===
    
    property string text: "Кнопка"           // Текст кнопки
    property color primaryColor: "#3498db"   // Основной цвет
    property color secondaryColor: "#2980b9" // Вторичный цвет (при наведении)
    property color accentColor: "#21618c"    // Акцентный цвет (при нажатии)
    property color textColor: "white"        // Цвет текста
    property bool enabled: true              // Активна ли кнопка
    property real opacityDisabled: 0.6       // Прозрачность в отключенном состоянии
    
    // === СИГНАЛЫ ===
    
    signal clicked()    // Клик по кнопке
    signal pressed()    // Кнопка нажата
    signal released()   // Кнопка отпущена
    signal hovered()    // Курсор наведен
    signal exited()     // Курсор убран
    
    // === ВНУТРЕННИЕ СВОЙСТВА ===
    
    property bool _isHovered: false   // Флаг наведения
    property bool _isPressed: false   // Флаг нажатия
    
    // === ВЫЧИСЛЯЕМЫЙ ЦВЕТ ===
    
    color: {
        if (!enabled) return Qt.darker(primaryColor, 1.2)  // Темнее если отключена
        else if (_isPressed) return accentColor            // Акцентный если нажата
        else if (_isHovered) return secondaryColor         // Вторичный если наведена
        else return primaryColor                           // Основной в остальных случаях
    }
    
    // Прозрачность зависит от enabled
    opacity: enabled ? 1.0 : opacityDisabled
    
    // === ТЕКСТ КНОПКИ ===
    
    Text {
        id: buttonText
        anchors.centerIn: parent
        text: customButton.text
        color: textColor
        font {
            pixelSize: 14
            bold: true
        }
    }
    
    // === ОПЦИОНАЛЬНАЯ ИКОНКА ===
    
    property string iconSource: ""  // Путь к иконке
    Image {
        id: buttonIcon
        source: iconSource
        anchors {
            right: buttonText.left   // Слева от текста
            rightMargin: 5
            verticalCenter: parent.verticalCenter
        }
        width: 16
        height: 16
        visible: iconSource !== ""   // Показываем только если путь задан
    }
    
    // === ИНДИКАТОР ЗАГРУЗКИ ===
    
    property bool loading: false  // Флаг загрузки
    Rectangle {
        id: loadingIndicator
        width: 20
        height: 20
        radius: 10  // Делаем круг
        color: "transparent"
        border.color: textColor
        border.width: 2
        anchors.centerIn: parent
        visible: loading  // Видим только при загрузке
        
        // Анимация вращения
        RotationAnimation on rotation {
            from: 0
            to: 360
            duration: 1000
            running: loadingIndicator.visible  // Запускается когда видим
            loops: Animation.Infinite          // Бесконечное повторение
        }
    }
    
    // === АНИМАЦИИ ===
    
    Behavior on color {
        ColorAnimation { duration: 200 }
    }
    
    Behavior on scale {
        NumberAnimation { duration: 100 }
    }
    
    Behavior on opacity {
        NumberAnimation { duration: 300 }
    }
    
    // === ВИЗУАЛЬНЫЕ ЭФФЕКТЫ ===
    
    layer.enabled: true
    layer.effect: DropShadow {
        transparentBorder: true
        horizontalOffset: 2
        verticalOffset: 2
        radius: 6
        samples: 13
        color: "#40000000"
    }
    
    // === ОБРАБОТКА ВЗАИМОДЕЙСТВИЯ ===
    
    MouseArea {
        id: buttonMouseArea
        anchors.fill: parent
        hoverEnabled: true
        // Меняем курсор в зависимости от enabled
        cursorShape: enabled ? Qt.PointingHandCursor : Qt.ArrowCursor
        enabled: customButton.enabled  // Состояние зависит от свойства enabled
        
        // Курсор вошел в область
        onEntered: {
            _isHovered = true
            hovered()  // Испускаем сигнал
        }
        
        // Курсор вышел из области
        onExited: {
            _isHovered = false
            exited()   // Испускаем сигнал
        }
        
        // Кнопка мыши нажата
        onPressed: {
            _isPressed = true
            customButton.scale = 0.95  // Эффект нажатия
            customButton.pressed()     // Испускаем сигнал
        }
        
        // Кнопка мыши отпущена
        onReleased: {
            _isPressed = false
            customButton.scale = 1.0   // Возвращаем размер
            customButton.released()    // Испускаем сигнал
        }
        
        // Клик завершен
        onClicked: {
            if (enabled) {
                customButton.clicked()  // Испускаем сигнал только если enabled
            }
        }
    }
}
```
## Решения Фазы 4: Динамическое поведение
### 🟢 Таймер с изменением цвета
```qml
// ColorTimer.qml
import QtQuick 2.15

Rectangle {
    width: 200
    height: 200
    radius: 10
    
    // Массив цветов для переключения
    property var colors: ["#e74c3c", "#3498db", "#2ecc71", "#f39c12", "#9b59b6"]
    property int currentColorIndex: 0  // Текущий индекс цвета
    
    // Цвет берется из массива по текущему индексу
    color: colors[currentColorIndex]
    
    // Информационный текст
    Text {
        anchors.centerIn: parent
        text: "Смена цвета\nкаждые 2 секунды"  // \n - перенос строки
        color: "white"
        font.pixelSize: 14
        horizontalAlignment: Text.AlignCenter  // Выравнивание по центру
    }
    
    // Таймер для автоматической смены цвета
    Timer {
        interval: 2000  // Интервал 2 секунды (2000 мс)
        running: true   // Запускается автоматически
        repeat: true    // Повторять бесконечно
        
        onTriggered: {
            // Переходим к следующему цвету по кругу
            currentColorIndex = (currentColorIndex + 1) % colors.length
        }
    }
    
    // Плавное изменение цвета
    Behavior on color {
        ColorAnimation { duration: 500 }  // Анимация за полсекунды
    }
}
```
### 🟡 Переключаемые состояния с анимацией
```qml
// StateSwitcher.qml
import QtQuick 2.15

Rectangle {
    id: container
    width: 300
    height: 200
    color: "#ecf0f1"  // Светлый фон
    
    // Прямоугольник, который будет менять состояния
    Rectangle {
        id: targetRect
        width: 100
        height: 100
        anchors.centerIn: parent
        color: "red"  // Начальный цвет
        radius: 5
        
        // === ОПРЕДЕЛЕНИЕ СОСТОЯНИЙ ===
        
        states: [
            // Первое состояние
            State {
                name: "state1"
                PropertyChanges { 
                    target: targetRect
                    color: "red"
                    rotation: 0      // Без вращения
                    scale: 1.0       // Исходный масштаб
                }
            },
            // Второе состояние
            State {
                name: "state2"
                PropertyChanges { 
                    target: targetRect
                    color: "blue" 
                    rotation: 180    // Поворот на 180 градусов
                    scale: 1.2       // Увеличение на 20%
                }
            },
            // Третье состояние
            State {
                name: "state3"
                PropertyChanges { 
                    target: targetRect
                    color: "green"
                    rotation: 360    // Полный оборот
                    scale: 0.8       // Уменьшение на 20%
                }
            }
        ]
        
        // === ПЕРЕХОДЫ МЕЖДУ СОСТОЯНИЯМИ ===
        
        transitions: [
            Transition {
                from: "*"  // Из любого состояния
                to: "*"    // В любое состояние
                // Параллельная анимация нескольких свойств
                ParallelAnimation {
                    ColorAnimation { duration: 500 }        // Анимация цвета
                    RotationAnimation { 
                        duration: 700 
                        direction: RotationAnimation.Clockwise  // По часовой стрелке
                    }
                    NumberAnimation { 
                        properties: "scale"  // Анимируем масштаб
                        duration: 400 
                    }
                }
            }
        ]
        
        // Начальное состояние
        state: "state1"
        
        // Текст с названием текущего состояния
        Text {
            anchors.centerIn: parent
            text: targetRect.state  // Отображаем имя состояния
            color: "white"
            font.bold: true
        }
    }
    
    // Панель кнопок для переключения состояний
    Row {
        anchors {
            bottom: parent.bottom
            horizontalCenter: parent.horizontalCenter
            bottomMargin: 20
        }
        spacing: 10
        
        // Кнопка для первого состояния
        CustomButton {
            text: "Состояние 1"
            onClicked: targetRect.state = "state1"
        }
        
        // Кнопка для второго состояния
        CustomButton {
            text: "Состояние 2" 
            onClicked: targetRect.state = "state2"
        }
        
        // Кнопка для третьего состояния
        CustomButton {
            text: "Состояние 3"
            onClicked: targetRect.state = "state3"
        }
    }
}
```
### 🔴 Интерактивная анимированная фигура
```qml
// InteractiveShape.qml
import QtQuick 2.15

Item {
    id: shapeContainer
    width: 400
    height: 400
    
    // === СВОЙСТВА ФИГУРЫ ===
    
    property real centerX: width / 2      // Центр по X
    property real centerY: height / 2     // Центр по Y
    property real baseRadius: 100         // Базовый радиус
    property real animationProgress: 0    // Прогресс анимации (0-1)
    property int sides: 3                 // Количество сторон фигуры
    
    // Холст для рисования
    Canvas {
        id: shapeCanvas
        anchors.fill: parent
        
        // Функция отрисовки
        onPaint: {
            var ctx = getContext("2d")
            ctx.clearRect(0, 0, width, height)  // Очищаем холст
            
            // === ОТРИСОВКА ФИГУРЫ ===
            
            ctx.save()  // Сохраняем состояние контекста
            ctx.translate(centerX, centerY)  // Перемещаем начало координат в центр
            ctx.rotate(animationProgress * Math.PI * 2)  // Вращаем на основе прогресса
            
            // Начинаем путь
            ctx.beginPath()
            // Начальная точка
            ctx.moveTo(
                baseRadius * Math.cos(0),      // X координата
                baseRadius * Math.sin(0)       // Y координата
            )
            
            // Рисуем стороны фигуры
            for (var i = 1; i <= sides; i++) {
                var angle = (i / sides) * Math.PI * 2  // Угол для текущей вершины
                ctx.lineTo(
                    baseRadius * Math.cos(angle),  // X координата вершины
                    baseRadius * Math.sin(angle)   // Y координата вершины
                )
            }
            
            ctx.closePath()  // Замыкаем путь
            
            // === ЗАЛИВКА ГРАДИЕНТОМ ===
            
            var gradient = ctx.createRadialGradient(0, 0, 0, 0, 0, baseRadius)
            gradient.addColorStop(0, Qt.rgba(0.2, 0.6, 1.0, 1.0))  // Центр - светлый
            gradient.addColorStop(1, Qt.rgba(0.1, 0.3, 0.8, 1.0))  // Края - темный
            
            ctx.fillStyle = gradient
            ctx.fill()  // Заливаем фигуру
            
            // === ОБВОДКА ===
            
            ctx.strokeStyle = "#2c3e50"  // Цвет обводки
            ctx.lineWidth = 3            // Толщина линии
            ctx.stroke()                 // Рисуем обводку
            
            ctx.restore()  // Восстанавливаем состояние контекста
        }
    }
    
    // === АНИМАЦИЯ ВРАЩЕНИЯ ===
    
    NumberAnimation {
        target: shapeContainer
        property: "animationProgress"
        from: 0
        to: 1
        duration: 5000        // 5 секунд на полный оборот
        running: true         // Запускается автоматически
        loops: Animation.Infinite  // Бесконечное повторение
    }
    
    // === ПАНЕЛЬ УПРАВЛЕНИЯ ===
    
    Row {
        anchors {
            bottom: parent.bottom
            horizontalCenter: parent.horizontalCenter
            bottomMargin: 20
        }
        spacing: 10
        
        // Кнопки для изменения количества сторон
        CustomButton {
            text: "Треугольник"
            onClicked: sides = 3
        }
        
        CustomButton {
            text: "Квадрат"
            onClicked: sides = 4
        }
        
        CustomButton {
            text: "Пятиугольник" 
            onClicked: sides = 5
        }
        
        CustomButton {
            text: "Восьмиугольник"
            onClicked: sides = 8
        }
    }
    
    // === ОБРАБОТЧИКИ ИЗМЕНЕНИЙ ===
    
    // Перерисовываем при изменении количества сторон
    onSidesChanged: shapeCanvas.requestPaint()
    
    // Перерисовываем при изменении прогресса анимации
    onAnimationProgressChanged: shapeCanvas.requestPaint()
    
    // Перерисовываем при создании компонента
    Component.onCompleted: shapeCanvas.requestPaint()
}
```
## Решения Фазы 5: Динамическая загрузка
### 🟢 Базовый Loader
```qml
// BasicLoader.qml
import QtQuick 2.15

Rectangle {
    width: 400
    height: 300
    color: "#f5f5f5"  // Светлый фон
    
    // === КОМПОНЕНТ LOADER ===
    // Loader позволяет динамически загружать QML компоненты
    
    Loader {
        id: contentLoader
        anchors {
            fill: parent    // Занимает всю площадь родителя
            margins: 20     // С отступами по краям
        }
        
        // Начальный компонент для загрузки
        sourceComponent: redComponent
        
        // Обработчик успешной загрузки
        onLoaded: console.log("Компонент загружен")
        
        // Обработчик изменения состояния загрузки
        onLoadingChanged: {
            if (status === Loader.Error) console.error("Ошибка загрузки")
        }
    }
    
    // === ОПРЕДЕЛЕНИЕ КОМПОНЕНТОВ ===
    
    // Красный компонент
    Component {
        id: redComponent
        Rectangle {
            color: "red"
            radius: 10
            
            Text {
                anchors.centerIn: parent
                text: "Красный компонент"
                color: "white"
                font.pixelSize: 16
            }
        }
    }
    
    // Синий компонент
    Component {
        id: blueComponent
        Rectangle {
            color: "blue"
            radius: 10
            
            Text {
                anchors.centerIn: parent
                text: "Синий компонент"
                color: "white"
                font.pixelSize: 16
            }
        }
    }
    
    // === ПАНЕЛЬ УПРАВЛЕНИЯ ===
    
    Row {
        anchors {
            top: parent.top
            horizontalCenter: parent.horizontalCenter
            topMargin: 10
        }
        spacing: 10
        
        // Кнопка для загрузки красного компонента
        CustomButton {
            text: "Красный"
            onClicked: contentLoader.sourceComponent = redComponent
        }
        
        // Кнопка для загрузки синего компонента
        CustomButton {
            text: "Синий"
            onClicked: contentLoader.sourceComponent = blueComponent
        }
    }
}
```
### 🟡 Переключение страниц
```qml
// PageSwitcher.qml
import QtQuick 2.15

Rectangle {
    width: 500
    height: 400
    color: "#ecf0f1"
    
    // Текущая активная страница
    property string currentPage: "home"
    
    // === ГЛАВНЫЙ ЗАГРУЗЧИК СТРАНИЦ ===
    
    Loader {
        id: pageLoader
        anchors {
            fill: parent        // Занимает всю площадь
            margins: 10         // Отступы по краям
            topMargin: 50       // Больший отступ сверху для навигации
        }
        
        // Динамически выбираем компонент на основе currentPage
        sourceComponent: {
            switch (currentPage) {
                case "home": return homeComponent
                case "profile": return profileComponent
                case "settings": return settingsComponent
                case "about": return aboutComponent
                default: return homeComponent  // По умолчанию домашняя страница
            }
        }
    }
    
    // === ОПРЕДЕЛЕНИЕ КОМПОНЕНТОВ СТРАНИЦ ===
    
    // Домашняя страница
    Component {
        id: homeComponent
        Rectangle {
            color: "#3498db"  // Синий
            radius: 8
            
            Text {
                anchors.centerIn: parent
                text: "Домашняя страница"
                color: "white"
                font.pixelSize: 20
            }
        }
    }
    
    // Страница профиля
    Component {
        id: profileComponent
        Rectangle {
            color: "#2ecc71"  // Зеленый
            radius: 8
            
            Text {
                anchors.centerIn: parent
                text: "Профиль пользователя"
                color: "white"
                font.pixelSize: 20
            }
        }
    }
    
    // Страница настроек
    Component {
        id: settingsComponent
        Rectangle {
            color: "#e67e22"  // Оранжевый
            radius: 8
            
            Text {
                anchors.centerIn: parent
                text: "Настройки"
                color: "white"
                font.pixelSize: 20
            }
        }
    }
    
    // Страница "О программе"
    Component {
        id: aboutComponent
        Rectangle {
            color: "#9b59b6"  // Фиолетовый
            radius: 8
            
            Text {
                anchors.centerIn: parent
                text: "О программе"
                color: "white"
                font.pixelSize: 20
            }
        }
    }
    
    // === ПАНЕЛЬ НАВИГАЦИИ ===
    
    Row {
        anchors {
            top: parent.top
            horizontalCenter: parent.horizontalCenter
            topMargin: 10
        }
        spacing: 5
        
        // Repeater создает кнопки навигации
        Repeater {
            model: ["home", "profile", "settings", "about"]  // ID страниц
            
            CustomButton {
                // Локализованные названия для кнопок
                text: {
                    switch (modelData) {
                        case "home": return "Главная"
                        case "profile": return "Профиль"
                        case "settings": return "Настройки"
                        case "about": return "О программе"
                        default: return modelData  // Запасной вариант
                    }
                }
                
                // Подсвечиваем активную страницу
                primaryColor: currentPage === modelData ? "#2c3e50" : "#7f8c8d"
                
                // При клике меняем текущую страницу
                onClicked: currentPage = modelData
            }
        }
    }
}
```
### 🔴 Система навигации с обработкой ошибок
```qml
// NavigationSystem.qml
import QtQuick 2.15

Rectangle {
    width: 600
    height: 500
    color: "#f8f9fa"  // Очень светлый фон
    
    // === СВОЙСТВА НАВИГАЦИИ ===
    
    property string currentView: "dashboard"  // Текущее представление
    property bool isLoading: false            // Флаг загрузки
    property string lastError: ""             // Последняя ошибка
    
    // === ГЛАВНЫЙ ЗАГРУЗЧИК ===
    
    Loader {
        id: mainLoader
        anchors {
            fill: parent        // Занимает всю площадь
            margins: 10         // Базовые отступы
            topMargin: 60       // Больший отступ сверху для заголовка
        }
        
        // Обработчик изменения состояния загрузки
        onStatusChanged: {
            if (status === Loader.Loading) {
                isLoading = true    // Началась загрузка
                lastError = ""      // Сбрасываем ошибку
            } else if (status === Loader.Ready) {
                isLoading = false   // Загрузка завершена успешно
            } else if (status === Loader.Error) {
                isLoading = false   // Загрузка завершена с ошибкой
                lastError = "Не удалось загрузить компонент: " + source
                loadErrorView()     // Загружаем представление ошибки
            }
        }
    }
    
    // === ЗАГОЛОВОК ===
    
    Rectangle {
        id: header
        anchors {
            top: parent.top
            left: parent.left
            right: parent.right
        }
        height: 50
        color: "#3498db"  // Синий заголовок
        
        Text {
            anchors.centerIn: parent
            text: "Навигационная система"
            color: "white"
            font.pixelSize: 18
            font.bold: true
        }
    }
    
    // === ПАНЕЛЬ НАВИГАЦИИ ===
    
    Rectangle {
        id: navPanel
        anchors {
            top: header.bottom
            left: parent.left
            right: parent.right
        }
        height: 40
        color: "#34495e"  // Темно-синий
        
        Row {
            anchors.centerIn: parent
            spacing: 15
            
            // Кнопки навигации с иконками
            NavButton {
                text: "Дашборд"
                icon: "📊"
                isActive: currentView === "dashboard"
                onClicked: loadView("dashboard", "DashboardView.qml")
            }
            
            NavButton {
                text: "Профиль"
                icon: "👤" 
                isActive: currentView === "profile"
                onClicked: loadView("profile", "ProfileView.qml")
            }
            
            NavButton {
                text: "Настройки"
                icon: "⚙️"
                isActive: currentView === "settings" 
                onClicked: loadView("settings", "SettingsView.qml")
            }
            
            NavButton {
                text: "Аналитика"
                icon: "📈"
                isActive: currentView === "analytics"
                onClicked: loadView("analytics", "AnalyticsView.qml")
            }
        }
    }
    
    // === СТАТУС-БАР ===
    
    Rectangle {
        id: statusBar
        anchors {
            bottom: parent.bottom
            left: parent.left
            right: parent.right
        }
        height: 30
        color: lastError ? "#e74c3c" : (isLoading ? "#f39c12" : "#2ecc71")
        
        Text {
            anchors.centerIn: parent
            text: {
                if (lastError) return "Ошибка: " + lastError
                else if (isLoading) return "Загрузка..."
                else return "Готово"
            }
            color: "white"
            font.pixelSize: 12
        }
    }
    
    // === КОМПОНЕНТЫ ДЛЯ СТАТИЧЕСКОЙ ЗАГРУЗКИ ===
    
    Component {
        id: errorComponent
        Rectangle {
            color: "#e74c3c"  // Красный для ошибок
            radius: 8
            
            Column {
                anchors.centerIn: parent
                spacing: 10
                
                Text {
                    anchors.horizontalCenter: parent.horizontalCenter
                    text: "❌"
                    font.pixelSize: 40
                }
                
                Text {
                    anchors.horizontalCenter: parent.horizontalCenter  
                    text: "Ошибка загрузки"
                    color: "white"
                    font.pixelSize: 18
                    font.bold: true
                }
                
                Text {
                    anchors.horizontalCenter: parent.horizontalCenter
                    text: "Не удалось загрузить запрошенную страницу"
                    color: "white"
                    font.pixelSize: 12
                }
            }
        }
    }
    
    Component {
        id: loadingComponent
        Rectangle {
            color: "#f39c12"  // Оранжевый для загрузки
            radius: 8
            
            Column {
                anchors.centerIn: parent
                spacing: 15
                
                // Анимированный индикатор загрузки
                Rectangle {
                    id: spinner
                    width: 40
                    height: 40
                    radius: 20
                    color: "transparent"
                    border.color: "white"
                    border.width: 3
                    anchors.horizontalCenter: parent.horizontalCenter
                    
                    RotationAnimation on rotation {
                        from: 0
                        to: 360
                        duration: 1000
                        loops: Animation.Infinite
                    }
                }
                
                Text {
                    anchors.horizontalCenter: parent.horizontalCenter
                    text: "Загрузка..."
                    color: "white"
                    font.pixelSize: 16
                }
            }
        }
    }
    
    // === ФУНКЦИИ УПРАВЛЕНИЯ ===
    
    // Загрузка представления
    function loadView(viewName, viewPath) {
        currentView = viewName
        isLoading = true
        lastError = ""
        
        // Пытаемся загрузить внешний файл
        mainLoader.source = viewPath
    }
    
    // Загрузка представления ошибки
    function loadErrorView() {
        mainLoader.sourceComponent = errorComponent
    }
    
    // Показать индикатор загрузки
    function showLoading() {
        mainLoader.sourceComponent = loadingComponent
    }
    
    // Сброс навигации
    function resetNavigation() {
        currentView = "dashboard"
        mainLoader.source = ""
        mainLoader.sourceComponent = undefined
        lastError = ""
        isLoading = false
    }
    
    // Инициализация при создании
    Component.onCompleted: {
        loadView("dashboard", "DashboardView.qml")
    }
}

// === КОМПОНЕНТ КНОПКИ НАВИГАЦИИ ===

Rectangle {
    id: navButton
    width: 100
    height: 30
    radius: 4
    
    // Свойства
    property string text: "Кнопка"
    property string icon: ""
    property bool isActive: false
    signal clicked()
    
    // Цвет зависит от активности
    color: isActive ? "#3498db" : "transparent"
    
    // Граница для неактивных кнопок
    border.color: isActive ? "#3498db" : "#7f8c8d"
    border.width: 1
    
    Row {
        anchors.centerIn: parent
        spacing: 5
        
        // Иконка (если задана)
        Text {
            text: icon
            color: isActive ? "white" : "#bdc3c7"
            font.pixelSize: 12
            visible: icon !== ""
        }
        
        // Текст
        Text {
            text: navButton.text
            color: isActive ? "white" : "#bdc3c7"
            font.pixelSize: 12
        }
    }
    
    // Обработка кликов
    MouseArea {
        anchors.fill: parent
        cursorShape: Qt.PointingHandCursor
        onClicked: navButton.clicked()
    }
    
    // Анимация при наведении (только для неактивных)
    MouseArea {
        anchors.fill: parent
        hoverEnabled: true
        cursorShape: Qt.PointingHandCursor
        enabled: !isActive
        
        onEntered: parent.color = "#34495e"
        onExited: parent.color = "transparent"
        
        onClicked: navButton.clicked()
    }
}
```