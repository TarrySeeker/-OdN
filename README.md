# Каталог

Статический одностраничный каталог для GitHub Pages.

## Просмотр локально

Откройте `index.html` в браузере или используйте локальный сервер:

```bash
# Python 3
python -m http.server 8000

# npx
npx serve .
```

## Публикация на GitHub Pages

1. Создайте репозиторий на GitHub.
2. Загрузите в него папку с файлами: `index.html`, папка `assets/`.
3. В настройках репозитория: **Settings → Pages**.
4. В **Source** выберите **Deploy from a branch**.
5. В **Branch** выберите `main` (или `master`) и папку `/ (root)`.
6. Сохраните. Сайт будет доступен по адресу `https://<username>.github.io/<repo>/`.

## Структура

- `index.html` — главная страница (обязательна для GitHub Pages).
- `assets/` — стили, скрипты и прочие ресурсы.
