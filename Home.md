Welcome to the hspace wiki!

Описание проекта на самом сайте: http://hackerspace.by/projects/8

## Routes

* http://hackerspace.by/                   - главная страница
* http://hackerspace.by/users/sign_in      - форма входа
* http://hackerspace.by/projects           - список проектов
* http://hackerspace.by/projects/[0-9]+    - страница конкретного проекта
* http://hackerspace.by/calendar           - календарь
* http://hackerspace.by/contacts           - контакты
* http://hackerspace.by/rules              - правила
* http://hackerspace.by/spaceapi           - доступ к http://spaceapi.net/
* http://hackerspace.by/devise             - самодельный "Device API"
* http://hackerspace.by/events             - просмотр последних записей лога


## Device API

### Общая идея
Решение двух видов задач:

1. Сбор, хранение и предоставление данных генерируемых устройствами внутри хакерспейса. Устройство - клиент, сайт - сервер.
2. Асинхронный доступ к API устройств расположенных внутри хакерспейса. Устройство - сервер, сайт по отношению к устройству - клиент, сайт по отношению к пользователю - прокси.

На данный момент реализован первый вариант (Устройство - клиент, сайт - сервер).

### Создание / регистрация нового устройства

### Создание / регистрация нового события

### Логгирование событий

### Получение данных о событиях (чтение логов)
http://hackerspace.by/events


## SpaceApi
