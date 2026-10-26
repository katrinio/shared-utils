# Shared pre-commit hooks

Общий набор hooks для Poetry-проектов:

- `check-git-identity` проверяет author и committer;
- `ruff-check` запускает `poetry run ruff check` для изменённых Python-файлов;
- `mypy` запускает `poetry run python -m mypy src` при изменении Python-файлов;
- `poetry-check` запускает `poetry check` при изменении `pyproject.toml`.

## Подключение

Добавьте набор в `.pre-commit-config.yaml` репозитория:

```yaml
repos:
  - repo: https://github.com/katrinio/utils
    rev: v0.1.0
    hooks:
      - id: check-git-identity
      - id: ruff-check
      - id: mypy
      - id: poetry-check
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

Ruff, MyPy и Poetry должны быть доступны через Poetry в подключаемом проекте.
MyPy проверяет каталог `src`.

Тег `v0.1.0` должен быть опубликован перед подключением конфигурации в другие
репозитории.
