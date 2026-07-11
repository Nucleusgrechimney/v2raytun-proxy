[![Platform](https://img.shields.io/badge/Platform-Android%20%7C%20Android%20TV%20%7C%20iOS%20%7C%20macOS%20%7C%20Windows%20%7C%20Linux-informational.svg)](https://github.com/LXST-CODE/v2RayTun/wiki/home)
[![Android](https://img.shields.io/badge/Android-7%2B-informational.svg)](https://developer.android.com/about/versions/nougatum)
[![iOS](https://img.shields.io/badge/iOS-16%2B-informational.svg)](https://go.dev/wiki/MinimumRequirements)
[![macOS](https://img.shields.io/badge/macOS-13%2B-informational.svg)](https://go.dev/wiki/MinimumRequirements)
[![Windows](https://img.shields.io/badge/Windows-10%2B-informational.svg)](https://docs.flutter.dev/reference/supported-platforms)
[![Architecture](https://img.shields.io/badge/Architecture-x64-informational.svg)](https://go.dev/wiki/MinimumRequirements)
[![Telegram](https://img.shields.io/badge/Telegram-Community-lightgray.svg)](https://t.me/v2raytun)

# v2RayTun — мультиплатформенный клиент для Xray Core

**v2RayTun** — клиент для **Xray Core**, разработанный для управления конфигурациями, профилями и параметрами сетевого подключения. Приложение поддерживает **Android**, **Android TV**, **iOS**, **macOS**, **Windows** и **Linux**, обеспечивая единый интерфейс и одинаковые принципы работы независимо от платформы.

Клиент позволяет импортировать конфигурации и подписки, переключаться между профилями, изменять параметры подключения и управлять сетевыми настройками. Благодаря унифицированному интерфейсу работа с приложением остаётся привычной как на мобильных устройствах, так и на настольных системах.

> Репозиторий является официальным источником проекта **v2RayTun**. Здесь публикуются новые релизы, журнал изменений, документация, сведения о совместимости платформ, информация о поддерживаемых возможностях и новости разработки.

---

## Download

Загрузить актуальную версию **v2RayTun**, ознакомиться с историей изменений и получить дополнительные материалы можно через официальные ресурсы проекта:

- [GitHub Releases](https://github.com/LXST-CODE/v2RayTun/releases)
- [Telegram Releases](https://t.me/v2raytun/3)

Официальные сборки также распространяются через магазины приложений:

- [Google Play](https://play.google.com/store/apps/details?id=com.v2raytun.android)
- [App Store](https://apps.apple.com/us/app/v2raytun/id6476628951)

> [!NOTE]
> В настоящий момент приложение **v2RayTun** временно недоступно в российском регионе **App Store**.

---

## Getting Started

> [!WARNING]
> **v2RayTun** не предоставляет VPN-серверы, прокси, подписки или готовые конфигурации. Приложение предназначено исключительно для использования с **Xray Core**.

Для начала работы импортируйте собственную конфигурацию или добавьте ссылку на подписку. После этого можно управлять профилями, выбирать активное подключение и изменять параметры сети.

---

## Platform Development

Разработка **v2RayTun** выполняется отдельно для каждой поддерживаемой операционной системы. При создании каждой версии используются технологии, соответствующие особенностям конкретной платформы, что позволяет сохранить нативный пользовательский опыт и обеспечить стабильную работу приложения.

Поскольку реализации независимы, новые возможности и изменения могут становиться доступными на разных платформах в различное время.

| Platform | Implementation | Details |
|----------|----------------|---------|
| Android / Android TV | Kotlin | Общая кодовая база с адаптацией интерфейса и функциональности для Android TV |
| Windows / Linux | Flutter + Dart | Единый проект с отдельными параметрами сборки |
| iOS | Swift | Нативная реализация для экосистемы Apple |
| macOS (Apple Silicon) | Swift | Оптимизация для процессоров Apple Silicon |
| macOS (Intel) | Swift | Поддержка компьютеров Mac на базе Intel |

---

## Roadmap

Развитие **v2RayTun** отражается в разделе **Public Roadmap** на GitHub Projects.

Там публикуется информация о:

- новых возможностях;
- задачах, находящихся в разработке;
- планируемых изменениях;
- исправлениях известных ошибок;
- целях будущих релизов;
- предложениях сообщества и ходе их реализации.

---

## Feedback & Issues

Для сообщений об ошибках, предложений и обсуждения развития проекта используется раздел **GitHub Issues**.

В нём можно:

- сообщить о проблеме;
- предложить новую функцию;
- обсудить совместимость устройств;
- поделиться идеями по улучшению проекта.

Перед созданием нового **Issue** рекомендуется ознакомиться с уже существующими обращениями, чтобы избежать дублирования.

---

## Repository Language

Основным языком репозитория является **English**.

Некоторые инструкции, руководства, новости и дополнительные материалы также публикуются на русском языке.