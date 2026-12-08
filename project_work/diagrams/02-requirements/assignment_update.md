# Преподаватель меняет дедлайн и критерии

Изображение: [assignment_update.png](../../02-requirements/assignment_update.png).

```plantuml
@startuml
participant "Преподаватель" as Teacher
participant "Сервис проверки" as Check
participant "Студент" as Student

Teacher -> Check : Меняет дедлайн и критерии
Check -> Check : Сохранить новый дедлайн\nи создать новую версию критериев
Check -> Student : Уведомление об изменении дедлайна
Check -> Student : Уведомление об изменении критериев

note over Check, Student
    Новые попытки используют актуальную версию критериев.
    Уже принятые попытки продолжают проверяться
    по закреплённой версии.
end note
@enduml
```
