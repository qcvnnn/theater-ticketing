# Театральная афиша и билеты

Приложение на Python, PyQt5 и PostgreSQL. В нём можно смотреть афишу, покупать и возвращать билеты. Покупка и возврат обновляют остаток мест в одной транзакции.

[Требования](docs/system-analysis.md) · [Модель данных](docs/data-model.md) · [Тесты](tests)

## Запуск на Windows

Нужны Python 3.11+ и PostgreSQL 18 (локально или через Docker Compose).

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
Copy-Item .env.example .env
# В .env задайте свой локальный пароль БД. Для Docker оставьте PGPORT=55432.
docker compose up -d --wait
python setup_demo.py
python main.py
```

Для установленного PostgreSQL создайте **пустую отдельную** базу, укажите её реквизиты в `.env`, пропустите Docker. `setup_demo.py` отказывается устанавливать схему поверх существующих таблиц. Не запускайте его на базе курсовой.

Демонстрационные учётные записи: `demo / DemoPass2026`, `admin / AdminPass2026`. Это публичные учебные данные; не используйте их для реальных пользователей. Повторять `setup_demo.py` на заполненной базе не нужно.
