# GlassWise UI

Оформление «Стекло» из EduWise в виде отдельного набора: его можно подключить к любому сайту или расширению. Есть светлая и тёмная тема, движение спокойное. Библиотеки и сборка не нужны: это три файла.

Посмотреть всё сразу: открыть `demo.html` в браузере. Тема меняется кнопкой справа в шапке.

![GlassWise UI, светлая тема](docs/light-page.png)

## Как выглядит

| Светлая тема | Тёмная тема |
|---|---|
| ![](docs/light-page.png) | ![](docs/dark-page.png) |
| ![Кнопки](docs/light-buttons.png) | ![Кнопки](docs/dark-buttons.png) |
| ![Метки](docs/light-chips.png) | ![Метки](docs/dark-chips.png) |
| ![Списки и карточки](docs/light-lists.png) | ![Списки и карточки](docs/dark-lists.png) |
| ![Настройки](docs/light-settings.png) | ![Настройки](docs/dark-settings.png) |
| ![Поля](docs/light-fields.png) | ![Поля](docs/dark-fields.png) |

**Выпадающий список** вместо системного `<select>`:

![Меню](docs/light-menu.png)

**Окно снизу** и **уведомление с кнопкой «Вернуть»**:

![Окно снизу](docs/light-sheet.png)

![Уведомление](docs/light-toast.png)

**На телефоне** (тёмная тема):

<img src="docs/dark-mobile.png" width="320" alt="На телефоне">

## Состав

| Файл | Что внутри |
|---|---|
| `glasswise/tokens.css` | Цвета обеих тем, шрифт, скругления, тени, размеры каркаса. Только переменные. |
| `glasswise/components.css` | Компоненты: шапка, каркас «колонка слева и содержимое», кнопки, карточки, списки, метки, поля, группа настроек, переключатели, меню, окно снизу, уведомление. |
| `glasswise/glasswise.js` | Тема (как в системе, светлая или тёмная), бегунок у переключателей, мягкое появление, меню, окно, уведомление, своя полоса прокрутки, плавная прокрутка колесом. |
| `demo.html` | Образец всех компонентов. |
| `skill/glasswise-ui/` | Навык для Claude: по просьбе «оформи в стиле GlassWise» подключает файлы и соблюдает правила. |

## Подключение

1. Скопируйте папку `glasswise/` в проект.
2. В `<head>`:
   ```html
   <link rel="stylesheet" href="glasswise/tokens.css">
   <link rel="stylesheet" href="glasswise/components.css">
   <script src="glasswise/glasswise.js"></script>
   ```
3. Добавьте `<body class="gw">`. Классы компонентов начинаются с `gw-`, поэтому со стилями проекта они не пересекаются.

Если нужны только цвета, подключите один `tokens.css` и берите переменные: `var(--card)`, `var(--blue)` и так далее.

Отключить свою полосу прокрутки или плавную прокрутку можно до подключения скрипта: `<script>GW_OPTIONS = { bars: false, smooth: false }</script>`.

В расширении Chrome всё работает так же. Скрипт подключается файлом, без кода в самой странице, поэтому правила безопасности Manifest V3 не нарушаются.

## Навык для Claude Code

Скопируйте папку `skill/glasswise-ui` в `~/.claude/skills/` (для всех проектов) или в `.claude/skills/` проекта. После этого можно сказать Claude: «оформи в стиле GlassWise».

## Правила стиля

- Цвета берите только из переменных `tokens.css` и своих не заводите. Мелкие подписи делайте не светлее `--label2`.
- Сплошным синим выделяйте только главное действие на экране (`gw-btn main`). Выбранный пункт, вкладку и метку показывайте мягким голубым `--tint` с синим текстом.
- Кнопки круглые. Скругления карточек 12–14 px, тени лёгкие, разделители тонкие.
- Подписи разделов (`gw-sec`) пишите обычными буквами, без заглавных.
- Иконки делайте inline SVG, без эмодзи.
- Вместо системного `<select>` используйте кнопку `gw-dd` и `GW.menu()`, вместо флажка «да / нет» — переключатель `gw-switch`.
- Настройки собирайте группой строк (`gw-grp` > `gw-opt`). Отдельные записи (шаги, задачи) кладите в отдельные карточки (`gw-cards`).
- Движение длится 0,2–0,3 с с кривой `--ease`. Если человек попросил систему уменьшить движение, анимации выключаются сами.
- Шрифт системный: `-apple-system, "SF Pro Text", "Segoe UI Variable Text", "Segoe UI", system-ui`.

## Основные компоненты

```html
<!-- шапка -->
<header class="gw-top" data-bar-top>
  <a class="gw-brand" href="#"><i>★</i><span>Название</span></a>
  <nav class="gw-pages" data-seg="pages" data-seg-tint data-seg-pill data-seg-auto>
    <a class="on" href="#">Главная</a><a href="#">Настройки</a>
  </nav>
</header>

<!-- каркас -->
<div class="gw-layout">
  <aside class="gw-aside" data-bar>…</aside>
  <main class="gw-main">…</main>
</div>

<!-- кнопки -->
<button class="gw-btn main">Сохранить</button>
<button class="gw-btn">Отмена</button>
<button class="gw-pill tint">Мягкая</button>

<!-- вкладки с бегунком -->
<div class="gw-seg" data-seg="tabs" data-seg-auto><button class="on">Один</button><button>Два</button></div>

<!-- группа настроек -->
<div class="gw-grp">
  <label class="gw-opt"><span>Подсказки<small>пояснение</small></span><span class="gw-switch"><input type="checkbox"></span></label>
</div>
```

`data-seg-auto` сам переключает `.on` по щелчку. Если страница перерисовывает пункты сама, ставьте `.on` в коде и вызывайте `GW.seg()`.

## Скрипт

```js
GW.theme.set('dark')                 // 'auto' | 'light' | 'dark'
GW.menu(button, [{ value: 'a', label: 'Первый', on: true }, '-', { value: 'del', label: 'Удалить', danger: true }], (v) => …)
GW.sheet(document.getElementById('sheet'))   // открыть; GW.sheet.close(el) — закрыть
GW.toast('Удалено', { action: 'Вернуть', onAction: () => … })
GW.enter(el)                          // мягкое появление
```

## Лицензия

MIT, см. `LICENSE`.
