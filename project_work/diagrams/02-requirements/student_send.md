# Студент отправляет работу на проверку

Воспроизведено по [student_send.png](../../02-requirements/student_send.png). Содержание исходной схемы сохранено.

```plantuml
@startuml
actor "Студент" as Student
participant "Сервис проверки" as Check
participant "TurnItIn" as TurnItIn
participant "LMS" as LMS

alt Дедлайн не прошёл
    loop Пока студент хочет улучшить оценку
        Student -> Check : Работа на проверку
        Check -> TurnItIn : Работа на проверку
        TurnItIn --> Check : % совпадения
        Check --> Student : Результат + критерии
        Check -> LMS : Результат + критерии
    end
else Дедлайн прошёл
    Student -> Check : Работа на проверку
    Check --> Student : Отказ: дедлайн истёк
end
@enduml
```
