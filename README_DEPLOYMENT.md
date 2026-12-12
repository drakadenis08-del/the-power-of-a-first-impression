# README_DEPLOYMENT · публикация через GitHub и Vercel

Сайт статический: HTML, изображения и звук. Сборка (npm, фреймворки) не нужна.

## Какую папку публиковать

| Папка | Для чего | Звук |
|---|---|---|
| `01_WEB_EXPERIENCE/public_site` | **Публичная версия** для портфолио, Behance и клиентов | Без звука: файлы ElevenLabs с бесплатного тарифа не входят. Кнопка звука скрыта автоматически |
| `01_WEB_EXPERIENCE/private_test_site` | Приватный тест со звуком | Музыка и эффекты ElevenLabs. Не для публичного показа. Поисковики не индексируют (`robots.txt`, `noindex`) |

Публикуйте **только `public_site`**. Приватную версию показывайте локально или по закрытой ссылке (см. шаг 6).

## 1. Проверка на компьютере

1. Откройте терминал в папке `public_site`.
2. Выполните `python -m http.server 8000` (на Windows `py -m http.server 8000`).
3. Откройте http://localhost:8000.

Двойной клик по `index.html` не подходит: браузер не даст WebGL загрузить фото, и вместо переходов будут обычные.

## 2. Репозиторий на GitHub (через сайт, без терминала)

1. Войдите на github.com, нажмите **New repository**.
2. Имя: например `visual-psychology`. Видимость **Public** (Vercel работает и с Private). README не добавляйте.
3. **Create repository**, затем на странице репозитория **uploading an existing file**.
4. Перетащите **содержимое** папки `public_site`: `index.html`, `reels.html`, `img/`, `orig/`, `depth/`, `audio/`, `favicon.svg`, `vercel.json` и остальные файлы. Не саму папку.
5. **Commit changes**.

Через терминал (если удобнее):
```
cd public_site
git init
git add .
git commit -m "VISUAL PSYCHOLOGY public site"
git branch -M main
git remote add origin https://github.com/ВАШ_ЛОГИН/visual-psychology.git
git push -u origin main
```

## 3. Публикация на Vercel

1. Войдите на vercel.com через GitHub.
2. **Add New → Project**, выберите репозиторий `visual-psychology`, **Import**.
3. Framework Preset: **Other**. Build Command и Output Directory оставьте пустыми.
4. **Deploy**. Через минуту появится адрес вида `visual-psychology.vercel.app`.

`vercel.json` уже настроен: долгий кэш для фото и карт глубины, короткий для звука, базовые заголовки безопасности.

## 4. Open Graph после публикации

Facebook, LinkedIn и Telegram требуют абсолютный адрес картинки превью. После деплоя замените в `index.html` две строки:
```
<meta property="og:image" content="og-image.jpg">
<meta name="twitter:image" content="og-image.jpg">
```
на
```
<meta property="og:image" content="https://ВАШ-АДРЕС.vercel.app/og-image.jpg">
<meta name="twitter:image" content="https://ВАШ-АДРЕС.vercel.app/og-image.jpg">
```
и добавьте строку `<meta property="og:url" content="https://ВАШ-АДРЕС.vercel.app/">`. Сохраните, загрузите `index.html` в GitHub ещё раз, Vercel обновит сайт сам. Проверить превью можно на opengraph.xyz или в LinkedIn Post Inspector.

## 5. Свой домен (по желанию)

Vercel → проект → **Settings → Domains** → введите домен → добавьте у регистратора записи, которые покажет Vercel (A или CNAME). HTTPS включится автоматически.

## 6. Приватная версия со звуком

Вариант A (проще всего): показывайте локально, как в шаге 1, из папки `private_test_site`.
Вариант B: отдельный приватный репозиторий и отдельный проект Vercel. Включите **Settings → Deployment Protection → Vercel Authentication**: сайт откроется только вам после входа. Не давайте эту ссылку клиентам, пока звук не лицензирован.

## 7. Как добавить лицензированный звук без изменения кода

Положите файлы с точно такими именами в папку `audio/` публичной версии и загрузите в GitHub. Список имён и требования к файлам: `05_AUDIO/AUDIO_REPLACEMENT_GUIDE.md`. Кнопка звука появится сама, как только в папке будет хотя бы один файл.

## 8. После публикации проверьте

- Обложка и заголовок «Сила першого враження» видны, вступление пропускается кликом.
- Стрелки, свайп, кнопки нижней панели, клавиша F (полный экран).
- Превью ссылки в мессенджере (после шага 4).
- Страница `/reels` открывает вертикальную версию (для показа, не обязательна для портфолио).
