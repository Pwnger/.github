<div align="center">

<img src="icon.svg" width="112" alt="">

# Pwnger

**Приватный мессенджер через Tor, без учётных записей и своих серверов.**

**Русский** | [English](https://github.com/Pwnger/.github/blob/main/profile/README.md)

[Как это работает](https://github.com/Pwnger/core/blob/main/docs/architecture.ru.md) · [Сравнение](https://github.com/Pwnger/core/blob/main/docs/comparison.ru.md) · [Ограничения](https://github.com/Pwnger/core/blob/main/docs/limits.ru.md) · [Политика приватности](https://github.com/Pwnger/core/blob/main/PRIVACY.ru.md) · [Безопасность](https://github.com/Pwnger/core/blob/main/SECURITY.md)

</div>

---

Ваше устройство — служба в сети Tor, и сообщения идут прямо от одного устройства к другому. Личность — это 24 слова, созданные на устройстве: ни номера телефона, ни почты. Без интернета сообщения идут по Wi-Fi и Bluetooth, через людей рядом.

## Как это работает

<p align="center"><img src="protocol.ru.svg" width="820" alt="Путь сообщения"></p>

## Главное

- **Гибридное шифрование.** ML-KEM-1024 и ML-DSA-87 вместе с P-384, AES-256-GCM и SHA-384. Ключи обновляются по ходу переписки.
- **Только Tor.** Клиент Tor — [arti](https://gitlab.torproject.org/tpo/core/arti), он встроен. Своё состояние он на диск не пишет: в зашифрованной базе остаются только выбранные входные узлы. Для сетей с блокировкой есть готовые мосты, можно добавить и свои.
- **Ни учётных записей, ни серверов проекта.** Ни у кого нет списка, кто с кем переписывается; о чём ещё можно догадаться по времени обмена, сказано в [Ограничениях](https://github.com/Pwnger/core/blob/main/docs/limits.ru.md). Почтовый ящик на то время, пока вас нет в сети, заводят по желанию. Он работает на вашем компьютере с Linux.
- **Работает без интернета.** Сообщения идут через чужие телефоны: прочесть их те не могут, но видят адрес, на который идёт каждое.
- **Текст, голосовые, фото, видео, файлы до 256 МБ, места на карте, истории, списки с отметками, стикеры и их наборы, группы до 32 человек, каналы.**
- **Перевод на самом устройстве.** Сообщения на 59 языках, и ничто не покидает устройство.
- **Просмотр один раз, исчезающие сообщения, скрытые чаты, пароль под принуждением, зашифрованная резервная копия.**

## Репозитории

| Система | Репозиторий | Что это |
|---|---|---|
| **Android** | [android-client](https://github.com/Pwnger/android-client) | APK для Android 10 и новее |
| **Linux** | [linux-client](https://github.com/Pwnger/linux-client) | deb, rpm, AppImage, Flatpak, Snap для x86_64 и aarch64; окно, в том числе для телефонов, и консоль |
| **Windows** | [windows-client](https://github.com/Pwnger/windows-client) | установщики для x64 (Windows 10 1809 и новее) и Arm64 (Windows 11); Bluetooth пока нет |
| **macOS** | [macos-client](https://github.com/Pwnger/macos-client) | dmg для Apple silicon, macOS 15 и новее; Bluetooth пока нет |
| **iOS** | [ios-client](https://github.com/Pwnger/ios-client) | в работе |
| **Ядро** | [core](https://github.com/Pwnger/core) | протокол, шифрование, сеть |
| **Ящик** | [core, руководство](https://github.com/Pwnger/core/blob/main/docs/mailbox.ru.md) | хранит почту, пока вы не в сети, на вашем компьютере с Linux |
| **Стикеры** | [stickers](https://github.com/Pwnger/stickers) | [страница](https://pwnger.github.io/stickers/), которая делает наборы стикеров из фото, GIF и видео |

> [!IMPORTANT]
> Внешнего аудита безопасности не было. Не полагайтесь на Pwnger там, где из-за ошибки может пострадать человек.
