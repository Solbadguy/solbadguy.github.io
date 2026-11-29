---
title: "Переход с Yakuake на Kitty в KDE Plasma (Wayland)"
date: 2026-11-29T05:26:36+03:00
summary: "Переход с Yakuake на Kitty"
categories: [linux]
tags: ["linux", "kitty", "kde", "wayland", "zsh", "workflow"]
draft: false

---
![kitty](kitty_post.jpg)

<!--more-->

Yakuake удобен для быстрого доступа к терминалу через горячую клавишу. Но при работе с несколькими окружениями, SSH-подключениями и большим количеством панелей его возможностей становится недостаточно.

В качестве альтернативы решил поработать в Kitty. Для выпадающего режима использую Quick Access Terminal. 

# Почему Kitty

Основные возможности, которые оказались полезны:

- **Производительность.** GPU-рендеринг при работе с большими объёмами вывода и логами.
- **Рабочие сессии.** Структура вкладок и панелей описывается в конфигурационном файле.
- **Сплиты.** Встроенное разделение терминала позволяет отказаться от tmux для большинства локальных задач.
- **Stack.** Временное разворачивание одной панели на весь экран через Alt+Z.
- **Работа с выводом.** Навигация по промптам, поиск ошибок и просмотр результата последней команды.
- **Конфигурация.** Настройки хранятся в `~/.config/kitty/` и могут версионироваться вместе с остальными dotfiles.

# Настройка

## 1. Quick Access Terminal вместо Yakuake

Первоначально выпадающий режим был реализован через собственный скрипт для KWin. Он определял монитор по положению курсора, переключал виртуальный рабочий стол и изменял геометрию окна через JavaScript API KWin и `qdbus-qt6`.

Позже от собственного механизма удалось отказаться в пользу встроенного Quick Access Terminal.

Запуск:

```bash
kitten quick-access-terminal --instance-group kitty-workspace
```

Параметр `--instance-group` задаёт отдельный экземпляр. Повторный запуск команды переключает его видимость.

Конфигурация `~/.config/kitty/quick-access-terminal.conf`:

```conf
edge center
layer overlay
background_opacity 1.0
hide_on_focus_loss no
start_as_hidden no
focus_policy exclusive
app_id kitty-quick-access

kitty_conf ~/.config/kitty/quick-access-kitty.conf
```

Для подключения основной конфигурации и рабочей сессии используется `~/.config/kitty/quick-access-kitty.conf`:

```conf
include ~/.config/kitty/kitty.conf

tab_bar_edge top
startup_session ~/.config/kitty/sessions/my-workspace.conf
```

Команда запуска назначается на глобальную комбинацию клавиш в KDE Plasma. Одно нажатие показывает терминал, повторное скрывает его.

## 2. Рабочая сессия

Структура терминала описана в `~/.config/kitty/sessions/my-workspace.conf`.

Для создания вкладок и панелей используются директивы `new_tab`, `layout` и `launch`.

Пример:

```conf
new_tab Work
layout splits

launch --title "System Info" ~/.config/kitty/scripts/run-zsh fastfetch
launch --location=vsplit --bias 30 --title "Monitor" ~/.config/kitty/scripts/run-zsh btop
launch --location=hsplit --title "Shell" ~/.config/kitty/scripts/run-zsh
```

Параметр `--location` определяет направление разделения, `--bias` задаёт пропорции панелей.

Такая конфигурация позволяет восстанавливать рабочее окружение без ручного создания вкладок и сплитов.

## 3. Запуск команд через Zsh

Для запуска команд используется собственная обёртка `run-zsh` с двумя режимами:

- Обычный запуск команды с последующим переходом в интерактивный Zsh.
- `--prefill` - предварительная подстановка команды без её выполнения.

Второй режим реализован через временный `ZDOTDIR` и механизм ZLE `print -z`.

Это позволяет подготовить команду к выполнению, проверить её и при необходимости отредактировать перед запуском.

## 4. Внешний вид

В качестве цветовой схемы используется Nord, основной шрифт - JetBrainsMono Nerd Font.

Тема подключается через `current-theme.conf`.

Основные настройки `kitty.conf`:

```conf
font_size        14.0
scrollback_lines 10000

include current-theme.conf

font_family      JetBrainsMono Nerd Font

tab_bar_edge        top
tab_bar_style       powerline
tab_powerline_style slanted
tab_title_template  "{index}: {title}"
tab_bar_min_tabs    2

background_opacity      0.98
inactive_text_alpha     0.65
dim_opacity             0.75
window_border_width     1.5pt
window_margin_width     2

cursor_shape beam
wheel_scroll_multiplier 5.0

hide_window_decorations no
```

Для обычного окна сохраняется стандартное оформление KDE. Настройки Quick Access Terminal задаются отдельно.

## 5. Горячие клавиши

Основные комбинации для управления вкладками и панелями:

| Действие | Комбинация |
|---|---|
| Новая вкладка | Ctrl+Shift+T |
| Закрыть вкладку | Alt+Q |
| Переключение вкладок | Ctrl+Shift+Left / Right |
| Перейти к вкладке 1-9 | Alt+1 ... Alt+9 |
| Создать сплит | Alt+Enter |
| Вертикальный сплит | Alt+Backslash |
| Горизонтальный сплит | Alt+Slash |
| Закрыть панель | Alt+W |
| Переключить Stack | Alt+Z |
| Навигация между панелями | Alt+Arrow |
| Изменить размер панели | Alt+Plus / Alt+Minus |

Для поиска ошибок и предупреждений:

```conf
map ctrl+shift+m toggle_marker iregex 1 \b(error|fatal|failed|exception|panic)\b 2 \b(warn|warning)\b
```

Для просмотра результата последней команды:

```conf
map ctrl+shift+g show_last_command_output
```

Размер шрифта можно менять через Ctrl+колесо мыши:

```conf
mouse_map ctrl+wheel_up   press ungrabbed,grabbed change_font_size all +1.0
mouse_map ctrl+wheel_down press ungrabbed,grabbed change_font_size all -1.0
```

# Результат

Текущая конфигурация объединяет Quick Access Terminal, управление через KDE Plasma, восстановление рабочих сессий, встроенные сплиты и собственную обёртку для запуска команд.

Основное преимущество - воспроизводимость рабочего окружения. Структура сессии, настройки терминала и вспомогательные скрипты хранятся в текстовых файлах. Их можно версионировать, переносить на другие машины и изменять независимо друг от друга.
