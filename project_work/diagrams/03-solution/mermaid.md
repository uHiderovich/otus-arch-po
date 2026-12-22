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

  Container(proxy, "Веб-сервер и обратный прокси", "nginx", "Выдаёт файлы приложения, передаёт API-запросы в Backend API, завершает HTTPS")
  ContainerQueue(queue, "Очередь уведомлений", "RabbitMQ", "Уведомления для студентов")
  Container(notify, "Уведомления", "Java", "Отправка уведомлений с результатом проверки работы, об окончании проверки работы, приближении окончания дедлайна и т.п. на Email")
  Container(api, "Backend API", "Java", "Авторизация, отправка работ на проверку, управление заданиями, управление историей, взаимодействия с внешними сервисами, отправка оценки в LMS")

  Boundary(checking, "Проверка работы") {
    Container(worker, "Воркер проверки", "Образ со средой выполнения нужного языка", "Запускает код студента и тесты по заданным критериям. Формирует результат проверки и лог. Образ выбирается диспетчером по настройкам задания")
    Container(dispatcher, "Диспетчер проверок", "Java", "Получает задания из PostgreSQL. Подготавливает файлы, запускает до пяти контейнеров одновременно, следит за временем выполнения и сохраняет результаты")
  }

  Boundary(storage, "Хранилище данных") {
    ContainerDb(db, "База данных системы", "PostgreSQL", "История попыток, результаты проверок, метаданные и ссылки на критерии и работы в SeaweedFS, очередь работ на проверку")
    ContainerDb(files, "Хранилище файлов работ и критериев", "SeaweedFS", "Файлы с работами, критерии и отчёты. Доступ по S3 API")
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

## Диаграмма развёртывания

```mermaid
C4Deployment
  title Диаграмма развёртывания

  Deployment_Node(browser, "Браузер пользователя", "Chrome, Firefox, Safari, Edge") {
    Container(spa, "Web-приложение", "SPA", "Загрузка работ, настройка заданий и просмотр результатов")
  }

  Boundary(external, "Внешние системы") {
    System_Ext(lms, "LMS", "Вход и передача оценок")
    System_Ext(turnitin, "TurnItIn", "Проверка на плагиат")
    System_Ext(email, "Сервис отправки Email", "Отправка писем")
  }

  Deployment_Node(app, "Сервер приложений", "Linux") {
    Deployment_Node(webDocker, "Web Server Container", "Docker Container") {
      Deployment_Node(webNode, "Web Server", "nginx") {
        Container(proxy, "Веб-сервер и обратный прокси", "nginx", "Выдаёт файлы приложения, передаёт API-запросы в Backend API, завершает HTTPS")
      }
    }
    Deployment_Node(apiDocker, "Контейнер Backend API", "Docker Container") {
      Deployment_Node(apiJvm, "JVM", "Java") {
        Container(api, "Backend API", "Java", "HTTP и фоновые обработчики")
      }
    }
    Deployment_Node(notifyDocker, "Контейнер сервиса уведомлений", "Docker Container") {
      Deployment_Node(notifyJvm, "JVM", "Java") {
        Container(notify, "Сервис уведомлений", "Java", "Получает сообщения из RabbitMQ")
      }
    }
    Deployment_Node(mqDocker, "Контейнер для брокера сообщений", "Docker Container") {
      Deployment_Node(mqNode, "RabbitMQ", "RabbitMQ") {
        ContainerQueue(queue, "Очередь уведомлений", "RabbitMQ", "Сообщения для отправки уведомлений")
      }
    }
  }

  Deployment_Node(data, "Сервер баз данных", "Linux") {
    Deployment_Node(dbDocker, "Контейнер для базы данных", "Docker Container") {
      Deployment_Node(dbNode, "Сервер базы данных", "PostgreSQL") {
        ContainerDb(db, "База данных системы", "PostgreSQL", "Задания, попытки, результаты и оценки")
      }
    }
    Deployment_Node(filesDocker, "Контейнер хранилища файлов", "Docker Container") {
      Deployment_Node(filesNode, "Сервер для хранения файлов", "SeaweedFS") {
        ContainerDb(files, "Файловое хранилище", "SeaweedFS", "Работы, критерии и логи. Доступ по S3 API")
      }
    }
  }

  Deployment_Node(check, "Сервер для проверки работ", "Linux") {
    Container(dispatcher, "Диспетчер проверок — 1 экземпляр", "Java", "Получает задания из PostgreSQL. Подготавливает файлы, запускает до пяти контейнеров одновременно, следит за временем выполнения и сохраняет результаты")
    Deployment_Node(systemd, "Контроль работоспособности", "Infrastructure Node: systemd") {
      Container(systemdUnit, "systemd", "systemd", "Следит за диспетчером и перезапускает его при сбое")
    }
    Deployment_Node(docker, "Среда запуска контейнеров", "Docker Engine", "Создаёт, запускает и останавливает контейнеры по командам диспетчера") {
      Deployment_Node(workers, "Среды выполнения работ", "Docker, от 0 до 5 одновременно") {
        Container(worker, "Воркер проверки", "Образ со средой выполнения нужного языка", "Запускает код студента и тесты по заданным критериям. Формирует результат проверки и лог. Образ выбирается диспетчером по настройкам задания")
      }
    }
  }

  Rel(browser, lms, "SSO/REST/HTTPS")
  Rel(spa, proxy, "HTTPS")
  Rel(proxy, api, "REST/HTTPS")
  Rel(api, lms, "Вход и передача оценок")
  Rel(api, turnitin, "Проверка на плагиат")
  Rel(api, db, "SQL/TCP")
  Rel(api, files, "S3 API/HTTPS")
  Rel(api, queue, "AMQP 0-9-1")
  Rel(queue, notify, "AMQP 0-9-1")
  Rel(notify, email, "REST/HTTPS")
  Rel(dispatcher, db, "SQL/TCP")
  Rel(dispatcher, files, "S3 API/HTTPS")
  Rel(dispatcher, docker, "Создаёт, запускает и удаляет контейнеры", "Docker API")
  BiRel(dispatcher, worker, "Передаёт файлы и параметры, получает результат")
  Rel(systemdUnit, dispatcher, "Запускает и перезапускает")
```