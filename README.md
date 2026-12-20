# cicd-static-pages

CI/CD для статического сайта (HTML + CSS + JS) с деплоем на GitHub Pages (задание из `rurewa/imfua`, DevOps/CI_CD).

## Навигация
- Сводный репозиторий решений: https://github.com/antafre/imfua-solutions
- Сводка DevOps/CI_CD: https://github.com/antafre/imfua-solutions/tree/main/DevOps/CI_CD
- Условие задания: https://github.com/rurewa/imfua/blob/main/content/DevOps/CI_CD/Pipelines/CI_CD_static_site_Deploy.md

## Что реализовано
- CI: линтинг HTML/CSS/JS (`html-validate`, `stylelint`, `eslint`)
- CD: деплой папки `public/` на GitHub Pages после успешного CI (`needs: ci`)
- Окружение `github-pages` + `actions/deploy-pages`

## Важные файлы
- Workflow: [`.github/workflows/ci-cd.yml`](./.github/workflows/ci-cd.yml)
- Сайт: [`public/index.html`](./public/index.html), [`public/style.css`](./public/style.css), [`public/script.js`](./public/script.js)

## Реальный результат
- GitHub Pages (сайт): https://antafre.github.io/cicd-static-pages/
- Успешный Actions run: https://github.com/antafre/cicd-static-pages/actions/runs/50589039606
- Actions: https://github.com/antafre/cicd-static-pages/actions
