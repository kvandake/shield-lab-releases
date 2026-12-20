# ShieldLab для Mac

Мастер установки и обновления защиты гостевой macOS в VirtualBuddy.

**[Скачать ShieldLab.dmg](https://github.com/kvandake/shield-lab-releases/releases/latest/download/ShieldLab.dmg)** · [Версии и контрольные суммы](https://github.com/kvandake/shield-lab-releases/releases)

## Установка

1. Скачайте DMG, откройте его и перетащите ShieldLab в **Программы**.
2. Запустите ShieldLab на основном Mac и активируйте лицензию, полученную у администратора.
3. Подготовьте выключенную ВМ по инструкции в мастере. До изменения защиты сохраните резервную копию.
4. Выберите профиль AmneziaWG и языки гостя. Следуйте подсказкам для двух загрузок без сети.

Нужны Mac с Apple Silicon, macOS 15 или новее, Command Line Tools для Xcode, [VirtualBuddy](https://github.com/insidegui/VirtualBuddy/releases) и собственный профиль VPN. Для новой ВМ рекомендуется от 16 ГБ оперативной памяти на Mac и около 70 ГБ свободного места.

Сборка 0.9.0 подписана локально без нотариализации Apple. macOS может заблокировать запуск. В этом случае обратитесь к администратору. Не отключайте системную защиту.

Обновления загружаются вручную. В каждом релизе `ShieldLab.dmg` и файл с номером версии содержат один и тот же образ. Для проверки файла с номером версии скачайте рядом соответствующий `.sha256` и выполните `shasum -a 256 -c ShieldLab-0.9.0.dmg.sha256`, подставив нужную версию.

## Компоненты

В образе есть файл `Third-Party.txt`. Архивы исходников [AmneziaWG Tools](https://github.com/amnezia-vpn/amneziawg-tools) и [AmneziaWG Go](https://github.com/amnezia-vpn/amneziawg-go) приложены к релизу отдельно.
