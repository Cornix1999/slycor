<div align="center">
  <img src="docs/assets/banner.jpg" alt="SLYCOR — Steam Profile Studio" width="100%" />
  <h1>⚡ SLYCOR — Steam Profile Studio</h1>
  <p><b>Красивый профиль Steam — без Photoshop и сложных настроек.</b><br />Create, preview and customize your Steam profile in one free Windows app.</p>
  <a href="https://github.com/Cornix1999/slycor/releases/latest"><img src="https://img.shields.io/github/v/release/Cornix1999/slycor?style=for-the-badge&amp;color=00bcd4&amp;label=version" alt="Latest version" /></a>
  <img src="https://img.shields.io/badge/Windows-10%20%2F%2011%20x64-0078D6?style=for-the-badge" alt="Windows 10/11 x64" />
  <img src="https://img.shields.io/badge/Freeware-Free-2e8b57?style=for-the-badge" alt="Freeware" />
  <img src="https://img.shields.io/badge/Rust%20%2B%20Tauri-Desktop-orange?style=for-the-badge" alt="Rust + Tauri" />
  <h3><a href="https://github.com/Cornix1999/slycor/releases/latest">📥 Скачать бесплатно / Download free</a></h3>
  <a href="#ru">🇷🇺 Русский</a> · <a href="#en">🇬🇧 English</a> · <a href="#screenshots">Скриншоты / Screenshots</a> · <a href="#security">Безопасность / Security</a> · <a href="#docs">Документация / Docs</a> · <a href="#community">Сообщество / Community</a>
</div>

---

<a id="ru"></a>
## 🇷🇺 О программе

**SLYCOR** — бесплатная независимая студия оформления профилей Steam для Windows. Создавайте иллюстрации, подбирайте фоны, примеряйте оформление и управляйте работами в одном приложении.

| Раздел | Возможности |
| --- | --- |
| 🎨 Каталог оформления | Статические и анимированные фоны, поиск, фильтры, избранное, корзина оформления, цены в очках Steam и ссылки на Торговую площадку. |
| 🖼️ Редактор | Изображения, GIF и видео, шаблоны витрин, нарезка, совмещение с фоном, оптимизация и локальный экспорт. |
| 👤 Мой профиль и примерка | Просмотр профиля Steam и предварительная оценка оформления без изменения реального профиля. |
| 🗂️ Галерея | Просмотр опубликованных работ и управление поддерживаемыми типами публикаций. |
| ⚙️ Удобство | Темы, звуки, масштабирование, уведомления, настройки производительности и автоматическое обновление. |

**Текущий стабильный выпуск: v0.3.1.** Следующая версия v0.4.0 находится в разработке. [История изменений](docs/CHANGELOG.md) · [Последний релиз](https://github.com/Cornix1999/slycor/releases/latest).

> [!IMPORTANT]
> Доступность публикации и применения витрин зависит от ограничений Steam. Восстановление прежнего способа загрузки работ мастерской и скриншотов не подтверждено для стабильного выпуска. Локальная подготовка и экспорт остаются доступны. См. [известные ограничения](docs/KNOWN_ISSUES.md).

### Как начать

1. Скачайте установщик или Portable, если он доступен, из [последнего релиза](https://github.com/Cornix1999/slycor/releases/latest).
2. Выберите фон или импортируйте изображение в редактор.
3. Настройте шаблон и проверьте результат в «Примерке».
4. Экспортируйте работу или воспользуйтесь поддерживаемой публикацией в Steam.

**Требования:** Windows 10/11 x64, Microsoft Edge WebView2 Runtime. Интернет нужен для онлайн-функций. Вход в Steam необязателен для локального редактирования и экспорта.

<a id="screenshots"></a>
## 📸 Интерфейс / Screenshots

<table>
<tr><td width="50%" align="center"><a href="docs/assets/02_catalog.webp"><img src="docs/assets/02_catalog.webp" width="100%" alt="Каталог / Catalog" /></a><br><b>Каталог / Catalog</b></td><td width="50%" align="center"><a href="docs/assets/04_editor.webp"><img src="docs/assets/04_editor.webp" width="100%" alt="Редактор / Editor" /></a><br><b>Редактор / Editor</b></td></tr>
</table>

<details>
<summary>Ещё 4 снимка / 4 more screenshots</summary>

<table>
<tr><td width="50%" align="center"><a href="docs/assets/03_background_preview.webp"><img src="docs/assets/03_background_preview.webp" width="100%" alt="Просмотр фона / Background" /></a><br><b>Просмотр фона / Background</b></td><td width="50%" align="center"><a href="docs/assets/05_profile_preview.webp"><img src="docs/assets/05_profile_preview.webp" width="100%" alt="Примерка / Preview" /></a><br><b>Примерка / Preview</b></td></tr>
<tr><td width="50%" align="center"><a href="docs/assets/07_gallery.webp"><img src="docs/assets/07_gallery.webp" width="100%" alt="Галерея / Gallery" /></a><br><b>Галерея / Gallery</b></td><td width="50%" align="center"><a href="docs/assets/08_settings.webp"><img src="docs/assets/08_settings.webp" width="100%" alt="Настройки / Settings" /></a><br><b>Настройки / Settings</b></td></tr>
</table>

</details>

<sub>На снимках v0.3.0. Нажмите для увеличения. / Screenshots from v0.3.0. Click to enlarge.</sub>

---

<a id="en"></a>
## 🇬🇧 Overview

**SLYCOR** is a free, independent Windows studio for Steam profile customization.

| Feature | Description |
| --- | --- |
| Appearance Catalog | Discover static and animated backgrounds, search, filter, save favorites and preview before purchasing. |
| Artwork Editor | Import images, GIFs and videos, slice artwork, align it with backgrounds, optimize and export locally. |
| Profile & Preview | View your Steam profile and preview customization without changing the actual profile. |
| Steam Gallery | Browse published artwork and manage supported publication types. |
| Experience | Themes, sounds, interface scaling, notifications, performance settings and automatic updates. Russian and English UI. |

**Current stable release: v0.3.1.** Version 0.4.0 is in development. [Changelog](docs/CHANGELOG.md) · [Latest release](https://github.com/Cornix1999/slycor/releases/latest).

> [!IMPORTANT]
> Publishing and showcase availability depend on Steam restrictions. Restoration of the legacy Workshop and Screenshot upload method has not been verified for the stable release. Local editing and export remain available. See [known issues](docs/KNOWN_ISSUES.md).

Download the installer or Portable package, if available, from the latest release. Import your artwork, adjust the template, preview and export it or use a supported Steam publishing option.

**Requirements:** Windows 10/11 x64, Microsoft Edge WebView2 Runtime. Internet is required for online features. Steam sign-in is optional for local editing and export.

---

<a id="security"></a>
## 🛡️ Безопасность / Security

- Обработка изображений и экспорт выполняются локально. / Image processing and export run locally.
- Авторизация нужна для функций управления аккаунтом Steam. Используйте официальную страницу входа Steam. Не передавайте пароль или коды Steam Guard другим людям. / Account management requires Steam authentication. Use the official Steam sign-in page. Never share passwords or Steam Guard codes with others.
- Встроенное обновление проверяет подпись обновления и контрольную сумму установщика. / The built-in updater verifies the update signature and installer checksum.
- Коммерческого сертификата Windows Code Signing нет, поэтому SmartScreen может показать предупреждение. / There is no commercial Windows code-signing certificate, so SmartScreen may display a warning.

[SHA-256 · 0.3.1](docs/SLYCOR_0.3.1_SHA256SUMS.txt)

Скачивайте программу только из официального репозитория и сверяйте SHA-256 с файлами соответствующего релиза. / Download only from the official repository and verify SHA-256 against the matching release files.

[Безопасность / Security](docs/SECURITY.md) · [Конфиденциальность / Privacy](docs/PRIVACY.md) · [Сообщить о проблеме / Report an issue](https://github.com/Cornix1999/slycor/issues)

<a id="docs"></a>
## 📚 Документация / Documentation

[Руководство Steam / Steam guide](https://steamcommunity.com/sharedfiles/filedetails/?id=3841406091) · [FAQ](docs/FAQ.md) · [Ограничения / Known issues](docs/KNOWN_ISSUES.md) · [Изменения / Changelog](docs/CHANGELOG.md) · [Планы / Roadmap](docs/ROADMAP.md)

<a id="community"></a>
## 💬 Сообщество / Community

[Telegram](https://t.me/slycor_app) · [ВКонтакте / VK](https://vk.ru/slycor) · [GitHub Issues](https://github.com/Cornix1999/slycor/issues)

Добровольная поддержка / Optional support: [Boosty](https://boosty.to/cornix) · [DonationAlerts](https://www.donationalerts.com/r/cornixen).

## 🤝 Лицензии / Credits

SLYCOR — бесплатное независимое приложение с закрытым исходным кодом. / SLYCOR is an independent, closed-source freeware application.

FFmpeg, Gifsicle, Tauri, Rust, SQLite, Microsoft Edge WebView2 и Inno Setup используются на условиях их собственных лицензий. / Third-party components are governed by their respective licenses.

[Лицензия / License](LICENSE) · [Права и сторонние компоненты / Rights and third-party components](docs/RIGHTS.md)

SLYCOR не является продуктом Valve и не связан с Valve Corporation. / SLYCOR is not affiliated with Valve Corporation.

<div align="center"><b>SLYCOR — Create. Customize. Express yourself.</b></div>
