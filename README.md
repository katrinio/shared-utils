# Shared developer tooling

Набор pre-commit hooks и reusable GitHub Actions workflows для проектов.

## GitHub Actions

Reusable workflow `python-quality.yml` устанавливает зависимости через Poetry,
запускает Ruff и MyPy, а затем (по умолчанию) pytest. В вызывающем репозитории
оставьте небольшой workflow с триггерами:

```yaml
name: 🧪 Tests

on:
  push:
    branches: [main]
  pull_request:

jobs:
  quality:
    name: 🧪 Tests
    uses: katrinio/shared-utils/.github/workflows/python-quality.yml@v1.3.0
    with:
      python-version: "3.14"
      tests: true
```

`python-version` можно заменить на версию проекта; для репозитория без pytest
укажите `tests: false`. С `coverage: true` тесты выводят отчёт о покрытии `src`;
для этого в проекте нужен `pytest-cov`.
Workflow предполагает, что проект использует Poetry, Ruff, MyPy и каталог `src`.

`release.yml` запускает semantic-release с общими правилами Conventional Commits
и создаёт черновой GitHub release. Для своего проекта подключите его так:

```yaml
jobs:
  release:
    name: ↗️ Release
    uses: katrinio/shared-utils/.github/workflows/release.yml@main
    with:
      release-name: 'echo_ > v${nextRelease.version}'
    permissions:
      contents: write
      issues: write
      pull-requests: write
```

Релиз создают `feat`, `fix` и `chore(deps)`: последнее нужно, чтобы обновления зависимостей доезжали до
сервера у проектов, которые деплоят только релизы. Чтобы Dependabot всегда называл PR так, добавьте в
`dependabot.yml`:

```yaml
    commit-message:
      prefix: chore
      include: scope
```

`release-name` необязателен; без него сохраняется имя релиза из `shared-utils`.

Workflow возвращает outputs `published` (`'true'`, если вышел новый релиз) и
`version` (без префикса `v`). По ним можно запускать деплой:

```yaml
  deploy:
    name: 🚀 Deploy
    needs: release
    if: needs.release.outputs.published == 'true'
    uses: ./.github/workflows/deploy.yml
    with:
      ref: v${{ needs.release.outputs.version }}
```

| Группа | Hook | Назначение | Триггер | Требования |
| --- | --- | --- | --- | --- |
| Repository | `check-added-large-files` | Не допускает большие новые файлы (по умолчанию от 500 KB) | Добавленные файлы | pre-commit-hooks 5.0.0 |
| Repository | `check-git-identity` | Проверяет author и committer | Каждый коммит | Git и переменные окружения |
| Repository | `poetry-check` | Проверяет `pyproject.toml` | `pyproject.toml` | Poetry |
| Python | `check-ast` | Проверяет синтаксис Python | Python-файлы | pre-commit-hooks 5.0.0 |
| Python | `debug-statements` | Находит оставленные debug-вставки | Python-файлы | pre-commit-hooks 5.0.0 |
| Python | `ruff-check` | Проверяет Python-код | Python-файлы | Poetry + Ruff |
| Python | `ruff-format` | Форматирует Python-код | Python-файлы | Poetry + Ruff |
| Python | `mypy` | Проверяет типы в `src` | Python-файлы | Poetry + MyPy |
| Frontend | `djlint` | Проверяет HTML-шаблоны | HTML-файлы | Poetry + djLint |
| Frontend | `stylelint` | Проверяет CSS | CSS-файлы | npm + Stylelint |
| Frontend | `eslint` | Проверяет JavaScript | JavaScript-файлы | ESLint 9.39.1 |
| Tests | `pytest` | Запускает Python-тесты | Python-файлы | Poetry + pytest |
| Tests | `js-tests` | Запускает JavaScript-тесты | JavaScript-файлы | npm + test script |
| Database | `alembic-check` | Проверяет необходимость миграций | Python-файлы | Poetry + Alembic |

## Подключение

Добавьте набор в `.pre-commit-config.yaml` репозитория:

```yaml
repos:
  - repo: https://github.com/katrinio/shared-utils
    rev: <release-tag>
    hooks:
      - id: check-added-large-files
      - id: check-git-identity
      - id: check-ast
      - id: debug-statements
      - id: ruff-check
        args: [--fix]
      - id: ruff-format
      - id: mypy
        args: [--no-incremental]
      - id: poetry-check
      - id: pytest
```

Для проекта с UI добавьте только используемые hooks:

```yaml
      - id: djlint
      - id: stylelint
      - id: eslint
        files: ^src/static/js/.*\.js$
      - id: js-tests
```

Для проекта с Alembic:

```yaml
      - id: alembic-check
```

Поля hook можно переопределять в проекте. Например, если `alembic.ini` лежит не
в корне:

```yaml
      - id: alembic-check
        entry: poetry run alembic -c src/orm/alembic.ini check
        files: ^src/orm/.*\.py$
```

Установите hooks:

```shell
pre-commit install
```

Для `check-git-identity` в окружении процесса Git должны быть заданы обе
переменные:

```shell
export GIT_EXPECTED_NAME='Your Name'
export GIT_EXPECTED_EMAIL='you@example.com'
```

Значения можно подставлять из менеджера секретов или через `direnv`; хранить их
в репозитории не нужно. Для коммитов из IDE переменные должны быть доступны
самому процессу IDE.

Проверка намеренно применяется и к author, и к committer. Поэтому коммит с
чужим author, в том числе при `git commit --author`, будет заблокирован.

Выбранные команды должны быть установлены в подключаемом проекте: Python-инструменты
через Poetry, JavaScript-инструменты через npm. MyPy проверяет каталог `src`.
`alembic-check` по умолчанию ожидает `alembic.ini` в корне; нестандартный путь
задайте через `entry`, как в примере выше.
