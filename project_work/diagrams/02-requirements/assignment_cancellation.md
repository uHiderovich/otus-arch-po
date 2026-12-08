# Преподаватель отменяет задание

Изображение: [assignment_cancellation.png](../../02-requirements/assignment_cancellation.png).

```plantuml
@startuml
participant "Преподаватель" as Teacher
participant "Сервис проверки" as Check
participant "Студент" as Student
participant "LMS" as LMS

Teacher -> Check : Отменяет задание
Check -> Check : Пометить текущую версию\nзадания как отменённую
Check -> Student : Уведомление об отмене задания

opt Есть работы на проверке
    Check -> Check : Завершить начатые проверки
    Check -> Check : Сохранить результаты в системе проверки
end

note over Check, LMS
    Перед отправкой оценки система проверяет,
    отменено ли задание. Оценка по отменённому
    заданию в LMS не передаётся.
end note
@enduml
```
