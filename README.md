# Volna 0.2.1 для Android

Тестовая версия VPN-клиента для Android 10 и новее. Для подключения нужен собственный профиль. В этой сборке нет встроенных серверов и подписок.

## Какой файл скачать

- **[APK для ARM64](https://github.com/komokskill/volna-downloads/releases/download/v0.2.1-preview/Volna-0.2.1-arm64.apk)** подходит для большинства современных телефонов с 64-разрядным Android на ARM.
- **[APK для ARM64 и x86-64](https://github.com/komokskill/volna-downloads/releases/download/v0.2.1-preview/Volna-0.2.1-preview.apk)** пригодится для устройств с процессором x86-64 и эмуляторов.

Устанавливайте только один APK. Обе сборки подписаны тем же тестовым ключом, что и версия 0.2.0. На физическом устройстве работа VPN ещё не проверена.

## Новое в 0.2.1

- В «Настройках» заголовки групп выровнены по левому краю основного заголовка.
- В разделе «Персонализация» появился переключатель «Островок подключения». Нажмите на островок, чтобы увидеть страну, IP сервера и пинг. Нажатие на пинг обновляет измерение.
- На совместимых устройствах с Android 16 добавлена поддержка Live Updates. Вид системного индикатора зависит от прошивки и разрешений для уведомлений.
- Оптимизированы отрисовка карты, анимация кнопки и переходы между вкладками. Приложение запрашивает повышенную частоту обновления экрана, если выключена экономия энергии. Фактический FPS зависит от устройства.
- В режиме «Только выбранные» с пустым списком можно выбрать приложения перед подключением или явно переключиться на все приложения.

## Если загрузка обрывается

На [странице релиза](https://github.com/komokskill/volna-downloads/releases/tag/v0.2.1-preview) есть копия ARM64 в виде многотомного архива. Скачайте все файлы с именем `Volna-0.2.1-arm64.zip.001`, `.002` и так далее до `.011` включительно в одну папку. Каждый том весит до 8 МиБ. Повторно скачивать нужно только прерванный том.

Откройте первый том `.001` в архиваторе с поддержкой многотомных ZIP, например ZArchiver на Android или 7-Zip на Windows. Извлеките APK. Не меняйте имена частей. ZIP с названием Source code, который GitHub добавляет автоматически, для установки не нужен.

Для возобновления загрузки APK на Windows запустите в той же папке команду повторно

```powershell
curl.exe -fL -C - --retry 5 -o Volna-0.2.1-arm64.apk https://github.com/komokskill/volna-downloads/releases/download/v0.2.1-preview/Volna-0.2.1-arm64.apk
```

[Контрольные суммы SHA-256 всех файлов](https://github.com/komokskill/volna-downloads/releases/download/v0.2.1-preview/Volna-0.2.1-SHA256.txt)

## Компоненты

Тексты лицензий нативных компонентов находятся в APK в разделе `assets/licenses`. Исходные коды используемых версий доступны по ссылкам.

- [Xray-core 26.11.9](https://github.com/XTLS/Xray-core/tree/v26.11.9) · MPL 2.0
- [sing-box 1.14.9](https://github.com/SagerNet/sing-box/tree/v1.14.9) · GPL 3.0 или более новая версия с условием об имени из LICENSE
- [hev-socks5-tunnel 2.21.0](https://github.com/heiher/hev-socks5-tunnel/tree/2.21.0) · MIT
- [ZXing 3.5.3](https://github.com/zxing/zxing/tree/zxing-3.5.3) · Apache 2.0
- [Natural Earth](https://www.naturalearthdata.com/about/terms-of-use/) · карта и ориентиры стран
- [IP Geolocation by DB-IP](https://db-ip.com/db/download/ip-to-country-lite) · декабрь 2026, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Диапазоны IPv4 и IPv6 преобразованы в бинарные индексы для локального поиска.

