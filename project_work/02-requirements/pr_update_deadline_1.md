# Преподаватель устанавливает дедлайн и критерии

Воспроизведено по [pr_update_deadline_1.png](./pr_update_deadline_1.png). Содержание исходной схемы сохранено.

```plantuml
@startuml
participant "Преподаватель" as Teacher
participant "Сервис проверки" as Check
participant "LMS" as LMS

Teacher -> Check : Устанавливает дедлайн
Teacher -> Check : Устанавливает критерии приемки\n(например пишет автотесты)
Check -> LMS : Пушит данные об дедлайне
@enduml
```
