<div align="center">
  <img src="./assets/alisa.png" width="92" height="92" alt="">
  <h1>АЛИСА VPN</h1>
  <p>Приложения для компьютера, телефона и телевизора</p>
  <p>
    <a href="https://github.com/2kproy/alisa-vpn-releases/releases">Все версии</a> ·
    <a href="#install">Установка</a> ·
    <a href="#verify">Проверка файла</a> ·
    <a href="#help">Поддержка</a>
  </p>
</div>

## Android и Android TV

[0.1.0 Preview 3](https://github.com/2kproy/alisa-vpn-releases/releases/tag/android-v0.1.0-preview.3) · Android 7.0 и новее · Нужна подписка АЛИСА VPN

**[Скачать для большинства телефонов · ARM64 · 26,6 МБ](https://github.com/2kproy/alisa-vpn-releases/releases/download/android-v0.1.0-preview.3/ALISA-VPN-0.1.0-preview.3-arm64-v8a.apk)**

[Скачать универсальный APK · 100,8 МБ](https://github.com/2kproy/alisa-vpn-releases/releases/download/android-v0.1.0-preview.3/ALISA-VPN-0.1.0-preview.3-universal.apk) для планшетов, телевизоров и телефонов с ARM64, ARMv7, x86 или x86_64. Если не знаете архитектуру, выбирайте универсальный файл.

**Обновление с Preview 1 или 2** — установите новый APK поверх предыдущего и нажмите «Обновить серверы». В этой версии клиент проверяет доступность узлов группы до запуска туннеля и учитывает ограничения старых подписок.

> Это тестовый выпуск. Подключение на физических устройствах ещё проверяется. Пока не используйте Preview для чувствительного трафика.

<p align="center">
  <img width="29%" src="./assets/android-home.png" alt="Главный экран с кнопкой подключения">
  &nbsp;
  <img width="29%" src="./assets/android-servers.png" alt="Выбор сервера и избранное">
  &nbsp;
  <img width="29%" src="./assets/android-import.png" alt="Добавление подписки по ссылке или QR-коду">
</p>

<a id="install"></a>
## Первый запуск

1. Скачайте один APK и установите **ALISA VPN Preview**. Приложение может работать рядом с основной версией.
2. Выберите **Добавить подписку**. Вставьте ссылку либо нажмите **Прочитать QR**. На компьютере откройте **Личный кабинет → Подключить телефон**.
3. Подтвердите загрузку списка, выберите сервер и нажмите **Подключить**. Для первого подключения потребуется разрешение Android на создание VPN.

На телевизоре используйте стрелки пульта и кнопку подтверждения. Для подключения по ссылке камера не нужна. Одновременно устанавливать оба файла не требуется.

## Другие платформы

Здесь появятся проверенные версии для Mac, iPhone, iPad, Apple TV, Windows и Linux. Подписаться на новые выпуски можно через **Watch → Custom → Releases**.

Автоматические архивы **Source code** на GitHub содержат только материалы этой страницы. Для установки используйте файлы приложения в разделе **Assets**.

<a id="verify"></a>
## Проверка файла

Сравните SHA-256 своего APK с [контрольными суммами выпуска](https://github.com/2kproy/alisa-vpn-releases/releases/download/android-v0.1.0-preview.3/SHA256SUMS.txt). Если суммы не совпадают или система предупреждает о несовместимой подписи, остановите установку.

<details>
<summary>Проверка на компьютере и сертификат Preview</summary>

Вместо `FILE` укажите путь к скачанному APK.

| Система | Команда |
| --- | --- |
| Windows · PowerShell | `Get-FileHash -Algorithm SHA256 -LiteralPath ".\FILE"` |
| macOS | `shasum -a 256 "./FILE"` |
| Linux | `sha256sum "./FILE"` |

Идентификатор приложения — `ru.alisavpn.client.preview`. Отпечаток SHA-256 сертификата Preview

```text
55ae9b77caffd2a3298dc1db4b710bb5a322c186d37ee199e0d51a219077d1d7
```

</details>

<a id="help"></a>
## Поддержка

На компьютере откройте **Меню → Поддержка**. Укажите модель устройства, систему, версию приложения и шаги для повторения проблемы.

Не публикуйте ссылку или QR-код подписки, пароли, чеки и журналы. По ссылке подписки можно получить доступ к вашему подключению.
