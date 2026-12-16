<div align="center">
  <img src="banner.png" alt="SLYCOR — Steam Profile Studio" width="100%" />

  <h1>⚡ SLYCOR — Steam Profile Studio</h1>

  <p><b>Красивый профиль Steam — без Photoshop и сложных настроек.</b><br />
  Create artwork, discover backgrounds and customize your Steam profile in one free Windows app.</p>

  <a href="https://github.com/Cornix1999/slycor/releases/latest"><img src="https://img.shields.io/github/v/release/Cornix1999/slycor?style=for-the-badge&amp;color=00bcd4&amp;label=version" alt="Latest version" /></a>
  <img src="https://img.shields.io/badge/Windows-10%20%2F%2011%20x64-0078D6?style=for-the-badge" alt="Windows 10 and 11 x64" />
  <img src="https://img.shields.io/badge/Freeware-Free-2e8b57?style=for-the-badge" alt="Freeware" />
  <img src="https://img.shields.io/badge/Rust%20%2B%20Tauri-Desktop-orange?style=for-the-badge" alt="Rust and Tauri" />

  <h3><a href="https://github.com/Cornix1999/slycor/releases/latest">📥 Скачать бесплатно / Download free</a></h3>
  <a href="#ru">🇷🇺 Русский</a> · <a href="#en">🇬🇧 English</a> · <a href="#security">🛡️ Безопасность / Security</a> · <a href="#community">💬 Сообщество / Community</a>
</div>

---

<a id="ru"></a>
## 🇷🇺 Описание и возможности

**SLYCOR** — бесплатная студия оформления профилей Steam. Подбирайте фоны, создавайте витрины из изображений и видео, примеряйте оформление и управляйте опубликованными работами в одной программе.

### 🎨 Каталог оформления

- Статические и анимированные фоны, поиск по названию и игре, фильтры по цвету, тематике и яркости.
- Предпросмотр без покупки, избранное, корзина оформления, цены в очках Steam и ссылки на Торговую площадку.
- Локальный каталог и кэш для повторного просмотра; перенос фонов в редактор и примерку.

<img src="preview-ui.png" alt="Каталог оформления SLYCOR v0.3.0" width="100%" />

### 🖼️ Редактор и примерка

- Импорт изображений, GIF и видео, автоматическая нарезка и оптимизация анимаций.
- Шаблоны иллюстраций, избранной иллюстрации, мастерской и аватара.
- Импорт фона по ссылке на профиль Steam, совмещение витрин с фоном.
- Отдельные вкладки «Мой профиль Steam» и «Примерка», сохранение проектов и экспорт на ПК.

<img src="preview-editor.png" alt="Редактор SLYCOR v0.3.0" width="100%" />

### 🗂️ Галерея, дизайн и удобство

- Просмотр опубликованных работ Steam, множественный выбор и управление доступными витринами.
- Цветовые темы, акцентные цвета, звуковые наборы, масштабирование интерфейса.
- Центр задач, уведомления, настройки производительности и автоматическое обновление.
- Русский и английский языки.

[Что нового в v0.3.0 → полный список изменений](https://github.com/Cornix1999/slycor/releases/tag/v0.3.0)

> [!IMPORTANT]
> **Ограничение Steam:** прежний способ загрузки изображений в витрины мастерской и скриншотов больше не работает. Подготовка и локальный экспорт файлов остаются доступны. Восстановление публикации этими способами в SLYCOR пока не подтверждено.

### 📦 Как начать

1. Откройте [Releases](https://github.com/Cornix1999/slycor/releases/latest) и скачайте Setup (установщик) или Portable (без установки).
2. Подберите фон в каталоге либо загрузите свой материал в редактор.
3. Выберите шаблон, настройте масштаб и положение изображения.
4. Проверьте результат в «Примерке», сохраните на ПК или воспользуйтесь доступной публикацией в Steam.

**Требования:** Windows 10/11 x64, Microsoft Edge WebView2 Runtime. Интернет нужен для онлайн-функций. Вход в Steam для локального редактирования и экспорта необязателен.

---

<a id="en"></a>
## 🇬🇧 Overview & features

**SLYCOR** is a free Windows studio for Steam profile customization, combining background discovery, artwork editing, profile previews and gallery management.

- **Appearance Catalog:** discover static and animated backgrounds, filter by colors and themes, preview before purchasing, save favorites and browse cached content.
- **Editor:** import images, GIFs and videos; slice artwork, optimize animations and align them with profile backgrounds.
- **Profile & Preview:** view your Steam profile separately from a customization preview; save projects and export files locally.
- **Steam Gallery:** browse published items and manage supported showcases.
- **Experience:** customizable themes, accent colors, sounds, task center, notifications and updates. Russian and English UI.

[What's new in v0.3.0](https://github.com/Cornix1999/slycor/releases/tag/v0.3.0)

> [!IMPORTANT]
> The legacy Workshop and Screenshot showcase upload method no longer works. Local editing and export remain available. Restored publishing for these showcase types has not yet been verified in SLYCOR.

### 📦 Getting started

Download the installer or no-install Portable package from [Releases](https://github.com/Cornix1999/slycor/releases/latest). Choose a background or import your artwork, adjust the template, preview the result and export it or use a supported Steam publishing option.

**Requirements:** Windows 10/11 x64 and Microsoft Edge WebView2 Runtime. Internet is required for online features. Steam sign-in is optional for local editing and export.

---

<a id="security"></a>
## 🛡️ Безопасность / Security

- Обработка изображений и экспорт выполняются на ПК; онлайн-функции используют сетевые подключения. / Image processing and export run locally; online features use network connections.
- Встроенный механизм обновления проверяет подпись и контрольную сумму установщика. / The built-in updater verifies the installer signature and checksum.
- Установщик не имеет коммерческого сертификата Windows Code Signing, поэтому SmartScreen может показать предупреждение. / Windows SmartScreen may warn because the installer does not have a commercial Windows code-signing certificate.

Скачивайте файлы из официального репозитория и проверяйте контрольные суммы. / Download from the official repository and verify file checksums.

[SHA-256 — v0.3.0](https://github.com/Cornix1999/slycor/releases/download/v0.3.0/SLYCOR_v0.3.0_SHA256SUMS.txt) · [Сообщить о проблеме / Report an issue](https://github.com/Cornix1999/slycor/issues)

---

<a id="community"></a>
## 💬 Сообщество и развитие / Community

SLYCOR продолжает развиваться. Отзывы, идеи и сообщения об ошибках помогают улучшать программу. / Feedback and bug reports help shape future releases.

- [Telegram](https://t.me/slycor_app) — новости / News
- [ВКонтакте / VK](https://vk.ru/slycor) — обсуждения / Community
- [GitHub Issues](https://github.com/Cornix1999/slycor/issues) — ошибки и предложения / Bugs and suggestions
- [Boosty](https://boosty.to/cornix) · [DonationAlerts](https://www.donationalerts.com/r/cornixen) — добровольная поддержка / Optional support

---

## 🤝 Лицензии / Credits

SLYCOR — бесплатное независимое приложение с закрытым исходным кодом. / SLYCOR is an independent, closed-source freeware application.

FFmpeg, Gifsicle, Tauri, Rust, SQLite, Microsoft Edge WebView2 и Inno Setup используются на условиях их собственных лицензий. / Third-party components are governed by their respective licenses.

[Лицензия SLYCOR / Application license](LICENSE) · [Third-party notices — v0.3.0](https://github.com/Cornix1999/slycor/releases/download/v0.3.0/SLYCOR_v0.3.0_Third_Party_Notices.zip)

Полнота соответствующих исходников распространяемых GPL-компонентов пока не подтверждена. / Completeness of the corresponding source for the distributed GPL components has not yet been verified.

SLYCOR не является продуктом Valve и не связан с Valve Corporation. / SLYCOR is not affiliated with Valve Corporation.

<div align="center"><b>SLYCOR — Create. Customize. Express yourself.</b></div>
