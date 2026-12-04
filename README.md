# cicd-portfolio

![CI/CD Lint and Deploy to GitHub Pages](https://github.com/grsamkin/cicd-portfolio/actions/workflows/deploy.yml/badge.svg)

Многостраничный сайт-портфолио разработчика (`index.html`, `projects.html`, `style.css`) с автоматической проверкой качества кода (HTML/CSS линтинг) и непрерывным развёртыванием на GitHub Pages через **GitHub Actions**.

## Возможности CI/CD-пайплайна
- Автоматическая валидация разметки `index.html` и `projects.html` с помощью **HTMLHint**.
- Автоматическая проверка синтаксиса таблицы стилей `style.css` с помощью **CSSTree Validator**.
- Автоматический деплой на GitHub Pages только при успешном прохождении всех проверок в ветке `main`.

## Опубликованный сайт
https://grsamkin.github.io/cicd-portfolio/
