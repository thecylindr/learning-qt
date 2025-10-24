# План обучения Qt/QML для разработки современных приложений

## Введение
Этот план охватывает ключевые аспекты *Qt Quick (QML)* для создания красивых и производительных кроссплатформенных приложений. Упор делается на понимание архитектуры, оптимизацию и современные практики.

---

## 📚 Фаза 1: Основы QML

### 1.1 Базовые элементы
```qml
// Изучите основные визуальные элементы
Rectangle {
    width: 100
    height: 100
    color: "steelblue"
    radius: 10  // Закругленные углы
    border { 
        color: "black"; 
        width: 2 
    }
    
    // Тень для глубины
    layer.enabled: true
    layer.effect: DropShadow {
        transparentBorder: true
        horizontalOffset: 3
        verticalOffset: 3
        radius: 8.0
        samples: 17
        color: "#80000000"
    }
}
```
Что практиковать:
* Создание простых фигур
* Работа с цветами (HEX, named colors, Qt.rgba())
* Градиенты (LinearGradient, RadialGradient)
* Эффекты тени и свечения

### 1.2 Система свойств (Properties)
```qml
Item {
    // Базовые свойства
    property int counter: 0                    // Целочисленное свойство
    property string userName: "John"          // Строковое свойство  
    property color backgroundColor: "#f0f0f0" // Цветовое свойство
    property bool isActive: false             // Булево свойство
    property real opacityValue: 0.5           // Вещественное число
    
    // Сложные свойства
    property list<Rectangle> rectList         // Список объектов
    property var complexObject: ({ "x": 10, "y": 20 }) // JavaScript объект
    property url imageSource: "images/icon.png" // Ссылка на ресурс
    
    // Свойства только для чтения
    readonly property string appVersion: "1.0.0"
    
    // Свойства-алиасы (связывают с свойствами других элементов)
    property alias childWidth: childRect.width
}
```
## 🎨 Фаза 2: Компоновка и позиционирование

### 2.1 Контейнеры компоновки
```qml
Row {
    spacing: 5                    // Расстояние между элементами
    anchors.centerIn: parent      // Выравнивание по центру родителя
    
    // Автоматическое расположение в строку
    Rectangle { color: "red"; width: 50; height: 50 }
    Rectangle { color: "green"; width: 50; height: 50 }
    Rectangle { color: "blue"; width: 50; height: 50 }
}

Column {
    spacing: 10
    anchors.horizontalCenter: parent.horizontalCenter
    
    // Аналогично Row, но вертикально
    Rectangle { color: "red"; width: 50; height: 50 }
    Rectangle { color: "green"; width: 50; height: 50 }
}

Grid {
    columns: 2      // Количество колонок
    rows: 2         // Количество строк
    spacing: 5
    
    Rectangle { color: "red"; width: 50; height: 50 }
    Rectangle { color: "green"; width: 50; height: 50 }
    Rectangle { color: "blue"; width: 50; height: 50 }
    Rectangle { color: "yellow"; width: 50; height: 50 }
}
```
### 2.2 Привязки (Anchors)
```qml
Rectangle {
    id: mainRect
    width: 200; height: 200
    color: "lightgray"
    
    // Элемент привязан к верхней части с отступами
    Rectangle {
        id: header
        anchors {
            top: parent.top
            left: parent.left
            right: parent.right
            margins: 10        // Общий отступ со всех сторон
        }
        height: 50
        color: "blue"
    }
    
    // Элемент между header и footer
    Rectangle {
        id: content
        anchors {
            top: header.bottom
            bottom: footer.top
            left: parent.left
            right: parent.right
            topMargin: 5
            bottomMargin: 5
        }
        color: "white"
    }
    
    // Элемент в нижней части
    Rectangle {
        id: footer
        anchors {
            bottom: parent.bottom
            left: parent.left
            right: parent.right
            margins: 10
        }
        height: 40
        color: "green"
    }
}
```
## ⚙️ Фаза 3: Интерактивность и события
### 3.1 MouseArea - обработка мыши
```qml
Rectangle {
    width: 100; height: 100
    color: "lightblue"
    
    MouseArea {
        anchors.fill: parent
        hoverEnabled: true  // Включает отслеживание движения мыши без нажатия
        
        // Основные обработчики событий мыши
        onClicked: {
            console.log("Клик по элементу!");
            parent.color = "green";
        }
        
        onPressed: {
            console.log("Кнопка мыши нажата");
            parent.scale = 0.9;  // Эффект нажатия
        }
        
        onReleased: {
            console.log("Кнопка мыши отпущена"); 
            parent.scale = 1.0;
        }
        
        onDoubleClicked: {
            console.log("Двойной клик!");
            parent.color = "red";
        }
        
        onEntered: {
            console.log("Курсор вошел в область элемента");
            parent.border.width = 2;
        }
        
        onExited: {
            console.log("Курсор вышел из области элемента");
            parent.border.width = 0;
        }
        
        // Отслеживание позиции курсора
        onPositionChanged: {
            console.log("Позиция курсора:", mouse.x, mouse.y);
        }
    }
}
```

### 3.2 Создание продвинутых кастомных кнопок
```qml
// Пример сложной кнопки закрытия с анимациями и состоянием hover
Rectangle {
    id: closeMessageButton
    width: 20
    height: 20
    radius: width / 2  // Делаем идеальный круг (радиус = половина ширины)
    
    // Динамическое изменение цвета в зависимости от состояния
    color: closeMessageMouseArea.containsMouse ? messageContainer.border.color : "transparent"
    
    // Плавная анимация изменения цвета
    Behavior on color {
        ColorAnimation { duration: 200 }
    }
    
    // Позиционирование в правом верхнем углу родителя
    anchors {
        top: parent.top
        right: parent.right
        margins: 4  // Отступ от краев родителя
    }

    // Текст кнопки (символ крестика)
    Text {
        anchors.centerIn: parent  // Точное центрирование в родителе
        text: "×"  // Символ умножения/крестика
        color: closeMessageMouseArea.containsMouse ? "white" : messageContainer.border.color
        font.pixelSize: 14
        font.bold: true
        
        // Анимация изменения цвета текста
        Behavior on color {
            ColorAnimation { duration: 200 }
        }
    }

    // Область для взаимодействия с мышью
    MouseArea {
        id: closeMessageMouseArea
        anchors.fill: parent  // Занимает всю площадь кнопки
        hoverEnabled: true   // Включаем отслеживание наведения
        cursorShape: Qt.PointingHandCursor  // Меняем курсор при наведении
        
        onClicked: {
            console.log("Закрытие сообщения");
            showingMessage = false;
            messageText = "";
        }
        
        // Можно добавить дополнительные обработчики
        onPressed: {
            parent.scale = 0.8;
        }
        
        onReleased: {
            parent.scale = 1.0;
        }
    }
}
```
### 3.3 Универсальная переиспользуемая кнопка
```qml
Rectangle {
    id: buttonRoot
    width: 120
    height: 40
    radius: 5
    
    // Настраиваемые свойства
    property string buttonText: "Кнопка"
    property color normalColor: "#3498db"
    property color hoverColor: "#2980b9" 
    property color pressedColor: "#21618c"
    property color textColor: "white"
    
    // Сигналы, которые может испускать кнопка
    signal clicked()
    signal pressed()
    signal released()
    
    color: {
        if (buttonMouseArea.pressed) return pressedColor;
        else if (buttonMouseArea.containsMouse) return hoverColor;
        else return normalColor;
    }
    
    // Анимация изменения цвета
    Behavior on color {
        ColorAnimation { duration: 150 }
    }
    
    // Текст кнопки
    Text {
        anchors.centerIn: parent
        text: buttonText
        color: textColor
        font { pixelSize: 14; bold: true }
    }
    
    // Тень для кнопки
    layer.enabled: true
    layer.effect: DropShadow {
        transparentBorder: true
        horizontalOffset: 2
        verticalOffset: 2
        radius: 5
        samples: 11
        color: "#40000000"
    }
    
    MouseArea {
        id: buttonMouseArea
        anchors.fill: parent
        hoverEnabled: true
        cursorShape: Qt.PointingHandCursor
        
        onClicked: {
            buttonRoot.clicked();  // Испускаем сигнал
        }
        
        onPressed: {
            buttonRoot.scale = 0.95;
            buttonRoot.pressed();
        }
        
        onReleased: {
            buttonRoot.scale = 1.0; 
            buttonRoot.released();
        }
    }
}
```
### 3.4 Использование кастомной кнопки
```qml
CustomButton {
    buttonText: "Сохранить"
    normalColor: "#27ae60"
    hoverColor: "#219955"
    pressedColor: "#1e8449"
    
    onClicked: {
        console.log("Кнопка 'Сохранить' нажата");
        saveData();
    }
}
```
### 3.5 Сигналы и обработчики (Signals & Handlers)
```qml
Item {
    id: signalExample
    
    // Объявление пользовательского сигнала
    signal userLoggedIn(string username, int userId, bool isAdmin)
    signal dataLoaded(var data)
    signal errorOccurred(string errorMessage)
    
    // Обработчики пользовательских сигналов
    onUserLoggedIn: (name, id, admin) => {
        console.log(`Пользователь ${name} (ID: ${id}) вошел в систему`);
        console.log("Администратор:", admin);
        updateUserInterface();
    }
    
    onDataLoaded: (jsonData) => {
        console.log("Данные загружены:", JSON.stringify(jsonData));
        processData(jsonData);
    }
    
    onErrorOccurred: (message) => {
        console.error("Ошибка:", message);
        showErrorMessage(message);
    }
    
    // Встроенные сигналы элемента
    onWidthChanged: {
        console.log("Ширина изменилась на:", width);
        recalculateLayout();
    }
    
    onHeightChanged: console.log("Высота изменилась на:", height)
    
    // Функция для вызова сигналов
    function performLogin() {
        // Эмулируем успешный вход
        userLoggedIn("Иван Иванов", 12345, true);
    }
    
    function loadExampleData() {
        dataLoaded({ "items": [1, 2, 3], "total": 3 });
    }
    
    function simulateError() {
        errorOccurred("Соединение с сервером потеряно");
    }
}
```
## 🕒 Фаза 4: Динамическое поведение
### 4.1 Таймеры и анимации
```qml
Item {
    property int animatedValue: 0
    
    Timer {
        interval: 1000  // 1 секунда
        running: true
        repeat: true
        onTriggered: animatedValue += 10
    }
    
    Behavior on animatedValue {
        NumberAnimation { 
            duration: 500 
            easing.type: Easing.InOutQuad
        }
    }
}
```
### 4.2 Состояния и переходы
```qml
Rectangle {
    id: rect
    width: 100; height: 100
    
    states: [
        State {
            name: "state1"
            PropertyChanges { target: rect; color: "red" }
        },
        State {
            name: "state2" 
            PropertyChanges { target: rect; color: "blue" }
        }
    ]
    
    transitions: [
        Transition {
            from: "*"; to: "*"
            ColorAnimation { duration: 300 }
        }
    ]
}
```
### 4.3 Состояние и переходы
```qml
Item {
    id: animationExample
    width: 200; height: 200
    
    property int animatedValue: 0
    property real rotationAngle: 0
    property real targetX: 0
    property real targetY: 0
    
    // Таймер для периодических действий
    Timer {
        id: valueTimer
        interval: 1000  // 1 секунда
        running: true   // Запускается автоматически
        repeat: true    // Повторять бесконечно
        
        onTriggered: {
            animatedValue += 10;
            console.log("Таймер сработал, значение:", animatedValue);
            
            // Меняем направление каждые 5 секунд
            if (animatedValue % 50 === 0) {
                rotationAngle += 45;
            }
        }
    }
    
    // Таймер для одноразового действия
    Timer {
        id: delayedTimer
        interval: 3000  // 3 секунды
        running: false
        repeat: false
        
        onTriggered: {
            console.log("Задержка завершена!");
            startMainAnimation();
        }
    }
    
    // Анимация изменения числового свойства
    Behavior on animatedValue {
        NumberAnimation { 
            duration: 500  // Продолжительность в миллисекундах
            easing.type: Easing.InOutQuad  // Тип сглаживания
        }
    }
    
    // Анимация вращения
    Behavior on rotationAngle {
        RotationAnimation { 
            duration: 1000
            direction: RotationAnimation.Clockwise
        }
    }
    
    // Анимированный прямоугольник
    Rectangle {
        id: animatedRect
        width: 50; height: 50
        color: "red"
        radius: 5
        
        x: targetX
        y: targetY
        rotation: rotationAngle
        
        // Поведение для плавного перемещения
        Behavior on x { NumberAnimation { duration: 800; easing.type: Easing.OutBack } }
        Behavior on y { NumberAnimation { duration: 800; easing.type: Easing.OutBack } }
    }
    
    // Запуск перемещения по клику
    MouseArea {
        anchors.fill: parent
        onClicked: {
            targetX = Math.random() * (parent.width - animatedRect.width);
            targetY = Math.random() * (parent.height - animatedRect.height);
        }
    }
    
    function startDelayedAction() {
        console.log("Запуск отложенного действия...");
        delayedTimer.start();
    }
    
    function startMainAnimation() {
        valueTimer.restart();
    }
}
```

## 🔄 Фаза 5: Динамическая загрузка
### 5.1 Компонент Loader
```qml
Loader {
    id: pageLoader
    anchors.fill: parent
    
    // Статическая загрузка
    sourceComponent: comp1
    
    // Динамическая загрузка
    function loadNewPage() {
        source = "NewPage.qml"
    }
}

Component {
    id: comp1
    Rectangle { color: "green" }
}
```
### 5.2 Динамическая загрузка
```qml
Item {
    id: loaderExample
    width: 400; height: 300
    
    // Свойство для отслеживания текущей страницы
    property string currentPage: "home"
    
    // Основной загрузчик контента
    Loader {
        id: contentLoader
        anchors {
            fill: parent
            margins: 10
        }
        
        // Можно установить источник загрузки напрямую
        // source: "HomePage.qml"
        
        // Или через sourceComponent для лучшего контроля
        sourceComponent: {
            switch (currentPage) {
                case "home": return homeComponent;
                case "settings": return settingsComponent;
                case "profile": return profileComponent;
                default: return homeComponent;
            }
        }
        
        // Обработчики состояний загрузчика
        onLoaded: {
            console.log("Компонент успешно загружен:", source);
        }
        
        onLoadingChanged: {
            if (status === Loader.Error) {
                console.error("Ошибка загрузки:", source);
                loadErrorComponent();
            }
        }
    }
    
    // Компоненты для загрузки
    Component {
        id: homeComponent
        Rectangle {
            color: "lightgreen"
            Text { 
                anchors.centerIn: parent; 
                text: "Домашняя страница"; 
                font.pixelSize: 20 
            }
        }
    }
    
    Component {
        id: settingsComponent  
        Rectangle {
            color: "lightblue"
            Text { 
                anchors.centerIn: parent; 
                text: "Настройки"; 
                font.pixelSize: 20 
            }
        }
    }
    
    Component {
        id: profileComponent
        Rectangle {
            color: "lightcoral"
            Text { 
                anchors.centerIn: parent; 
                text: "Профиль"; 
                font.pixelSize: 20 
            }
        }
    }
    
    // Компонент для отображения ошибки
    Component {
        id: errorComponent
        Rectangle {
            color: "red"
            Text { 
                anchors.centerIn: parent; 
                text: "Ошибка загрузки!"; 
                color: "white";
                font.pixelSize: 16 
            }
        }
    }
    
    // Панель навигации
    Row {
        anchors {
            top: parent.top
            horizontalCenter: parent.horizontalCenter
        }
        spacing: 10
        
        CustomButton {
            buttonText: "Домой"
            onClicked: currentPage = "home"
        }
        
        CustomButton {
            buttonText: "Настройки"  
            onClicked: currentPage = "settings"
        }
        
        CustomButton {
            buttonText: "Профиль"
            onClicked: currentPage = "profile"
        }
    }
    
    // Функции для управления загрузчиком
    function loadHomePage() {
        currentPage = "home";
    }
    
    function loadSettingsPage() {
        currentPage = "settings"; 
    }
    
    function loadExternalPage(url) {
        contentLoader.source = url;
    }
    
    function loadErrorComponent() {
        contentLoader.sourceComponent = errorComponent;
    }
    
    function clearLoader() {
        contentLoader.source = "";
        contentLoader.sourceComponent = undefined;
    }
}
```
## 🎨 Фаза 6: Кастомная графика (Canvas)
### 6.1 Рисование на Canvas
```qml
Canvas {
    width: 200; height: 200
    
    onPaint: {
        var ctx = getContext("2d")
        ctx.fillStyle = "red"
        ctx.beginPath()
        ctx.arc(width/2, height/2, 50, 0, Math.PI * 2)
        ctx.fill()
    }
}
```
Оптимизация Canvas:
* Используйте requestPaint() вместо перерисовки каждый кадр
* Кэшируйте сложные пути
* Избегайте рисования в обработчиках частых событий

## ⚡ Фаза 7: Производительность и оптимизация
### 7.1 Критически важные практики
Оптимизация привязок (простое):
```qml
// Плохо - частые пересчеты
width: parent.width / 2 + someValue * 2

// Лучше - вычисляем один раз
property real optimizedWidth: parent.width / 2 + someValue * 2
width: optimizedWidth
```
Использование Item вместо Rectangle:
```qml
// Легковесная альтернатива, когда не нужна визуализация
Item {
    width: 100; height: 100
    // Не имеет цвета, только геометрия
}
```
Оптимизация привязок (подробное):
```qml
Item {
    id: optimizationExample
    width: 400; height: 300
    
    property real someValue: 50
    
    // ❌ ПЛОХО - частые пересчеты при каждом изменении
    Rectangle {
        id: badExample
        width: parent.width / 2 + someValue * 2
        height: 50
        color: "red"
    }
    
    // ✅ ХОРОШО - вычисляем один раз и переиспользуем
    property real optimizedWidth: parent.width / 2 + someValue * 2
    
    Rectangle {
        id: goodExample
        width: optimizationExample.optimizedWidth  // Используем предвычисленное значение
        height: 50
        color: "green"
        anchors.top: badExample.bottom
    }
    
    // ✅ ЛУЧШЕ - используем привязки где возможно
    Rectangle {
        id: bestExample  
        width: parent.width * 0.6  // Простая привязка эффективнее сложных вычислений
        height: 50
        color: "blue"
        anchors.top: goodExample.bottom
    }
}
```
### 7.2 Оптимизация списков
```qml
ListView {
    model: largeModel
    delegate: Rectangle {
        // Минимизируйте сложность делегатов
        // Используйте Loader для тяжелых компонентов
    }
    
    // Кэширование делегатов
    cacheBuffer: 200
}
```

## 🏗️ Фаза 8: Архитектура приложения
### 8.1 Структура проекта
```
MyApp/
├── main.qml
├── components/
│   ├── CustomButton.qml
│   └── Header.qml
├── pages/
│   ├── HomePage.qml
│   └── SettingsPage.qml
└── backend/
    ├── DataManager.js
    └── AppLogic.js
```

### 8.2 JavaScript модули
```qml
// DataManager.js
.pragma library

var appData = {}

function saveData(key, value) {
    appData[key] = value
}

function loadData(key) {
    return appData[key]
}
```
### 8.3 JavaScript модули для бизнес-логики
```qml
// backend/DataManager.js
.pragma library  // Указывает, что это библиотека (общий код)

// Глобальные переменные модуля
var appData = {};
var userSettings = {
    theme: "light",
    language: "ru",
    notifications: true
};

// Функции для работы с данными
function saveData(key, value) {
    console.log("Сохранение данных:", key, value);
    appData[key] = value;
    
    // Сохранение в локальное хранилище
    if (typeof localStorage !== 'undefined') {
        localStorage.setItem(key, JSON.stringify(value));
    }
}

function loadData(key) {
    // Сначала пробуем получить из памяти
    if (appData.hasOwnProperty(key)) {
        return appData[key];
    }
    
    // Затем из локального хранилища
    if (typeof localStorage !== 'undefined') {
        var stored = localStorage.getItem(key);
        if (stored) {
            return JSON.parse(stored);
        }
    }
    
    return null;
}

function saveUserSettings() {
    saveData("userSettings", userSettings);
}

function loadUserSettings() {
    var settings = loadData("userSettings");
    if (settings) {
        userSettings = settings;
    }
    return userSettings;
}

// Функция для форматирования данных
function formatUserName(firstName, lastName, middleName) {
    if (!firstName && !lastName) return "Неизвестный пользователь";
    
    var parts = [];
    if (lastName) parts.push(lastName);
    if (firstName) parts.push(firstName);
    if (middleName) parts.push(middleName);
    
    return parts.join(" ");
}

// Экспортируемые функции (для использования в QML)
function initialize() {
    loadUserSettings();
    console.log("DataManager инициализирован");
}
```
### 8.4 Использование JavaScript модулей в QML
```qml
import "backend/DataManager.js" as DataManager

Item {
    id: appRoot
    
    Component.onCompleted: {
        // Инициализация менеджера данных
        DataManager.initialize();
        
        // Загрузка пользовательских настроек
        var settings = DataManager.loadUserSettings();
        applySettings(settings);
    }
    
    function saveUserProfile(userData) {
        // Сохранение данных пользователя
        DataManager.saveData("userProfile", userData);
        
        // Обновление настроек
        DataManager.userSettings.theme = userData.theme || "light";
        DataManager.saveUserSettings();
    }
    
    function loadUserProfile() {
        return DataManager.loadData("userProfile") || {};
    }
    
    function formatDisplayName(userData) {
        return DataManager.formatUserName(
            userData.firstName, 
            userData.lastName, 
            userData.middleName
        );
    }
}
```
## 🎯 Фаза 9: Продвинутые техники
### 9.1 Свойства с уведомлениями
```qml
Item {
    property int importantValue: 0
    onImportantValueChanged: {
        // Автоматически вызывается при изменении
        updateRelatedComponents()
    }
}
```
### 9.2 Привязки vs обработчиков
```qml
// Декларативная привязка (рекомендуется)
width: parent.width * 0.8

// Императивный подход (когда нужно условие)
onWidthChanged: {
    if (parent.width > 500) {
        width = parent.width * 0.8
    }
}
```