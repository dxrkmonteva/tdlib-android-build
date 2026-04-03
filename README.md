# TDLib Android Builder

Автоматическая сборка TDLib для Android ARM64 через GitHub Actions.

## Использование

1. Открой [страницу](https://dxrkmonteva.github.io/tdlib-android-build)
2. Введи GitHub токен
3. Нажми "Скомпилировать TDLib"
4. Жди ~40 минут
5. Скачай `tdlib.aar`

## Установка токена

Зайди на github.com/settings/tokens → Generate new token → выбери `repo` и `workflow`

## Структура

- `.github/workflows/build.yml` — GitHub Actions workflow
- `docs/index.html` — красивый интерфейс
