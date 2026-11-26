# yogavam.com

Статический сайт для GitHub Pages. Все страницы, sitemap.xml и RSS собираются одной командой:

```
python tools/build.py
```

(нужен Pillow: `pip install pillow`)

## Новая статья

1. Добавить запись в `tools/content/articles.json`: `slug`, `title` (тег title), `h1`, `description`, `excerpt` (1–2 предложения для карточки), `date`, `updated`, `reading_time` (минуты), `topic` (`bol-v-spine`, `osanka`, `sustavy`, `zhenskoe-zdorovie`, `stress-i-dyhanie`, `metod`), `cover`, `cover_alt`, `lead` (HTML), `faq` (список пар «вопрос, ответ»). Необязательно: `cover_focus_y` (0–1, какую часть обложки оставить по высоте), `about`.
2. Текст статьи положить в `tools/content/blog/<slug>.html`: подзаголовки `<h2 id="якорь">`, из них строится оглавление.
3. Обложку положить в `assets/img/blog/<slug>/cover.jpg` (от 1600 px по ширине). Если её нет, будет нейтральная плашка.
4. Запустить `python tools/build.py`: статья появится в /blog/, в «Статьях по теме» на странице направления, в «Читайте также», sitemap и RSS.
