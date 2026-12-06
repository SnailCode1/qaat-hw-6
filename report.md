Отчет по ДЗ 6

1. Фактическая часть

Установка зависимостей:

```bash
python -m pip install -r requirements.txt
```

Запуск анализаторов:

```bash
black --check --diff src tests vulture_whitelist.py
flake8 src --extend-ignore=CCR001
flake8 src --max-cognitive-complexity=7 --select=CCR001
pyrefly check --config pyrefly.toml
vulture src vulture_whitelist.py
bandit -r src -b bandit_baseline.json
```

Запуск тестов:

```bash
python -m pytest -q
```

Запуск дополнительного анализа тестов:

```bash
vulture tests
bandit -r tests
```

Итоговый запуск проверок в заданном порядке:

```text
$ black --workers 1 --check --diff src tests vulture_whitelist.py
17 files would be left unchanged.
Exit code: 0

$ flake8 src --extend-ignore=CCR001
Exit code: 0

$ flake8 src --max-cognitive-complexity=7 --select=CCR001
Exit code: 0

$ pyrefly check --config pyrefly.toml
INFO 0 errors
Exit code: 0

$ vulture src vulture_whitelist.py
Exit code: 0

$ bandit -r src -b bandit_baseline.json
No issues identified.
Files skipped (0):
Exit code: 0

$ python -m pytest -q --tb=short
71 passed in 7.04s
Exit code: 0
```

Все 6 основных проверок прошли. В bandit учтены 3 обоснованных исключения.

2. Аналитическая часть

2.1. black

До исправления 12 файлов требовали форматирования, еще один содержал синтаксическую ошибку. Пример вывода:

```text
would reformat src/ru/hse/Account.py
error: cannot format src/ru/hse/client/AccountManager.py
unindent does not match any outer indentation level (<unknown>, line 117)
```

Исправил отступ у метода `call_register` в `AccountManager.py`, после чего применил black к `src` и `tests`.

После: 17 files would be left unchanged.

2.2. flake8

До исправления (однотипные замечания сгруппированы):

```text
F401 'string' imported but unused (11 замечаний F401)
F811 redefinition of unused 'Lock' (1)
F821 undefined name 'random' / 'timeout' (2)
E501 line too long (35)
E203 whitespace before ':' (4)
```

- F401 и F811: удалил неиспользуемые импорты `string`, `Optional`, `Union`, `javaobj`, `JavaInt`, `atexit`, `threading`, `collections`, `Dict`, `closing`, `urlencode` и повторный импорт `Lock`.
- F821: добавил импорт `random` в `Account`. В `ApiClient.withdraw` удалил ветку с неопределенной переменной `timeout` и некорректным вызовом `time.sleep("5")`.
- E501: установил `max-line-length = 88` в `.flake8`, т. к. это стандартная длина строки в black.
- E203 и W503: исключил правила, конфликтующие с форматированием сложных срезов и переносом бинарных операторов в black.

После: замечаний нет.

2.3. cognitive complexity

До исправления:

```text
Account.py:25:5: CCR001 Cognitive complexity is too high (11 > 7)
Account.py:49:5: CCR001 Cognitive complexity is too high (8 > 7)
Account.py:69:5: CCR001 Cognitive complexity is too high (9 > 7)
OperationResponse.py:53:5: CCR001 Cognitive complexity is too high (8 > 7)
```

В `Account` вынес повторяющуюся обработку числового результата из `withdraw`, `deposit` и `get_balance` в `_amount_response`. Для `withdraw` сохранил возможность обработки `NO_MONEY`.

В `OperationResponse.from_string` вынес выбор режима тела ответа в `_parse_mode`.

После: замечаний при пороге 7 нет.

2.4. pyrefly

До исправления: 15 ошибок. Примеры вывода по каждому типу:

```text
Cannot set item in list[None] [unsupported-operation]
Expected a callable, got str [not-callable]
Instance method helper_function must accept the instance [bad-function-definition]
Argument str | None is not assignable to password [bad-argument-type]
Expected 1 positional argument, got 2 [bad-argument-count]
Missing argument resp [missing-argument]
Unexpected keyword argument code / body [unexpected-keyword]
ApiClient.deposit overrides parent class inconsistently [bad-override-param-name]
Cannot index into Collection[OperationException] [bad-index]
INFO 15 errors
```

- `Account`: указал для `_private_key` тип `list[str | None]`, а для `active_session` - `int | None`.
- `OperationResponse`: заменил вызов строки `sb()` на return `sb`, сделал `helper_function` статическим методом (позже удален как мертвый код).
- `AccountManager`: добавил проверку результата `get_encoded_password` на `None` перед вызовом сервера. Исправил создание `OperationException`, которому требуется объект `OperationResponse`. При `logout` проверяю локальную переменную `session` на `None`. В `call_register` проверяю тип сессии, т. к. 0 может быть корректным номером. Возвращаемый тип `get_exceptions` заменил с `Collection` на `list`, поскольку в `Client` используются срезы.
- `ApiClient.deposit`: переименовал параметр `amount` в `balance` согласно интерфейсу.

Добавил `types-requests` в `requirements.txt`. Исходный `pyrefly.toml` не менял.

После: INFO 0 errors.

2.5. vulture

До исправления:

```text
unreachable code after 'return' (100% confidence)
unsatisfiable 'if' condition (100% confidence)
unused method 'helper_function' (60% confidence)
unused method 'ping_server' (60% confidence)
unused variable 'retry_count' (100% confidence)
unused class 'Client' (60% confidence)
unused method 'get_account_manager' (60% confidence)
unused method 'ping' (60% confidence)
```

Удалил недостижимые `return 42` и `elif False`, неиспользуемые `helper_function` и `ping_server`. Параметр `retry_count` теперь используется для повторных попыток `ping`.

`Client` и `get_account_manager` нужны для внешнего использования и тестов, `ping` является частью интерфейса `IAuthorizationSource`. Также сохранил 8 публичных предопределенных ответов `OperationResponse`. Эти элементы внес в `vulture_whitelist.py` для сохранения совместимости.

После: замечаний нет при запуске с белым списком.

2.6. bandit

До исправления: 15 замечаний (однотипные замечания сгруппированы):

```text
B101 Use of assert detected (3)
B107 Possible hardcoded password (1)
B113 Call to requests without timeout (6)
B311 Standard pseudo-random generators are not suitable for security (1)
B403 Consider possible security implications associated with pickle (1)
B404 Consider possible security implications associated with subprocess (1)
B501 Call to requests with verify=False (1)
B602 subprocess call with shell=True identified (1)
```

- B101: заменил 3 `assert` в `AccountManager` на обычные проверки с `RuntimeError`, т. к. `assert` отключаются при запуске Python с -O.
- B107: заменил пустую строку в качестве значения `password` по умолчанию на `None`.
- B113: добавил `timeout=10` во все 6 http запросов.
- B311: заменил `random.Random(hash(login))` на `random.SystemRandom()`, сохранив генерацию ключа.
- B501: убрал `verify=False` из `deposit`. Проверка SSL включена по умолчанию.
- B602: вместо `shell=True` использую `subprocess.run` со списком аргументов, проверкой формата `host` и получением пути через `shutil.which`.

После исправления без baseline осталось 3 замечания уровня Low:

```text
B403 OperationResponse.py:2
B404 ApiClient.py:3
B603 ApiClient.py:92
```

B403: `pickle` используется для сериализации исходящих объектов (`pickle.dumps`), десериализации через `pickle.loads` нет. Сохранил исходный формат протокола.

B404 и B603: `subprocess` нужен для `ping`. Команда фиксирована, хост проверяется и передается отдельным аргументом без `shell`.

Эти 3 замечания внес в `bandit_baseline.json`. Правила глобально не отключал, фильтрация по уровню серьезности не применяется.

После с baseline: No issues identified.

2.7. pytest

До исправления:

```text
IndentationError: unindent does not match any outer indentation level
4 errors during collection
```

После исправления синтаксиса и анализаторов обнаружились еще две проблемы системных тестов:

```text
assert account.active_session
E   assert 0

404 Client Error: Not Found for url: http://localhost:7000/register
```

Сервер может выдавать номер сессии 0. В двух системных тестах заменил `assert account.active_session` на `assert isinstance(account.active_session, int)`.

При открытом tcp порте маршруты сервера иногда еще недоступны. В `_wait_port` проверяю готовность сервера через `POST /login` с пустыми данными до получения http 200. Остальные тестовые сценарии не менял.

После: 71 passed.

2.8. Дополнительный анализ tests

```text
$ vulture tests
activeSession (1), encodedIncorrect (3), encoded_password (28),
manager (1), return_value (78), server_for_tests (1), side_effect (5).
Exit code: 3
```

Реально не используются `encoded_password`, `encodedIncorrect`, `manager` (сам вызов конструктора нужен) и ошибочно названное поле `activeSession`. `return_value` и `side_effect` нужны для работы моков, а `server_for_tests` автоматически вызывается pytest.

```text
$ bandit -r tests
B101 (142), B105 (34), B110 (2), B311 (2),
B404 (1), B603 (1), B607 (1)
Всего: 183
Exit code: 1
```

- B101: `assert` нужны для проверок в pytest.
- B105: пароли в тестах являются фиктивными значениями, в том числе пустая строка при проверке готовности сервера.
- B311: `randint` используется для тестовых имен пользователей, а не криптографии.
- B404, B603, B607: popen запускает локальный java сервер с фиксированными аргументами без shell. B607 предупреждает о поиске java через PATH.
- B110: обработка `except Exception` - `pass` может скрывать ошибки остановки сервера. Это проблема надежности фикстуры, а не ложное срабатывание.