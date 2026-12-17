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

    opt Сведения об изменении доступны системе проверки
        LMS --> Check : Сведения об изменении оценки
        Check -> Check : Обновить отображаемую оценку по данным LMS
        Check -> Check : Сохранить изменение в истории
    end
end

note over LMS, Check
    Способ получения изменений из LMS требует уточнения.
    Автор, дата и причина изменения сохраняются,
    если LMS предоставляет эти сведения.
end note

Student -> Check : Открывает результаты задания
Check --> Student : Последняя полученная оценка из LMS
@enduml
```
