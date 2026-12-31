![Firefox 157+](https://img.shields.io/badge/Firefox-157%2B-FF7139?logo=firefoxbrowser&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-Only-FF7139)

# Orangefox — оранжевая тема для Firefox

Минималистичная оранжевая тема для Firefox 157: `userChrome.css` + `userContent.css`.

На панели закладок отображаются только значки, а названия закладок появляются во всплывающих подсказках при наведении.
 
## Multilanguage README:https://github.com/snowybunny/orangefox/blob/main/README.md
[![English](https://img.shields.io/badge/lang-EN-555555)](README.md)
[![Русский](https://img.shields.io/badge/lang-RU-FF7139)](README_ru.md)

## Возможности

- Оранжевая цветовая схема интерфейса вместо стандартной фиолетовой
- Компактная панель закладок: только значки, без текста
- Названия закладок во всплывающих подсказках при наведении
- Оформление внутренних страниц Firefox (`userContent.css`)
- Не требует расширений и JavaScript — только CSS

## Установка

### 1. Включите пользовательские стили

1. Откройте `about:config`
2. Найдите параметр `toolkit.legacyUserProfileCustomizations.stylesheets`
3. Установите для него значение `true`

### 2. Найдите папку профиля

Откройте `about:support` и нажмите **Открыть папку** рядом с пунктом **Папка профиля**.

Расположение по умолчанию:

| ОС | Путь |
|---|---|
| Windows | `%APPDATA%\Mozilla\Firefox\Profiles\<profile>\` |
| Linux | `~/.mozilla/firefox/<profile>/` |
| macOS | `~/Library/Application Support/Firefox/Profiles/<profile>/` |

### 3. Скопируйте файлы

Скопируйте папку `chrome` из этого репозитория в папку своего профиля Firefox.

Если папка `chrome` уже существует, добавьте файлы в неё (предварительно сделайте резервную копию имеющихся файлов).

### 4. Перезапустите Firefox

Полностью закройте Firefox и запустите его снова.
