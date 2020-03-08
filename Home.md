# Service Web API dotNetWallet

Web API Demo Service Provides Virtual Wallets
with the ability to store money in various currencies. Used Technologies: NET
Core 3.1, ASP NET Web API, Entity Framework Core PostgreSQL, xUnit.

### Upstream Links

* Demo site (offline): [https://dotNetWallet.devdotnet.org](https://dotNetWallet.devdotnet.org)
* Demo Web API  (offline): [https://api.dotNetWallet.devdotnet.org](https://api.dotNetWallet.devdotnet.org)
* Docker Registry @ [devdotnetorg/apidotnetwallet](https://hub.docker.com/r/devdotnetorg/apidotnetwallet)

* GitHub @ [devdotnetorg/apidotnetwallet](https://github.com/devdotnetorg/ApidotNetWallet)

### Change Log
**1.1.0 03/08/2010** The configuration file appsettings.json was moved to the /config/ folder for the ability to mount Volume in Docker

**1.0.0 03/06/2010** First build

Read more on the [Wiki](https://github.com/devdotnetorg/ApidotNetWallet/wiki)

## Руководство версия V4 от 08.03.2020

#### Аннотация: Сервис Web API обеспечивает использование виртуальных кошельков с возможностью хранения денег в различных валютах.

Доступны операции c валютой: зачисление денежных средств с банковской карты, вывод денежных средств на банковскую карту, перевод денег между счетами.

Курсы расчета валют устанавливаются с сервиса:
-   ​<https://www.ecb.europa.eu/stats/eurofxref/eurofxref-daily.xml>

### Технологии

Платформа - .NET Core 3.1

ORM - Entity Framework

База данных – Postgresql

Тесты - xUnit

###  Конфигурация

Настройки приложения располагаются в папке “[папка приложения]/config” в файле
формата JSON appsettings.json.

Настройки раздела "AppSettings":

Ключ “DBWebApiConection”: содержит строку подключения к базе данных Postgresql.

Ключ "Secret": содержит симметричный ключ для шифрования токена пользователя.

###  Развертывание

Для запуска приложения необходимо наличие на устройстве установленной платформы:
net core 3.1.

Для хранения данных необходимо использовать Postgresql. Создать схему и
назначить владельцем схемы.

Скрипт создание схемы данных:

CREATE DATABASE dotnetwallet

WITH OWNER = user_dotnetwallet

ENCODING = 'UTF8'

TABLESPACE = pg_default

TEMPLATE = template1;

**Строка подключения к БД** располагается в файле appsettings.json, параметр
DBWebApiConection.

###  Развертывание с помощью Docker

Для сборки образа выполните команду:

docker build --file Dockerfile -t devdotnetorg/apidotnetwallet:test1 .

Для использования приложение необходимо на внешний сетевой интерфейс
перенаправить 80 порт или использовать реверс-прокси, например Nginx.
Конфигурация приложения располагается в папке “/app/config”, поэтому необходимо
монтировать данный путь в качестве Volume, добавить параметр: -v
some-dotnetwallet-config:/app/config.

Запуск контейнера:

docker pull devdotnetorg/apidotnetwallet:test1

docker run -d --name some-dotnetwallet --restart always -p 80:80 -v
dotnetwallet-config:/app/config devdotnetorg/apidotnetwallet:test2

Для сети “mynetwork” с IP-адресом 172.18.3.26:

docker run -d --name some-dotnetwallet --restart always --net mynetwork --ip
172.18.3.26 -p 80:80 -v dotnetwallet-config:/app/config
devdotnetorg/apidotnetwallet:test2

Для PostgreSQL, можно использовать контейнер:
https://hub.docker.com/r/library/postgres/

###  Регистрация
Для регистрации пользователя необходимо указать: имя пользователя, адрес email,
пароль. После регистрации, Email пользователя нельзя изменить. При создании
пользователя всегда создается кошелек по умолчанию в Рублях, и его нельзя
удалить.

###  Идентификация

Для доступа к API необходимо получить токен. Токен можно получить, по данным
пользователя: адрес email, пароль.

В дальнейшем для выполнения операций необходимо добавлять в заголовок поле
Authorization, и значение – полученный токен.

Пример: Authorization: Bearer U1QtOTkwMTAyLWNud3FpdWhmbzg3M

Токен пользователя живет 1 час.

###  Модель данных

Модель данных состоит из сущностей: пользователи, справочник валют, кошельки.

Для абстракции доступа к данным использовался Репозиторий. Конечная реализация
хранения данных благодаря этому может быть легко изменена. Папка классов – Repositories.

###  Описание API

Функции вызова сгруппированы по принципу перевода сервиса на микросервисную
архитектуру. Так же в адресе фигурирует номер версии сервиса.

**Операции с пользователями:** "identification/v1/Users". В дальнейшем, из
монолитного приложения функции можно перенести в микросервис: identification.

**Справочник валют:** funding-sources/v1/currencies".

**Управление кошельками (создание, удаление):** "funding-sources/v1/wallets".

**Выполнение платежных операций:** "sinap/v1/payments”.

**Используемые методы**

Get – получить данные

Post – создать новый элемент

Put – изменить элемент

Delete – удалить элемент

**Получение курса валют**

Для получения курса валют используется - Интерфейс. Если курс валюты устарели
более чем на 5 минут, то запрашиваются новые данные курса валют.

**Допущения**

Для простоты использования считается, что валюта карты пополнения и вывода с
кошелька, рубли, т.к. запрашивать валюту карты неправильно с точки зрения
принципа работы платежных систем.

###  Начало работы (быстрый старт)

Для тестирования Web API можно использовать программу Postman.

Для просмотра справочника запустите браузер и откройте адрес:
http://localhost:50020/funding-sources/v1/currencies

1.  Создание пользователя

>   POST: http://localhost:50020/identification/v1/users

Body: {"email":"goga\@gmail.com", "name":"goga","password":"goga123456"}

2.  Получение токена

>   POST: http://localhost:50020/identification/v1/users/token

Body: {"email":"goga\@gmail.com", "password":"goga123456"}

3.  Изменение данных пользователя

>   PUT: http://localhost:50020/identification/v1/users/info

Body: { "name":"newgoga","password":"goga123456"}

4.  Создание кошелька

>   PUT: <http://localhost:50020/funding-sources/v1/wallets>

Body: {"code": "USD"}

5.  Перевод с одного кошелька на другой

>   POST: http://localhost:50020/sinap/v1/Payments/3

{"codewallet1":"RUB","codewallet2": "USD","amount": 10.1}