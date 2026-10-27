# Shared pre-commit hooks

Набор независимых hooks для Python-проектов. Подключайте только нужные конкретному
репозиторию.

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
  - repo: https://github.com/katrinio/utils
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
