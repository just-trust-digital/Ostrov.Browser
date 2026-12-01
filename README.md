<p align="center"><img src="assets/boatswain-transparent.png" alt="Боцман" width="180"></p>

# Остров

Остров - браузер, который  организует безопасный доступ к российским сайтам. Безопасный для вас и вашего устройства.

Работает в песочнице, на борту сертификаты Минцифры и весёлый бывалый попуга Боцман, который шарит за безопасность и готов делиться знаниями.

## Скачать тестовую версию

<!-- downloads:start -->
<p>
<a href="https://github.com/just-trust-digital/Ostrov.Browser/releases/download/v0.7.30/Ostrov-Setup-0.7.30.exe"><img src="assets/download-windows.svg" alt="Скачать для Windows" width="280" height="80"></a>
<a href="https://github.com/just-trust-digital/Ostrov.Browser/releases/download/android-v0.8.0-dev10/Ostrov-Android-0.8.0-dev10-pilot.apk"><img src="assets/download-android.svg" alt="Скачать для Android" width="280" height="80"></a>
</p>
<!-- downloads:end -->

| Устройство | Версия | Изменения |
|---|---|---|
| Windows 10/11, x64 | 0.7.30 | [Что изменилось](https://github.com/just-trust-digital/Ostrov.Browser/releases/tag/v0.7.30) |
| Android 8.0 и новее | 0.8.0-dev10 | [Что изменилось](https://github.com/just-trust-digital/Ostrov.Browser/releases/tag/android-v0.8.0-dev10) |
| Linux x86-64 с Wayland | 0.7.30 | [Скачать и установить](https://github.com/just-trust-digital/Ostrov.Browser/releases/tag/linux-v0.7.30) |

Это предварительные версии. Возможны ошибки; проверку приватности Android ещё не завершили.

### Windows

Закройте Остров и запустите установщик. Приложение устанавливается для текущего пользователя. Если WebView2 отсутствует, установщик загрузит его с сайта Microsoft; потребуется интернет.

#### Если Windows блокирует запуск

Установщик пока не подписан цифровой подписью. Windows может показать предупреждение SmartScreen «Система Windows защитила ваш компьютер» и указать «Неизвестный издатель».

Если вы скачали файл из [официальных выпусков Острова](https://github.com/just-trust-digital/Ostrov.Browser/releases) и доверяете ему:

1. Нажмите **«Подробнее»**.
2. Нажмите **«Выполнить в любом случае»**, чтобы запустить установку.

<img src="screenshots/smartscreen-run-anyway.webp" width="360" alt="Окно SmartScreen с кнопкой «Выполнить в любом случае»">

### Android

Скачайте APK и разрешите установку из выбранного источника. Обновите Android System WebView. Пакет подписан тестовым ключом, поддерживает сертификаты НУЦ. Это экспериментальная версия; совместимость с отдельными сайтами требует проверки. Камера и микрофон работают с запросом разрешения; расширения, прокси и автозаполнение паролей пока недоступны.

### Linux

Для запуска нужны два пакета Flatpak, Wayland и свой профиль VLESS TCP с REALITY. [Файлы и инструкция по установке](https://github.com/just-trust-digital/Ostrov.Browser/releases/tag/linux-v0.7.30).

[История всех версий](CHANGELOG.md).

## Сообщить об ошибке

[Создайте обращение](https://github.com/just-trust-digital/Ostrov.Browser/issues/new): укажите платформу, версию Острова, версию ОС и шаги повтора. Для Android добавьте модель устройства. Опишите ожидаемый результат и то, что произошло.

Обращения видны всем. Не прикладывайте пароли, переписку, личные документы или снимки с персональными данными.

## Проверить файл

В каждом релизе есть `SHA256SUMS.txt`. В PowerShell выполните `Get-FileHash -Algorithm SHA256 <путь-к-файлу>` и сравните результат с контрольной суммой в релизе.

В этом репозитории размещены установщики, инструкции и обращения пользователей.
