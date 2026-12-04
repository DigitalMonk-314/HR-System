# Database Design

**Версия:** v0.9.0 (alpha)

Схема данных HR Systems. Соответствует [uml/class_diagram.md](../uml/class_diagram.md).  
Доступ к данным — только через `DatabaseManager` (см. [ARCHITECTURE.md](ARCHITECTURE.md)).

[← README](../README.md) · [Архитектура](ARCHITECTURE.md) · [Решения](DECISIONS.md) · [План](PLAN.md) · [CHANGELOG](../CHANGELOG.md)

## 1. Сущности

### Employee
Сотрудник компании. Имя, возраст, отдел, должность. Может участвовать в нескольких проектах.

### Department
Отдел компании. Название и список сотрудников.

### Position
Должность. Название и базовая зарплата.

### Project
Проект компании. Название, описание и список участников.

## 2. Таблицы

### departments
| Поле | Тип | Описание |
|------|------|----------|
| id | INTEGER, PK | Уникальный идентификатор отдела |
| name | TEXT | Название отдела |

### positions
| Поле | Тип | Описание |
|------|------|----------|
| id | INTEGER, PK | Уникальный идентификатор должности |
| name | TEXT | Название должности |
| salary | INTEGER | Базовая зарплата |

### employees
| Поле | Тип | Описание |
|------|------|----------|
| id | INTEGER, PK | Уникальный идентификатор сотрудника |
| name | TEXT | Имя сотрудника |
| age | INTEGER | Возраст |
| department_id | INTEGER, FK → departments.id | Отдел |
| position_id | INTEGER, FK → positions.id | Должность |

### projects
| Поле | Тип | Описание |
|------|------|----------|
| id | INTEGER, PK | Уникальный идентификатор проекта |
| name | TEXT | Название проекта |
| description | TEXT | Описание проекта |

### employee_projects (M:N)
| Поле | Тип | Описание |
|------|------|----------|
| employee_id | INTEGER, FK → employees.id | Сотрудник |
| project_id | INTEGER, FK → projects.id | Проект |

## 3. Связи

- **Department 1 → N Employee** — отдел содержит сотрудников; сотрудник принадлежит одному отделу.
- **Position 1 → N Employee** — должность у многих сотрудников; сотрудник имеет одну должность.
- **Employee M ↔ N Project** — через `employee_projects`.
