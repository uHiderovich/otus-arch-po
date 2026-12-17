# Исходники диаграмм

Диаграммы последовательности и функциональная декомпозиция в PlantUML.

## Студент отправляет работу на проверку перед дедлайном

Источник: [submission_sequence.png](../../03-solution/submission_sequence.png).

```plantuml
@startuml
title Студент отправляет работу на проверку перед дедлайном
skinparam actorStyle awesome

actor "Студент" as Student

box "Внутренние модули" #LightBlue
    participant "Проверка решений" as Check
    participant "Управление заданиями" as Tasks
    participant "Управление историей" as History
    participant "Сторонние сервисы" as External
end box

participant "Проверка на плагиат" as Pl
participant "LMS" as LMS

Student -> Check : Работа на проверку
Check -> Tasks : Получить дедлайн и критерии задания
Tasks --> Check : Дедлайн и версия критериев
Check -> Check : Проверить дедлайн

alt Дедлайн не наступил
    Check -> History : Сохранить попытку и версию критериев
    History --> Check : Попытка сохранена
    Check --> Student : Работа принята на проверку

    Check ->> Check : Запустить фоновую проверку

    group Фоновая проверка
        Check -> Check : Проверить по критериям
        Check -> History : Сохранить результаты тестов
        History --> Check : Подтверждение

        ref over Check, History, External, Pl
            Проверка работы во внешних сервисах
        end ref

        alt Все обязательные проверки завершены
	        Check -> History : Сохранить результаты проверок
            History --> Check : Подтверждение

            Check -> Check : Проверить выполнение основных критериев

            alt Все основные критерии выполнены
                alt Зачёт ещё не получен
	                Check -> History : Сохранить зачёт за задание
                    History --> Check : Подтверждение
                    Check -->> Student : Уведомить о выставлении зачета

                    ref over Check, History, LMS
                        Передача оценки в LMS
                    end ref

                else Зачёт уже получен
                    Check -->> Student : Уведомить о сохранении зачета
                end

            else Основные критерии не выполнены
	            Check -> Check : Оставить оценку задания без изменений
                Check -->> Student : Результаты проверки и невыполненные критерии

                note over Check, History
                    Новая оценка не выставляется.
                    Ранее полученный зачёт сохраняется.
                end note
            end

        else Проверка не завершена, повторы исчерпаны
            Check -> History : Сохранить статус технической ошибки
            History --> Check : Подтверждение
            Check -->> Student : Проверка не завершена. Причина ошибки
        end
    end

else Дедлайн наступил
    Check --> Student : Отказ в приёме работы
end

note over Student, Check
    После технической ошибки студент
    может вручную возобновить проверку той
    же попытки до дедлайна. Новая попытка не создаётся.
end note

@enduml
```

## Функциональная декомпозиция

Источник: [functional_decomposition.png](../../03-solution/functional_decomposition.png).

```plantuml
@startuml
!pragma layout smetana
title Функциональная декомпозиция - выбранный вариант
left to right direction
skinparam shadowing false
skinparam componentStyle uml2
skinparam componentBackgroundColor #F0F0F0
skinparam cloudBackgroundColor #F0F0F0
skinparam nodesep 55
skinparam ranksep 70

actor "Студент" as Student
actor "Преподаватель" as Teacher
actor "Аудитор" as Auditor

component "Управление\nзаданиями" as Tasks
component "Проверка\nрешений" as Check
component "Проверка работы\nв сторонних сервисах" as External
component "Управление\nисторией" as History
component "Аудит\nрезультатов" as Audit

cloud "Сервис проверки\nна плагиат" as Plagiarism
cloud "LMS" as LMS

Teacher --> Tasks : Создать/отменить задание.\nЗадать/изменить критерии и дедлайн
Tasks --> Check : Критерии, дедлайн
Student --> Check : Решение
Check --> External : Решение
External --> Check : Результаты внешних проверок
External --> Plagiarism : Проверка на плагиат
Check --> History : Попытка, результаты, оценка
Check --> LMS : Итоговая оценка
Teacher --> LMS : Ручная корректировка
History --> LMS : Запрос оценок и корректировок
Auditor --> Audit : Запрос отчёта
Audit --> History : Запрос истории и пояснений

@enduml
```

## Проверка работы во внешних сервисах

Источник: [external_checks_sequence.png](../../03-solution/external_checks_sequence.png).

```plantuml
@startuml
title Проверка работы во внешних сервисах

participant "Проверка решений" as Check
participant "Управление историей" as History
participant "Сторонние сервисы" as External
participant "Проверка на плагиат" as Pl

Check -> External : Передать решение для внешних проверок

note over External, Pl
    Модуль обращается к нужным внешним сервисам.
    Проверка на плагиат показана как пример.
end note

External -> Pl : Проверить решение на плагиат

alt Проверка выполнена
    Pl --> External : Результат проверки
    External -> External : Добавить результат в общий отчёт
else Техническая ошибка или нет ответа
    External -> External : Добавить сведения об ошибке в общий отчёт
end

External -> External : Собрать результаты всех внешних проверок
External --> Check : Общий отчёт о результатах и ошибках
Check -> History : Сохранить отчёт для попытки
History --> Check : Подтверждение

opt Есть незавершённые обязательные проверки
    ref over Check, History, External, Pl
        Автоматический повтор незавершённой проверки
    end ref
end

note over Check, History
    После завершения этого сценария основная диаграмма
    продолжает обработку с полученным отчётом
    либо с технической ошибкой после исчерпания повторов.
end note
@enduml
```

## Передача оценки в LMS

Источник: [lms_grade_sequence.png](../../03-solution/lms_grade_sequence.png).

```plantuml
@startuml
title Передача оценки в LMS

participant "Проверка решений" as Check
participant "Управление историей" as History
participant "LMS" as LMS

Check -> History : Получить зачёт, ожидающий передачи
History --> Check : Зачёт и состояние передачи

loop Пока передача не завершена
    Check -> LMS : Выставить зачёт только при отсутствии оценки

    alt LMS подтвердила сохранение зачёта
        LMS --> Check : Зачёт сохранён
        Check -> History : Завершить передачу: зачёт выставлен
        History --> Check : Подтверждение

    else В LMS уже есть оценка
        LMS --> Check : Запись не выполнена: оценка уже существует
        Check -> History : Завершить передачу без изменения оценки в LMS
        History --> Check : Подтверждение

    else Временная ошибка
        LMS --> Check : Ошибка
        Check -> History : Сохранить необходимость повтора
        History --> Check : Подтверждение
        Check -> Check : Выждать перед автоматическим повтором

    else Истекло время ожидания
        note over Check, LMS
            Неизвестно, сохранила ли LMS зачёт.
            При повторе существующая оценка
            также не должна перезаписываться.
        end note

        Check -> History : Сохранить неподтверждённую передачу
        History --> Check : Подтверждение
        Check -> Check : Выждать перед автоматическим повтором
    end
end

note over Check, History
    Повторяется передача сохранённой оценки.
    Заново отправлять и проверять работу не требуется.
end note

note over Check, LMS
    Показаное поведение условное. Требуется уточнение возможностей API LMS.
end note
@enduml
```

## Автоматический повтор незавершённой проверки

Источник: [retry_sequence.png](../../03-solution/retry_sequence.png).

```plantuml
@startuml
title Автоматический повтор незавершённой проверки

participant "Проверка решений" as Check
participant "Управление историей" as History
participant "Сторонние сервисы" as External
participant "Проверка на плагиат" as Pl

Check -> History : Получить принятую попытку и состояние проверок
History --> Check : Решение, сохранённый отчёт и число повторов

note over Check, History
    Повторы выполняются автоматически в рамках той же попытки.
    Обработка принятой работы может продолжаться после дедлайна.
end note

loop Пока есть незавершённые обязательные проверки и остались повторы
    Check -> Check : Выждать перед повтором
    Check -> External : Передать решение и отчёт для повторной внешней проверки

    note over External, Pl
        Модуль повторяет только незавершённые проверки.
        Проверка на плагиат показана как пример.
    end note

    External -> Pl : Повторить проверку на плагиат

    alt Проверка выполнена
        Pl --> External : Результат проверки
        External -> External : Обновить результат в общем отчёте
    else Техническая ошибка или нет ответа
        External -> External : Обновить сведения об ошибке в общем отчёте
    end

    External -> External : Объединить результаты повторов с сохранёнными результатами
    External --> Check : Обновлённый общий отчёт
    Check -> History : Сохранить отчёт и число повторов
    History --> Check : Подтверждение
end

note over Check, History
    Отчёт используется в основном сценарии.
    Если повторы исчерпаны, итоговая оценка не формируется,
    студенту сообщается о технической ошибке.
end note
@enduml
```
