# Преподаватель меняет дедлайн и критерии: работа уже сдана

Воспроизведено по [pr_update_deadline_3.png](./pr_update_deadline_3.png). Содержание исходной схемы сохранено.

```plantuml
@startuml
participant "Преподаватель" as Teacher
participant "Сервис проверки" as Check
participant "LMS" as LMS
participant "Студент" as Student

Teacher -> Check : Меняет дедлайн
Check -> LMS : Пушит данные об измененном дедлайне
Check -> Student : Уведомление об изменении дедлайна

Teacher -> Check : Меняет критерии\n(переписывает тесты)
Check -> Student : Уведомление об изменении критериев
Check -> Student : Уведомление о смене статуса работы
@enduml
```
