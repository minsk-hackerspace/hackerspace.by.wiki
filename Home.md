Welcome to the hspace wiki!

Описание проекта на самом сайте: http://hackerspace.by/projects/8

### Интерфейс сайта

***
#### Статические страницы:
* http://hackerspace.by/                   - главная страница
* http://hackerspace.by/calendar           - календарь
* http://hackerspace.by/contacts           - контакты
* http://hackerspace.by/rules              - правила

***
#### Юзеры и проекты:
* http://hackerspace.by/users/sign_in      - форма входа
* http://hackerspace.by/projects           - список проектов
* http://hackerspace.by/projects/[0-9]+    - страница конкретного проекта

Юзеры могут логиниться в систему и создавать/редактировать описание проектов.  
Проекты могут быть public - тогда их может редактировать любой авторизованный юзер.  
Или не public - тогда его может редактировать только создатель.  
Статус проекта - произвольная строка.  
Описание проекта - html или markdown.  

***
#### SpaceAPI
Что это такое - http://spaceapi.net/

* http://hackerspace.by/spaceapi

***
#### Projects API (JSON)

* http://hackerspace.by/projects.json - список всех проектов
* http://hackerspace.by/projects/[0-9]+.json - информация об конкретном проекте


***
#### Device API


##### Общая идея
Решение двух видов задач:  

1. Сбор, хранение и предоставление данных генерируемых устройствами внутри хакерспейса.  
Устройство - клиент, сайт - сервер.
2. Асинхронный доступ к API устройств расположенных внутри хакерспейса.  
Устройство - сервер, сайт по отношению к устройству - клиент, сайт по отношению к пользователю - прокси.

На данный момент реализован первый вариант (Устройство - клиент, сайт - сервер).

##### Создание / регистрация нового устройства

##### Создание / регистрация нового события

##### Логгирование событий

* http://hackerspace.by/events/add             - добавление записи в лог

Добавление событий через GET:  
`http://localhost:3000/events/add?name=device1&password=111111&event_type=light&value=on`  
`curl http://localhost:3000/events/add\?name\=device1\&password\=111111\&event_type\=light\&value\=on`  
Создается событие, либо выводится exception.  
Если login/pass неправильные, вернет 401 вместо 200.


##### Получение данных о событиях (чтение логов)

* http://hackerspace.by/events             - просмотр последних записей лога
* http://hackerspace.by/events.csv             - все записи лога

