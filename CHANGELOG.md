# Changelog

## 1.9 (35)

### English

- New glass status-bar panel with live CPU, GPU, RAM and temperature readings and a smooth open/close animation. It has switches for FPS, HUD lock and the focused game.
- The HUD now appears and hides with a soft spring animation; load bars animate smoothly and stay crisp at any size.
- Optional mini history graphs show the last minute of a metric instead of its bar. Turn them on separately for CPU, GPU, RAM, TEMP and PWR.
- Global shortcut ⌃⌥⌘H shows or hides the HUD from any app; it can be turned off in Settings.
- Smoother switching between Settings sections; the live preview no longer shows a scroll bar.
- Lighter GPU polling and fewer interface updates when readings don’t change.

### Українська

- Нова скляна панель під іконкою в рядку меню: поточні CPU, GPU, RAM і температура, плавне відкриття й закриття, перемикачі FPS, фіксації HUD і гри у фокусі.
- HUD з’являється і ховається з м’якою пружною анімацією. Смужки навантаження рухаються плавно й лишаються чіткими за будь-якого розміру.
- Мініграфіки історії показують останню хвилину показника замість смужки. Їх можна вмикати окремо для CPU, GPU, RAM, TEMP і PWR.
- Глобальне скорочення ⌃⌥⌘H показує або ховає HUD з будь-якого застосунку. Його можна вимкнути в налаштуваннях.
- Плавніше перемикання розділів налаштувань. У живому перегляді більше немає смуги прокрутки.
- Легше опитування GPU і менше оновлень інтерфейсу, коли показники не змінюються.

## 1.8 (34)

### English

- Restored smooth 20 Hz frame-time graph updates while keeping every captured frame in the FPS statistics.
- Reduced graph overhead with reusable Core Animation layers and separate updates for the graph and FPS text.
- Building the app no longer launches an additional copy automatically.

### Українська

- Плавний графік часу кадру з оновленням 20 разів на секунду. Статистика FPS враховує кожен отриманий кадр.
- Зменшено навантаження графіка завдяки повторному використанню шарів Core Animation та окремим оновленням графіка й числових показників FPS.
- Після складання застосунок більше не запускає додаткову копію автоматично.

## 1.8 (32)

### English

- Updated the app icon with layered violet HUD panels.
- TEMP shows the hottest available CPU sensor for the detected M1–M6 generation, with each fan’s speed in RPM underneath.
- The FPS graph redraws four times per second while statistics still use every captured frame. Disabling the FPS row stops capture.
- Local builds can reuse a signing certificate so macOS can remember Screen Recording permission across updates.

### Українська

- Оновлено іконку застосунку — дві напівпрозорі фіолетові панелі HUD.
- TEMP показує найвищу температуру серед доступних датчиків CPU для відповідного покоління M1–M6. Під температурою видно оберти кожного вентилятора.
- Графік FPS оновлюється чотири рази на секунду, а статистика враховує кожен отриманий кадр. Вимкнення рядка FPS зупиняє захоплення.
- Локальні збірки можна підписувати тим самим сертифікатом, щоб macOS зберігала дозвіл на запис екрана між оновленнями.

## 1.7

### English

- Redesigned all four Settings panes in the Liquid Glass Studio style, keeping the top tab switcher.
- Settings switches now follow the macOS accent color; restored the translucent background behind the toolbar.
- Added a settings-aware HUD preview to both Metrics and Appearance, with more room in the Settings window.
- Redesigned opacity and size sliders with range labels and editable, validated percentages. Default HUD background opacity is now 100%; saved preferences are preserved.
- Aligned the memory display-mode picker with the RAM switch at the trailing edge of its settings group.
- Added a nested running-app submenu alongside application-file selection when adding games.
- Reorganized behavior settings, added Screen Recording permission status and source-specific guidance, and made default game exclusions collapsible.

### Українська

- Повністю оновлено чотири вкладки налаштувань у стилі Liquid Glass Studio зі збереженням верхнього перемикача вкладок.
- Перемикачі налаштувань тепер використовують акцентний колір macOS; відновлено напівпрозоре тло за панеллю інструментів.
- Додано перегляд HUD за поточними налаштуваннями у «Показниках» і «Зовнішньому вигляді» та збільшено простір вікна налаштувань.
- Оновлено повзунки непрозорості й розміру: підписи меж і редаговані відсотки з перевіркою значень. Типова непрозорість тла HUD — 100%; збережені параметри не перезаписуються.
- Вирівняно список режимів відображення пам’яті по правому краю групи, під перемикачем RAM.
- Під час додавання ігор можна вибрати файл застосунку або програму із вкладеного меню запущених застосунків.
- Перегруповано налаштування поведінки, додано стан дозволу запису екрана та пояснення для джерел FPS; стандартні виключення ігор можна згортати.

## 1.6

### English

- Swap usage is now added to the memory used figure in the RAM row (for example “9.8+0.8 / 16.0 GB”), and the load bar reflects the combined value.
- Added a “Memory and swap” setting to show swap as a separate addend or as a single combined total (the combined total is shown by default).

### Українська

- Обсяг використаного swap тепер додається до зайнятої пам’яті в рядку RAM (наприклад, «9.8+0.8 / 16.0 GB»), а смуга показує сумарне значення.
- Додано налаштування «Пам’ять зі свопом»: своп показується окремим доданком або одразу сумою (типово — сума).

## 1.5

### English

- Fixed clipped minimum and maximum FPS readings in the HUD when displaying long game names.

### Українська

- Виправлено обрізання мінімального й максимального FPS у HUD за довгої назви гри.

## 1.4

### English

- Moved rolling minimum and maximum FPS to a compact secondary line below the current FPS.
- Set the default HUD size to 100% (the previous 110% appearance) and expanded the size range to 50–150%.
- Refined the Settings controls with a restrained native glass appearance.
- Bug fixes and stability improvements.

### Українська

- Перенесено мінімальний і максимальний FPS у компактний додатковий рядок під поточним FPS.
- Встановлено типовий розмір HUD 100% (попередній вигляд 110%); діапазон змінено на 50–150%.
- Оновлено елементи налаштувань у стриманому нативному стилі Liquid Glass.
- Виправлення помилок і підвищення стабільності.

## 1.3

### English

- Refreshed the settings experience with four native toolbar panes and a live HUD preview.
- Improved HUD readability and appearance controls, including separately adjustable glass-background opacity.
- Kept power draw visible; battery charge is always shown, with a power-connection indicator and remaining-time details on a secondary line.
- Added default exclusions for launchers and helper processes, plus a clearer game-management view.
- Added app-menu settings and quit commands with standard keyboard shortcuts.
- Added a quick HUD-lock toggle to the menu bar extra.
- Added rolling 10-second minimum and maximum FPS readings below the FPS graph.
- Combined HUD locking and click-through behavior into one control: when locked, the HUD cannot be dragged and pointer clicks pass through it.
- Bug fixes and stability improvements.

### Українська

- Оновлено дизайн налаштувань: чотири нативні вкладки на панелі інструментів і живий попередній перегляд HUD.
- Покращено читабельність HUD і налаштування вигляду, зокрема окреме регулювання прозорості скляного тла.
- Потужність залишається видимою; відсоток заряду показується завжди, а індикатор під’єднаного живлення й орієнтовний час — додатковим рядком.
- Додано стандартні виключення для лаунчерів і службових процесів та зрозуміліший список ігор.
- Додано команди налаштувань і виходу в меню застосунку зі стандартними клавіатурними скороченнями.
- Додано швидкий перемикач фіксації HUD у меню значка в рядку меню.
- Додано мінімальний і максимальний FPS за останні 10 секунд під графіком FPS.
- Об’єднано фіксацію HUD і проходження кліків в один перемикач: у зафіксованому режимі HUD не перетягується та пропускає кліки наскрізь.
- Виправлення помилок і підвищення стабільності.


## 1.2

### English

- Added a startup animation.

### Українська

- Додано анімацію запуску застосунку.

## 1.1

### English

- Added CPU, GPU, memory, Apple Silicon temperature, system power, and battery charge/estimated time metrics.
- Added the CPU model and manufacturer icon to the CPU row.
- Added game FPS and frame-time monitoring, including average FPS, 1% low, average/max frame time, and a history graph.
- Added foreground game capture through ScreenCaptureKit and a display-compositor cadence source.
- Added automatic game detection for macOS Games, Game Mode, Steam/Epic/GOG, Wine/CrossOver, plus manual include/exclude controls.
- Added appearance and overlay controls: opacity, size, accent color, window level, position lock, and click-through.
- Added configurable refresh interval, launch at login, temperature units, and English/Ukrainian interface.
- Adopted native SwiftUI Liquid Glass styling and reduced background polling while idle.

Requires macOS 26 or later. Screen Recording permission is needed only for foreground game capture.

### Українська

- Додано показники CPU, GPU, пам’яті, температури Apple Silicon, системної потужності та заряду батареї з орієнтовним часом роботи.
- У рядку CPU показуються модель процесора та значок виробника.
- Додано моніторинг FPS і часу кадру в іграх: середній FPS, 1% low, середній/максимальний час кадру та графік історії.
- Додано захоплення активного вікна гри через ScreenCaptureKit і джерело за ритмом композитора дисплея.
- Додано автоматичне визначення ігор для macOS Games, Game Mode, Steam/Epic/GOG, Wine/CrossOver і ручне додавання/виключення застосунків.
- Додано налаштування вигляду та вікна: прозорість, розмір, колір акценту, рівень вікна, фіксація позиції та проходження кліків.
- Додано налаштування інтервалу оновлення, запуску під час входу, одиниць температури та інтерфейсу English/Українська.
- Використано нативний SwiftUI Liquid Glass і зменшено фонове опитування в режимі очікування.

Потрібна macOS 26 або новіша. Дозвіл «Запис екрана» потрібен лише для захоплення активного вікна гри.
