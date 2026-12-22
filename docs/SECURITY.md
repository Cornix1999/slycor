# Проверка загрузки / Verify a download

Скачайте Setup или Portable из [официального релиза](https://github.com/Cornix1999/slycor/releases/latest). Для версии 0.3.1 откройте PowerShell в папке загрузки и выполните строку для своего файла.

Download Setup or Portable from the official release. For 0.3.1, open PowerShell in the download folder and run the matching command.

```powershell
Get-FileHash .\SLYCOR_Setup_0.3.1.exe -Algorithm SHA256
Get-FileHash .\SLYCOR_Portable_0.3.1.zip -Algorithm SHA256
```

Сравните все 64 символа с [SHA-256 для 0.3.1](SLYCOR_0.3.1_SHA256SUMS.txt). Регистр букв не важен. При несовпадении не запускайте файл. Совпадение подтверждает соответствие файла опубликованной сумме. Установщик без сертификата Windows Code Signing может вызвать предупреждение SmartScreen.

Compare all 64 characters with the matching entry, ignoring letter case. Do not run a mismatched file. A match confirms file integrity against the published hash. Windows may warn about the unsigned installer.

## Обращения / Reports

В публичных [Issues](https://github.com/Cornix1999/slycor/issues) указывайте версию, шаги и результат. Уберите из снимков и журналов личные данные. Не публикуйте детали уязвимостей, cookies, QR-коды и коды Steam Guard.

For public bug reports, include the version, steps and result. Redact personal data. Keep vulnerability details, session cookies, QR codes and Steam Guard codes private.

[Данные и вход / Privacy](PRIVACY.md) · [SLYCOR](../README.md)
