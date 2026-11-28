<div align="center">

<img src="banner.png" alt="SLYCOR — Steam Showcase & Artwork Studio" width="100%" />

# ⚡ SLYCOR (Alpha v0.2.0)

**Бесплатный десктопный комбайн для нарезки витрин, конвертации видео, живой примерки 1:1 и авто-загрузки в Steam в один клик.**  
*Free, fast, and 100% local desktop studio for slicing Steam showcases, converting videos to GIF, live 1:1 profile preview, and 1-click auto-upload to Steam.*

[![Version](https://img.shields.io/github/v/release/Cornix1999/slycor?include_prereleases&style=for-the-badge&color=00e5ff&label=version)](https://github.com/Cornix1999/slycor/releases/latest)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%20%2F%2011-0078D6?style=for-the-badge&logo=windows)](https://github.com/Cornix1999/slycor/releases/latest)
[![Engine](https://img.shields.io/badge/core-Rust%20%2B%20Tauri%20v2-orange?style=for-the-badge&logo=rust)](https://github.com/Cornix1999/slycor/releases/latest)
[![License](https://img.shields.io/badge/license-Freeware%20(Closed%20Source)-lightgrey?style=for-the-badge)](#license)

### 📥 [СКАЧАТЬ АКТУАЛЬНУЮ ВЕРСИЮ SLYCOR v0.2.0 (Windows x64)](https://github.com/Cornix1999/slycor/releases/latest)

[🇷🇺 Русский](#-описание-и-возможности) • [🇬🇧 English](#-overview--features) • [🛡️ Безопасность](#️-безопасность-и-virustotal) • [📖 Инструкция](#-как-пользоваться) • [💜 Поддержать](#-дорожная-карта-и-поддержка)

</div>

---

<div align="center">
  <img src="preview-ui.png" alt="Интерфейс SLYCOR" width="95%" />
</div>

---

## 🇷🇺 Описание и возможности

**SLYCOR** — бесплатная, быстрая и полностью локальная программа для оформления профиля Steam без онлайн-конструкторов, очередей, водяных знаков и передачи ваших данных на сторонние серверы. Все релизы выходят сразу и бесплатно на GitHub.

### 🔥 Главные возможности `v0.2.0-alpha`:
* **🚀 Авто-загрузка и установка витрин в Steam в 1 клик:**
  * Встроенный 3-экранный мастер без браузера и консоли `F12`: программа сама проверяет слоты вашего профиля, загружает нарезанные фрагменты с невидимым названием (`⠀`) и сразу устанавливает витрину в профиль.
  * Переключение между **Витриной иллюстраций** и **Витриной скриншотов**, выбор конкретных рядов в **Мастерской** без затирания остальных, автоматическая установка **Аватара**, отмена очереди и сворачивание прогресса в компактный плавающий мини-виджет.
* **🎯 4 точных шаблона витрин Steam:**
  * **Иллюстрации (`Artwork`):** `506 + 100 px` с точным зазором `8 px`.
  * **Избранная иллюстрация (`Featured`):** цельный блок `630 px`.
  * **Мастерская (`Workshop`):** нарезка на `5 колонок по 150 px` (зазор `4 px`), алгоритм **«Убрать полосы с картинки»** для готовых артов и **стек на 1, 2 или 3 ряда**.
  * **Аватар (`Avatar`):** `184 × 184 px`.
* **💾 Система проектов `.slycor` и автосохранение:** рабочая сессия (включая прозрачность PNG и настройки вкладок) автоматически сохраняется локально в `IndexedDB`. Готовый проект можно сохранить в файл `.slycor` (`Ctrl+S`) и открыть позже.
* **🎬 Видео → GIF (включая 4K / HDR):** перетащите `MP4`, `WebM`, `MOV`, `AVI` или `MKV` — встроенный `FFmpeg` автоматически сконвертирует видео в плавный зацикленный GIF.
* **⚡ Многопоточная нарезка и авто-сжатие под 5 МБ:** нативный движок на **Rust + Gifsicle** режет анимацию в несколько потоков с низким приоритетом и автоматически дожимает фрагменты под лимит Steam (`< 5 МБ`).
* **🧬 Автоматический Hex-патч высоты:** при экспорте длинных витрин Мастерской автоматически патчит байты `PNG` / `GIF` для отображения на всю высоту.
* **👁️ Живой предпросмотр профиля Steam 1:1:** локальный вход через встроенный Microsoft WebView2 подгружает ваш реальный фон (включая видео-фоны), аватар, рамку, уровень, значки, друзей, группы и витрины.
* **📋 Ручной режим (F12) + RU/EN + уведомления об обновлениях:** всегда можно сохранить файлы на ПК с готовым кодом `F12` под выбранный шаблон; интерфейс полностью переведён на русский и английский языки, а в шапке автоматически появляется уведомление при выходе новых версий на GitHub.

---

## 🛡️ Безопасность и VirusTotal

Программа распространяется в виде установщика **`SLYCOR_Setup_0.2.0.exe`**. Вся обработка файлов, нарезка и авторизация в Steam происходят **исключительно локально на вашем ПК** — пароли, токены и cookie никуда не передаются.

🔍 **[Проверить SLYCOR_Setup_0.2.0.exe на VirusTotal](https://github.com/Cornix1999/slycor/releases/latest)** *(ссылка на свежий отчёт будет добавлена сразу после загрузки релиза)*

<div align="center">
  <img src="virustotal.png" alt="Отчет VirusTotal SLYCOR" width="85%" />
</div>

> **⚠️ Примечание по Windows SmartScreen и антивирусам (False Positive):**
> Поскольку это независимый бесплатный проект без коммерческого сертификата цифровой подписи (*Code Signing*), **Windows SmartScreen** может показать синее окно защиты при первом запуске, а 1–2 малоизвестных движка на VirusTotal иногда реагируют на упаковщик Inno Setup.
> * **Все ведущие антивирусы** (Kaspersky, ESET-NOD32, BitDefender, Avast, DrWeb, Windows Defender и др.) подтверждают, что файл чист (**Undetected**).
> * Чтобы запустить установщик в Windows 10/11, нажмите **«Подробнее» (More info) ➔ «Всё равно запустить» (Run anyway)**.

---

## 📖 Как пользоваться

1. Скачайте **`SLYCOR_Setup_0.2.0.exe`** со страницы [Releases](https://github.com/Cornix1999/slycor/releases/latest) и установите программу.
2. Перетащите картинку (`PNG`, `JPG`, `GIF`, `WebP`) или видео (`MP4`, `WebM`) в редактор (либо нажмите `Ctrl+V`).
3. Выберите шаблон слева (**Иллюстрации**, **Избранная**, **Мастерская** или **Аватар**) и подгоните масштаб/позицию.
4. Выберите способ публикации:
   * **Авто-загрузка в Steam (рекомендуется):** нажмите **«Авто-загрузка в Steam»**, выберите слот/ряд витрины и нажмите **«Опубликовать в Steam»** — SLYCOR сделает всё сам.
   * **Вручную на ПК:** нажмите **«Сохранить на ПК»** (`Ctrl+E`), скопируйте готовый консольный код `F12` в окне «Готово» и загрузите файлы через браузер *(если браузер блокирует вставку в консоль, введите `allow pasting` и нажмите `Enter`)*.

---

## 🇬🇧 Overview & Features

**SLYCOR** is a fast, free, and 100% local desktop tool for designing, slicing, previewing, and publishing Steam profile showcases (`Artwork`, `Screenshots`, `Featured Artwork`, `Workshop`, `Avatar`).

* **1-Click Auto-Upload to Steam:** Built-in 3-step publishing wizard inspects your Steam profile slots, uploads slices with an invisible title (`⠀`), and applies the showcase directly to your profile — no browser or `F12` console required. Includes Workshop row picker, Artwork/Screenshots switch, cancelable queue, and a floating mini-widget.
* **Pixel-Perfect Slicing & Stacking:** Supports 1, 2, or 3 stacked Workshop rows, custom gap adjustment, and automatic stripe removal for pre-sliced Workshop artworks.
* **Projects (`.slycor`) & Auto-Save:** Local `IndexedDB` session persistence (preserving PNG transparency and transform settings) plus portable `.slycor` project files.
* **Video to GIF & Multi-threaded Compression:** Built-in `FFmpeg` (including 4K/HDR fixes) + `Gifsicle` pipeline converts videos to GIF and automatically optimizes every slice to stay under Steam's **5 MB limit**.
* **1:1 Live Steam Profile Mockup:** Preview your artwork directly against your actual Steam background (static or video), avatar frame, level, badges, friends, and groups via embedded WebView2.
* **Full RU / EN Localization & Update Notifier:** Instant language switch in the About window and background GitHub release notifications.

---

## 🗺️ Дорожная карта и Поддержка

* **Текущая версия:** `v0.2.0-alpha` — Авто-загрузка в Steam, проекты `.slycor`, информер обновлений и локализация RU/EN.
* **Следующее обновление (`v0.3`):** полная пересборка мокапа 1:1 на точных сетевых данных Steam, Менеджер работ Steam (нормальное превью Hex-работ, одиночное и массовое удаление), пакетная публикация всего профиля в 1 клик и «Быстрый старт с моим фоном».
* **Дальше (`v0.4 – v1.0`):** интерактивный триммер видео, фильтры и цветокоррекция, рамки/партиклы/анимация никнейма, каталог фонов и генераторы профиля.

SLYCOR полностью бесплатен и не имеет закрытого раннего доступа — все обновления выходят открыто на GitHub. Если программа сэкономила вам время, вы можете добровольно поддержать разработку:

* 💜 **Поддержать проект на [Boosty](https://boosty.to/cornix)**
* 💛 **Разовый донат через [DonationAlerts](https://www.donationalerts.com/r/cornixen)**
* 🐛 **Сообщить о баге или предложить идею:** [GitHub Issues](https://github.com/Cornix1999/slycor/issues)

---

## 📄 License

**SLYCOR** is distributed as **Freeware (Closed Source)**.  
You are free to download, install, and use the software for personal and commercial Steam profile design. Reverse engineering, decompilation, redistribution of modified binaries, or unauthorized commercial resale of the software itself is prohibited.
