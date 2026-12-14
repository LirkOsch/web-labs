# web-labs — лабораторные работы на Bootstrap

Учебные страницы по курсу «Веб-разработка»: вёрстка на сетке и компонентах Bootstrap 5.

Автор: Ощепков Владислав Николаевич, группа Д25-191-2, 1 подгруппа.

Демо: <https://lirkosch.github.io/web-labs/>

## Страницы

| Страница | Что внутри |
|---|---|
| [`index.html`](index.html) | Хаб со ссылками на обе лабораторные |
| [`portfolio.html`](portfolio.html) | Личное портфолио: hero, навыки, проекты, контакты |
| [`films.html`](films.html) | Страница фильмов ЦВТ: новинки, жанры, телеканалы |

## Что отработано

- Сетка Bootstrap: `container`, `row`, `col`, `row-cols-1 row-cols-sm-2 row-cols-lg-4`, `g-4`.
- Навбар с `navbar-expand-lg` и сворачиванием на мобильных, поиск в шапке.
- Компоненты: `card`, `badge`, `list-group`, `btn`, формы, `collapse`.
- Утилиты: отступы, цвета, `d-flex`, `min-vh-100`, `mt-auto`, тени и скругления.
- Свой `css/style.css` поверх Bootstrap: шрифт Rubik через `@font-face`, постеры с
  `aspect-ratio: 280 / 370`, градиенты жанров и превью проектов.
- Bootstrap подключён с CDN jsDelivr с проверкой целостности (`integrity`).

## Структура

```
web-labs/
├── index.html
├── portfolio.html
├── films.html
├── css/
│   └── style.css
├── fonts/
│   ├── Rubik-Regular.ttf
│   └── Rubik-Medium.ttf
└── img/
    ├── sign.png, Vector.png       — логотипы
    ├── picture.png, batman.png,   — постеры фильмов 280×370
    │   holywood.png, sluts.png
    └── 1st.png, 2x2.png, rbc.png, amedia.png — логотипы телеканалов
```

## Запуск

Открыть `index.html` в браузере или поднять локальный сервер:

```bash
python -m http.server 8000
```

и перейти на <http://localhost:8000>.

## Проверка

- HTML проходит `html-validate` без ошибок.
- Нет горизонтальной прокрутки на ширинах от 360 до 1440 px.
- Проверено в Chrome, Edge и Firefox.
