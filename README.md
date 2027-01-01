# Shared developer tooling

Набор pre-commit hooks и reusable GitHub Actions workflows для проектов.

## GitHub Actions

Reusable workflow `python-quality.yml` проверяет Python-проект тремя независимыми
jobs, которые идут параллельно:

- **🎨 Code style**: Ruff lint и, по желанию, проверка форматирования;
- **🔎 Type checks**: MyPy для `src`;
- **🧪 Tests**: pytest, по желанию с покрытием.

В вызывающем репозитории оставьте небольшой workflow с триггерами. Проект на Poetry:

```yaml
name: 🧪 Tests

on:
  push:
    branches: [main]
  pull_request:

jobs:
  quality:
    name: 🐍 Python
    uses: katrinio/shared-utils/.github/workflows/python-quality.yml@v1.6.0
    with:
      format-check: true
      coverage: true
      coverage-threshold: 90
```

Проект на pip, без MyPy, с параллельными тестами:

```yaml
    with:
      python-version: "3.15"
      installer: pip
      type-checks: false
      workers: 4
      coverage: true
```

| Параметр | По умолчанию | Назначение |
| --- | --- | --- |
| `python-version` | `"3.14"` | Версия Python |
| `installer` | `poetry` | `poetry install` или `pip install -e '.[extras]'` |
| `pip-extras` | `dev` | Extras для `installer: pip` |
| `node-version` | пусто | Node для тестов, которые запускают JavaScript |
| `format-check` | `false` | `ruff format --check .` |
| `type-checks` | `true` | Job с MyPy |
| `tests` | `true` | Job с pytest |
| `workers` | `0` | Число процессов pytest-xdist; тесты одного файла остаются в одном процессе. `0`: как настроено в проекте |
| `coverage` | `false` | Покрытие кода из `source` в `[tool.coverage.run]`, нужен `pytest-cov` |
| `coverage-threshold` | `0` | Минимальное покрытие в процентах, ниже него job падает. `0`: `fail_under` проекта, если он задан |

Если в проекте включён `branch = true`, порог сравнивается с общим покрытием строк и ветвлений.

Job с тестами пишет в Job Summary число passed, failed и skipped, 10 самых медленных
тестов и покрытие. Артефакт `test-results-<версия Python>` хранится 14 дней: это
`junit.xml`, `coverage.xml` и всё, что тесты сами положили в `test-results/`,
например скриншоты упавших браузерных тестов. Покрытие собирается в том же запуске
тестов.

### Переход с v1.5.0

Прежние параметры и их значения по умолчанию не изменились. Отличия:

- проверки в pull request называются `<job> / 🎨 Code style`, `<job> / 🔎 Type checks` и
  `<job> / 🧪 Tests`; если прежнее имя указано в обязательных проверках, замените его;
- `coverage: true` берёт каталог из `[tool.coverage.run]`, а не всегда `src`;
- `format-check` включайте после `ruff format .` в проекте. По умолчанию он выключен, чтобы
  обновление версии не сломало CI.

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
