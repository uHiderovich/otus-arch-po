# Разрешение спорного случая

Изображение: [grade_dispute.png](../../02-requirements/grade_dispute.png).

```plantuml
@startuml
participant "Студент" as Student
participant "Преподаватель" as Teacher
participant "LMS" as LMS
participant "Сервис проверки" as Check

Student -> Teacher : Оспаривает оценку

opt Преподаватель решил изменить оценку
    Teacher -> LMS : Меняет оценку за задание
    LMS --> Check : Сведения об изменении оценки
    Check -> Check : Обновить текущую оценку\nи сохранить изменение в истории
end

note over LMS, Check
    Способ получения изменений из LMS
    требует уточнения.
end note

Student -> Check : Открывает результаты задания
Check --> Student : Текущая оценка
@enduml
```
