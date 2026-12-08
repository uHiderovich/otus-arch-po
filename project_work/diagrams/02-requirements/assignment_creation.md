# Преподаватель устанавливает дедлайн и критерии

Изображение: [assignment_creation.png](../../02-requirements/assignment_creation.png).

```plantuml
@startuml
participant "Преподаватель" as Teacher
participant "Сервис проверки" as Check

Teacher -> Check : Создаёт задание: дедлайн и критерии
Check -> Check : Сохранить задание, дедлайн\nи первую версию критериев
Check --> Teacher : Задание сохранено
@enduml
```
