# Currency Pocket

Простой Android-конвертер на Kotlin и Jetpack Compose. Поддерживает EUR, RUB, USD, KZT, BTC, TON и BYN.

## Источники курсов
- Фиатные валюты: ежедневные данные Центрального банка РФ через cbr-xml-daily.ru.
- Bitcoin и Toncoin: рыночная цена CoinGecko в USD, пересчитанная в RUB по курсу USD/RUB.

У криптовалют нет официального курса центрального банка. Котировки могут иметь задержку и зависеть от доступности API.

## Сборка APK через GitHub Actions
1. Загрузи содержимое проекта в корень репозитория `CurrencyPocket` и сделай commit в ветку `main`.
2. Открой вкладку **Actions**.
3. Если GitHub попросит включить Actions, подтверди.
4. Открой запуск **Build Android APK** и дождись завершения.
5. Внизу страницы запуска найди **Artifacts** и скачай `CurrencyPocket-debug`.
6. Распакуй ZIP на телефоне — внутри будет `app-debug.apk`.

Для локальной сборки открой проект в Android Studio и запусти `assembleDebug`.
