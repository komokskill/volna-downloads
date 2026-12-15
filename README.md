# Volna 0.2.2 для Android

Тестовая версия VPN-клиента для Android 10 и новее. Для подключения нужен собственный профиль.

## Скачать приложение

- **[APK для ARM64 · 84 МиБ](https://github.com/komokskill/volna-downloads/releases/download/v0.2.2-preview/Volna-0.2.2-arm64.apk)** подходит для большинства современных телефонов с 64-разрядным Android на ARM.
- [APK для ARM64 и x86-64 · 124 МиБ](https://github.com/komokskill/volna-downloads/releases/download/v0.2.2-preview/Volna-0.2.2-preview.apk) подходит также для устройств и эмуляторов x86-64.

Скачайте один APK целиком. Обновление можно установить поверх 0.2.1, тестовая подпись сохранена.

[Контрольные суммы SHA-256 обоих APK](https://github.com/komokskill/volna-downloads/releases/download/v0.2.2-preview/Volna-0.2.2-SHA256.txt)

## Новое в 0.2.2

- Системный островок работает через Live Updates на совместимых устройствах с Android 16 и новее. Островок внутри приложения убран. Вид индикатора зависит от прошивки и разрешений на уведомления.
- Плитка Volna в панели управления позволяет отключать VPN и запускать выбранный профиль. На Android 13 и новее откройте «Настройки» → «Соединение» → «Добавить плитку Volna». Плитку также можно добавить вручную через редактор панели.
- В компактном режиме исправлены отступы карточек, перенос длинных названий и расположение кнопок. Фон адаптивной иконки заполняет всю форму значка.
- «Серверы» → «+» → «Hysteria 2» открывает отдельную форму. Поддерживаются ссылки `hy2://` и `hysteria2://`, Salamander, Gecko и диапазоны портов. Задержка Hysteria 2 проверяется через HTTPS GET.

Сборка прошла автоматические тесты. Работа VPN, системного индикатора и плитки на физическом телефоне пока не проверена.

## Докачка на Windows

При обрыве связи повторите команду в той же папке.

```powershell
curl.exe -fL -C - --retry 5 -o Volna-0.2.2-arm64.apk https://github.com/komokskill/volna-downloads/releases/download/v0.2.2-preview/Volna-0.2.2-arm64.apk
```

## Компоненты

Тексты лицензий нативных компонентов находятся в APK в разделе `assets/licenses`. Исходные коды используемых версий доступны по ссылкам.

- [Xray-core 26.11.9](https://github.com/XTLS/Xray-core/tree/v26.11.9) · MPL 2.0
- [sing-box 1.14.9](https://github.com/SagerNet/sing-box/tree/v1.14.9) · GPL 3.0 или более новая версия с условием об имени из LICENSE
- [hev-socks5-tunnel 2.21.0](https://github.com/heiher/hev-socks5-tunnel/tree/2.21.0) · MIT
- [ZXing 3.5.3](https://github.com/zxing/zxing/tree/zxing-3.5.3) · Apache 2.0
- [Natural Earth](https://www.naturalearthdata.com/about/terms-of-use/) · карта и ориентиры стран
- [IP Geolocation by DB-IP](https://db-ip.com/db/download/ip-to-country-lite) · декабрь 2026, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Диапазоны IPv4 и IPv6 преобразованы в бинарные индексы для локального поиска.


