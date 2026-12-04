# HR Systems

**Версия:** v0.9.0 (alpha)  
**Основной интерфейс:** Telegram-бот  
**Легаси:** CLI (оставлен, не развивается)

Учебная HR-система на Python + SQLite. Управление отделами, должностями, сотрудниками и проектами.

Изначально был только CLI. Теперь основной способ работы — Telegram-бот. CLI остаётся в проекте как исторический слой и для отладки, но новую функциональность получает только бот.

## Что умеет

- CRUD отделов, должностей, сотрудников, проектов.
- Назначение сотрудников на проекты (many-to-many).
- Одна SQLite-база, один слой доступа к данным — `DatabaseManager`.
- Доступ к боту только для одного Telegram ID (`ADMIN_ID`).

## Стек

- Python 3.12+
- SQLite
- aiogram 3 (бот)
- FSM (пошаговые диалоги)
- python-dotenv (конфиг)

## Структура

```text
HR-System/
├── bot/
│   ├── bot.py
│   ├── handlers/
│   ├── keyboards/
│   ├── states/
│   └── filters/
├── src/
│   ├── main.py          # CLI (легаси)
│   └── db_manager.py
├── db/
│   └── hr_system.db
├── docs/
├── uml/
├── tests/
├── .env.example
├── CHANGELOG.md
└── README.md
```

## Запуск бота

```bash
python -m venv venv
venv\Scripts\activate          # Windows
source venv/bin/activate       # Linux/macOS
pip install -r requirements.txt

# .env: BOT_TOKEN=..., ADMIN_ID=...
python -m bot.bot
```

## Запуск CLI (легаси)

```bash
python -m src.main
```

Оба интерфейса ходят в одну базу через `DatabaseManager`. Бот — основной, CLI — побочный.

## Документация

- [Архитектура](docs/ARCHITECTURE.md)
- [Технические решения](docs/DECISIONS.md)
- [План разработки](docs/PLAN.md)
- [Схема базы данных](docs/database_design.md)
- [UML-диаграмма классов](uml/class_diagram.md)
- [История изменений](CHANGELOG.md)

Автор: Сергей Заровский.
```

---

Готово. Ссылки в разделе «Документация» — относительные и кликабельные (работают и в VS Code, и на GitHub).

Следующий документ — **`docs/ARCHITECTURE.md`**? Или хочешь правки в README?
