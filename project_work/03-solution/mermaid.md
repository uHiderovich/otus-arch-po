# Диаграммы Mermaid

## Контекстная диаграмма

```mermaid
C4Context
  title Контекстная диаграмма системы
  UpdateLayoutConfig($c4ShapeInRow="3")

  Person(auditor, "Аудитор", "Сотрудник с доступом к отчётам и истории проверок")

  Person(student, "Студент", "Учащийся университета")
  Person(teacher, "Преподаватель", "Проверяет работу студентов, выставлят дедлайны, определяет критерии оценки работы")

  Person_Ext(regulator, "Государственный орган", "Проводит аудит оценок раз в период")

  System(check, "Сервис проверки", "Автоматический сервис проверки работ студентов")

  Boundary(b1, "Внешние сервисы", "External") {
      System_Ext(turnitin, "TurnItIn", "Сервис проверки на плагиат")
      System_Ext(email, "Сервис отправки Email", "Доставляет Email-уведомления пользователям")
      System_Ext(lms, "LMS", "Система управления обучением")
  }

  BiRel(student, check, "Студент отправляет работу <br>на проверку и получает <br>разультат проверки работы")
  Rel(teacher, check, "Задает дедлайны, <br>критерии оценки")
  Rel(teacher, lms, "Выставляет/корректирует <br>оценку")
  BiRel(check, turnitin, "Отправляет работу студента <br>для проверки на плагиат <br>и получает % совпадения <br>с другими работами")
  BiRel(check, lms, "Передаёт оценку в LMS. <br>Получает сведения <br>о ручных корректировках")
  Rel(check, email, "Запрашивает отправку <br>Email-уведомлений")
  Rel(auditor, check, "Запрашивает отчёт")
  Rel(auditor, regulator, "Предоставляет отчёт <br>для аудита")

  UpdateRelStyle(auditor, regulator, $offsetX="-60", $offsetY="0")
  UpdateRelStyle(auditor, check, $offsetX="-80", $offsetY="0")
  UpdateRelStyle(student, check, $offsetX="-80", $offsetY="0")
  UpdateRelStyle(teacher, lms, $offsetX="-70", $offsetY="0")
  UpdateRelStyle(check, turnitin, $offsetX="-80", $offsetY="20")
  UpdateRelStyle(check, email, $offsetX="-70", $offsetY="20")
  UpdateRelStyle(check, lms, $offsetX="-70", $offsetY="20")
```

## Диаграмма контейнеров

```mermaid
C4Container
  title Диаграмма контейнеров
  UpdateLayoutConfig($c4ShapeInRow="3")

  Person(student, "Студент", "Учащийся университета")
  Container(spa, "Web приложение для проверки работ", "Single Page Application на Vue", "Авторизация, загрузка работы, отправка работы на проверку, результат проверки, уведомления")

  Person(teacher, "Преподаватель", "Проверяет работы, выставляет оценки, определяет дедлайн и критерии")

  Boundary(external, "Внешние сервисы", "External") {
    System_Ext(lms, "LMS", "Используется для аутентификации, авторизации, фиксации результата проверки")
    System_Ext(turnitin, "TurnItIn", "Сервис проверки на плагиат")
    System_Ext(email, "Сервис отправки Email", "Сервис отправки E-mail")
  }

  Container(proxy, "Веб-сервер и обратный прокси", "Node.js", "Выдаёт HTML, JavaScript и CSS. Передаёт API-запросы в Backend API")
  ContainerQueue(queue, "Очередь уведомлений", "RabbitMQ", "Уведомления для студентов")
  Container(notify, "Уведомления", "Java", "Отправка уведомлений с результатом проверки работы, об окончании проверки работы, приближении окончания дедлайна и т.п. на Email")
  Container(api, "Backend API", "Java", "Авторизация, отправка работ на проверку, управление заданиями, управление историей, взаимодействия с внешними сервисами, отправка оценки в LMS")

  Boundary(checking, "Проверка работы") {
    Container(worker, "Воркер проверки", "Образ со средой выполнения нужного языка", "Запускает код студента и тесты по заданным критериям. Формирует результат проверки и лог. Образ выбирается диспетчером по настройкам задания")
    Container(dispatcher, "Диспетчер проверок", "Java", "Получает задания из PostgreSQL. Подготавливает файлы, запускает до пяти контейнеров одновременно, следит за временем выполнения и сохраняет результаты")
  }

  Boundary(storage, "Хранилище данных") {
    ContainerDb(db, "База данных системы", "PostgreSQL", "История попыток, результаты проверок, метаданные и ссылки на критерии и работы в S3, очередь работ на проверку")
    ContainerDb(files, "Хранилище файлов работ и критериев", "S3 Store", "Файлы с работами, критерии (тесты, конфиги и т.п.)")
  }

  Rel(student, spa, "Отправил работу <br>на проверку")
  Rel(teacher, spa, "Создал/обновил работу, <br>установил дедлайн, <br>добавил критерии")
  Rel(spa, lms, "SSO для авторизации", "JSON/HTTPS")
  Rel(spa, proxy, "Загружает файлы приложения <br>и отправляет API-запросы", "HTTPS")
  Rel(proxy, api, "Работа на проверку", "JSON/HTTPS")
  Rel(api, turnitin, "Отправка работы <br>для проверки на плагиат", "JSON/HTTPS")
  BiRel(api, lms, "Получение данных пользователя, <br>ролей и доступных курсов. <br>Передача итоговой оценки<br>", "JSON/HTTPS")
  Rel(api, db, "Сохраняет попытку, <br>ставит её на проверку, <br>читает результат проверки, <br>сохраняет итоговую оценку<br><br>", "SQL/TCP")
  Rel(api, files, "Загружает работы <br>и файлы критериев<br>", "S3 API/HTTPS")
  Rel(api, queue, "Публикует запрос <br>на отправку уведомлений <br>с результатом проверки<br>", "AMQP 0-9-1")
  Rel(notify, queue, "Получает запрос <br>на отправку уведомлений <br>с результатом проверки<br>", "AMQP 0-9-1")
  Rel(notify, email, "Отправка письма", "JSON/HTTPS")
  Rel(dispatcher, db, "Забирает задание, <br>сохраняет результат проверки", "SQL/TCP")
  Rel(dispatcher, files, "Читает код и файлы критериев", "S3 API/HTTPS")
  BiRel(dispatcher, worker, "Передаёт файлы и параметры, <br>получает результат")

  UpdateRelStyle(dispatcher, worker, $offsetX="-90", $offsetY="0")
  UpdateRelStyle(dispatcher, db, $offsetX="-40", $offsetY="0")
  UpdateRelStyle(dispatcher, files, $offsetX="-40", $offsetY="-30")
  UpdateRelStyle(proxy, api, $offsetX="-60", $offsetY="-20")
  UpdateRelStyle(spa, proxy, $offsetX="-60", $offsetY="-20")
  UpdateRelStyle(api, queue, $offsetX="-80", $offsetY="-10")
  UpdateRelStyle(spa, lms, $offsetX="-50", $offsetY="90")
  UpdateRelStyle(notify, email, $offsetX="90", $offsetY="-120")
  UpdateRelStyle(student, spa, $offsetX="-30", $offsetY="-20")
  UpdateRelStyle(teacher, spa, $offsetX="-50", $offsetY="-30")
  UpdateRelStyle(notify, queue, $offsetX="-80", $offsetY="30")
  UpdateRelStyle(api, db, $offsetX="-80", $offsetY="160")
  UpdateRelStyle(api, files, $offsetX="-20", $offsetY="200")
  UpdateRelStyle(api, lms, $offsetX="-100", $offsetY="20")
  UpdateRelStyle(api, turnitin, $offsetX="-20", $offsetY="60")
```
