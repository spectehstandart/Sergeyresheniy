# Sergey Spiridonov — Personal Site

Личный сайт инженера решений. Статический HTML/CSS/JS, готов к деплою на Vercel.

## Деплой на Vercel

### Вариант 1 — Через CLI
```bash
npm i -g vercel
cd spiridonov
vercel
```

### Вариант 2 — Через GitHub
1. Создайте репозиторий на GitHub и загрузите файлы
2. Зайдите на vercel.com → New Project → Import Git Repository
3. Выберите репозиторий → Deploy
4. Готово — сайт опубликован

### Вариант 3 — Drag & Drop
1. Зайдите на vercel.com/new
2. Перетащите папку `spiridonov` прямо в браузер

## Структура
```
spiridonov/
├── index.html    # Весь сайт (5 страниц, SPA)
├── vercel.json   # Конфигурация Vercel
├── .gitignore
└── README.md
```
