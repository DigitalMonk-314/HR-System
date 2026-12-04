# UML Class Diagram

**Версия:** v0.9.0 (alpha)

Модель данных HR Systems. Соответствует [database_design.md](../docs/database_design.md).  
`DatabaseManager` — не сущность модели, а слой доступа к данным, поэтому на диаграмме классов не показан (см. [ARCHITECTURE.md](../docs/ARCHITECTURE.md)).

```mermaid
classDiagram
    class Department {
        +int id
        +string name
    }

    class Position {
        +int id
        +string name
        +int salary
    }

    class Project {
        +int id
        +string name
        +string description
    }

    class Employee {
        +int id
        +string name
        +int age
        +int department_id
        +int position_id
    }

    class EmployeeProject {
        +int employee_id
        +int project_id
    }

    Department "1" --> "many" Employee : employs
    Position "1" --> "many" Employee : defines
    Employee "many" --> "many" Project : through EmployeeProject
    EmployeeProject --> Employee : employee_id
    EmployeeProject --> Project : project_id