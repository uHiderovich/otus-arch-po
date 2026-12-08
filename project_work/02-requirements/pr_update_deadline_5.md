# Разрешение спорного случая

Воспроизведено по [pr_update_deadline_5.png](./pr_update_deadline_5.png). Содержание исходной схемы сохранено.

```plantuml
@startuml
participant "Студент" as Student
participant "Преподаватель" as Teacher
participant "LMS" as LMS

Student -> Teacher : Оспаривает оценку
Teacher -> LMS : Соглашается с студентом,\nменяет оценку за задание
LMS --> Student : Уведомление об изменении оценки
@enduml
```
