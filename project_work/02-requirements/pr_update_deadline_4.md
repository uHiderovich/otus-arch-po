# Преподаватель отменяет задание

Воспроизведено по [pr_update_deadline_4.png](./pr_update_deadline_4.png). Содержание исходной схемы сохранено.

```plantuml
@startuml
participant "Преподаватель" as Teacher
participant "Сервис проверки" as Check
participant "Студент" as Student
participant "LMS" as LMS

Teacher -> Check : Отменяет задание
Check -> Student : Уведомление об отмене задания
Check -> LMS : Пушит данные об отмене задания
@enduml
```
