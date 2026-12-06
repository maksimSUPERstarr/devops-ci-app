# devops-ci-app

Учебное Flask-приложение для практической работы № 10.

CI: Pylint → pytest → Docker build → smoke-test → GHCR.

- Эндпоинт проверки: `/health`.
- Образ: `ghcr.io/maksimsuperstarr/devops-ci-app`.
- Основной workflow: `.github/workflows/ci.yml`.

Pull Request запускает проверки и smoke-test. Публикация тегов полного SHA и `latest` выполняется только при push в `main`.
