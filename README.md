
# Домашнее задание к занятию 4 «Оркестрация группой Docker контейнеров на примере Docker Compose»

### Инструкция к выполению

1. Для выполнения заданий обязательно ознакомьтесь с [инструкцией](https://github.com/netology-code/devops-materials/blob/master/cloudwork.MD) по экономии облачных ресурсов. Это нужно, чтобы не расходовать средства, полученные в результате использования промокода.
2. Практические задачи выполняйте на личной рабочей станции или созданной вами ранее ВМ в облаке.
3. Своё решение к задачам оформите в вашем GitHub репозитории в формате markdown!!!
4. В личном кабинете отправьте на проверку ссылку на .md-файл в вашем репозитории.

## Задача 1

Сценарий выполнения задачи:
- Установите docker и docker compose plugin на свою linux рабочую станцию или ВМ.
- Если dockerhub недоступен создайте файл /etc/docker/daemon.json с содержимым: ```{"registry-mirrors": ["https://mirror.gcr.io", "https://daocloud.io", "https://c.163.com/", "https://registry.docker-cn.com"]}```
- Зарегистрируйтесь и создайте публичный репозиторий  с именем "custom-nginx" на https://hub.docker.com (ТОЛЬКО ЕСЛИ У ВАС ЕСТЬ ДОСТУП);
- скачайте образ nginx:1.29.0;
- Создайте Dockerfile и реализуйте в нем замену дефолтной индекс-страницы(/usr/share/nginx/html/index.html), на файл index.html с содержимым:
```
<html>
<head>
Hey, Netology
</head>
<body>
<h1>I will be DevOps Engineer!</h1>
</body>
</html>
```
- Соберите и отправьте созданный образ в свой dockerhub-репозитории c tag 1.0.0 (ТОЛЬКО ЕСЛИ ЕСТЬ ДОСТУП). 
- Предоставьте ответ в виде ссылки на https://hub.docker.com/<username_repo>/custom-nginx/
general .

<span style="color:red"> 

## Ответ  
<span style="color:black">

1) Создаём файл index.html и переносим туда текст из задания.   
2) Скачиваем образ ngnix.  
3) Создаём свой кастомный репозиторий custom-nginx в hub.docker.com.  
4) Создаём файл Dockerfile с командами.    
5) Собираем новый образ nginx командой docker build -t kvndocke684/custom-nginx:1.0.0 .  
6) Входим в Docker Hub CLI при помощи docker login.  
7) Убедимся что образ есть при помощи docker image list   
8) Запушим образ в репозиторий docker push kvndocke684/custom-nginx:1.0.0  
9) Получил ошибку. Увидел, что не добавил одну букву r. Пересоздал образ с помощью  docker build -t kvndocker684/custom-nginx:1.0.0 . 
10) Запушим образ в репозиторий docker push kvndocker684/custom-nginx:1.0.0  
11) Убедимся, что образ попал в репозиторий. 
12) Ссылка на образ <a href="https://hub.docker.com/repository/docker/kvndocker684/custom-nginx/general" target="_blank"> Ссылка образ </a> 

![Задание 1. Скриншот 1](screenshots/scr1_1.png)  
![Задание 1. Скриншот 2](screenshots/scr1_2.png)  
![Задание 1. Скриншот 3](screenshots/scr1_3.png)  
![Задание 1. Скриншот 4](screenshots/scr1_4.png)  
![Задание 1. Скриншот 5](screenshots/scr1_5.png)  
![Задание 1. Скриншот 6](screenshots/scr1_6.png)  
![Задание 1. Скриншот 7](screenshots/scr1_7.png)  
![Задание 1. Скриншот 8](screenshots/scr1_8.png)  
![Задание 1. Скриншот 9](screenshots/scr1_9.png)  
![Задание 1. Скриншот 10](screenshots/scr1_10.png)  
![Задание 1. Скриншот 11](screenshots/scr1_11.png)  
![Задание 1. Скриншот 12](screenshots/scr1_12.png)  

## Задача 2
1. Запустите ваш образ custom-nginx:1.0.0 командой docker run в соответвии с требованиями:
- имя контейнера "ФИО-custom-nginx-t2"
- контейнер работает в фоне
- контейнер опубликован на порту хост системы 127.0.0.1:8080
2. Не удаляя, переименуйте контейнер в "custom-nginx-t2"
3. Выполните команду ```date +"%d-%m-%Y %T.%N %Z" ; sleep 0.150 ; docker ps ; ss -tlpn | grep 127.0.0.1:8080  ; docker logs custom-nginx-t2 -n1 ; docker exec -it custom-nginx-t2 base64 /usr/share/nginx/html/index.html```
4. Убедитесь с помощью curl или веб браузера, что индекс-страница доступна.

В качестве ответа приложите скриншоты консоли, где видно все введенные команды и их вывод.

span style="color:red"> 

## Ответ  
<span style="color:black">

1) Запускаем контейнер локально docker run -d --name "KuchinVN-custom-nginx-t2" -p 127.0.0.1:8080:80 kvndocker684/custom-nginx:1.0.0  
2) Переименуем контейнер docker rename "KuchinVN-custom-nginx-t2" custom-nginx-t2  
3) Выполним проверочные команды.  
4) Убедимся, что страница доступна при помощи curl http://127.0.0.1:8080 .   


![Задание 2. Скриншот 1](screenshots/scr2_1.png)  
![Задание 2. Скриншот 2](screenshots/scr2_2.png)  
![Задание 2. Скриншот 3](screenshots/scr2_3.png)  
![Задание 2. Скриншот 4](screenshots/scr2_4.png)  
![Задание 2. Скриншот 5](screenshots/scr2_5.png)  


## Задача 3
1. Воспользуйтесь docker help или google, чтобы узнать как подключиться к стандартному потоку ввода/вывода/ошибок контейнера "custom-nginx-t2".
2. Подключитесь к контейнеру и нажмите комбинацию Ctrl-C.
3. Выполните ```docker ps -a``` и объясните своими словами почему контейнер остановился.
4. Перезапустите контейнер
5. Зайдите в интерактивный терминал контейнера "custom-nginx-t2" с оболочкой bash.
6. Установите любимый текстовый редактор(vim, nano итд) с помощью apt-get.
7. Отредактируйте файл "/etc/nginx/conf.d/default.conf", заменив порт "listen 80" на "listen 81".
8. Запомните(!) и выполните команду ```nginx -s reload```, а затем внутри контейнера ```curl http://127.0.0.1:80 ; curl http://127.0.0.1:81```.
9. Выйдите из контейнера, набрав в консоли  ```exit``` или Ctrl-D.
10. Проверьте вывод команд: ```ss -tlpn | grep 127.0.0.1:8080``` , ```docker port custom-nginx-t2```, ```curl http://127.0.0.1:8080```. Кратко объясните суть возникшей проблемы.
11. * Это дополнительное, необязательное задание. Попробуйте самостоятельно исправить конфигурацию контейнера, используя доступные источники в интернете. Не изменяйте конфигурацию nginx и не удаляйте контейнер. Останавливать контейнер можно. [пример источника](https://www.baeldung.com/linux/assign-port-docker-container)
12. Удалите запущенный контейнер "custom-nginx-t2", не останавливая его.(воспользуйтесь --help или google)

В качестве ответа приложите скриншоты консоли, где видно все введенные команды и их вывод.

span style="color:red"> 

## Ответ  
<span style="color:black">

1) Подключимся к стандартному потоку ввода-вывода-ошибок при помощи команды docker attach custom-nginx-t2  
2) Выполним Ctrl+C и команду docker ps -a  . Видим, что контейнер остановлен.  
3) Остановка произошла потому что произошло явное завершение процесса. Я нажал Ctrl+Cпри подключении к контейнеру, это действие отправило сигнал SIGINT основному процессу и привело к его завершению и остановке контейнера.
4) Перезапустим контейнер docker run -d --name "custom-nginx-t2" -p 127.0.0.1:8080:80 kvndocker684/custom-nginx:1.0.0  
5) Зайдём в интерактивный терминал контейнера docker exec -it custom-nginx-t2 bash.
6) Установим редактор micro.  
7) Отредактируем файл /etc/nginx/conf.d/default.conf . Изменим порт на 81.   
8) Внутри контейнера проверяем раоту сервера curl http://127.0.0.1:80 ; curl http://127.0.0.1:81. Видим что на порту 80 возникает ошибка соединения.  
9) Выходим из контейнера и пишем команды ``ss -tlpn | grep 127.0.0.1:8080``` , ```docker port custom-nginx-t2```, ```curl http://127.0.0.1:8080```.  Видим,что сервер разрывает соединение, потому что Хост слушает порт 8080, докер пробросил порт 80 контейнера на пррт 8080 хоста, но так как веб-сервер теперь работает внутри контейнера на порте 81, то он не даёт ответа Хосту.  
10) Узнаем что IP контейнера 172.17.0.2. при помощи команды docker inspect -f '{{rdocker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' custom-nginx-t2  
11) Установим и запустим в фоне socat который перенаправит нам трафик с порта 8080 Хоста на 81 порт контейнера, с которым работает наш веб сервер.  
12) Удалим работающий контейнер с флагом -f командой docker rm.  

![Задание 3. Скриншот 1](screenshots/scr3_1.png)  
![Задание 3. Скриншот 2](screenshots/scr3_2.png)  
![Задание 3. Скриншот 3](screenshots/scr3_3.png)  
![Задание 3. Скриншот 4](screenshots/scr3_4.png)  
![Задание 3. Скриншот 5](screenshots/scr3_5.png)  
![Задание 3. Скриншот 6](screenshots/scr3_6.png)  
![Задание 3. Скриншот 7](screenshots/scr3_7.png)  
![Задание 3. Скриншот 8](screenshots/scr3_8.png)  
![Задание 3. Скриншот 9](screenshots/scr3_9.png)  
![Задание 3. Скриншот 10](screenshots/scr3_10.png)  
![Задание 3. Скриншот 11](screenshots/scr3_11.png)  
![Задание 3. Скриншот 12](screenshots/scr3_12.png)  



## Задача 4


- Запустите первый контейнер из образа ***centos*** c любым тегом в фоновом режиме, подключив папку  текущий рабочий каталог ```$(pwd)``` на хостовой машине в ```/data``` контейнера, используя ключ -v.
- Запустите второй контейнер из образа ***debian*** в фоновом режиме, подключив текущий рабочий каталог ```$(pwd)``` в ```/data``` контейнера. 
- Подключитесь к первому контейнеру с помощью ```docker exec``` и создайте текстовый файл любого содержания в ```/data```.
- Добавьте ещё один файл в текущий каталог ```$(pwd)``` на хостовой машине.
- Подключитесь во второй контейнер и отобразите листинг и содержание файлов в ```/data``` контейнера.


В качестве ответа приложите скриншоты консоли, где видно все введенные команды и их вывод.

span style="color:red"> 

## Ответ  
<span style="color:black">

1) Запускаем первый контейнер командой docker run -d --name centos1 -v "$(pwd)":/data centos:7 .  
2) Запускаем аналогично второй контейнер командой docker run -d --name debian1 -v "$(pwd)":/data debian:latest  .  
3) Подключимся к первому контейнеру docker exec -it centos1 bash  .  
4) Не заработало, так как контейнер сentos1 завершил свою работу. Посмотрим список контейнеров, остановим и удалим контейнер centos1 и перезапустм его с параметром sleep infinity. Вот так:  docker run -d --name centos1 -v "$(pwd)":/data centos:7 sleep infinity .  
5) Теперь подключимся и внутри контейнера создадим файл. Всё ок.
6) Создаём файл в теккщей папке хостовой машины. 
7) Пробуем подключиться к контейнеру debian. Видим, что он также не запущен. Запускаем его с параметром sleep infinity.  
8) Проверим вновь созданный файл в текущей папке. Он сущестувует. Ок.    
9) Подключаемся в контейнер debian1, просматриваем папку \/data. Видим что там содержимое текущий каталог хостовой машины  и файлы так как этта папка проброшена в контейнер \/data .    


![Задание 4. Скриншот 1](screenshots/scr4_1.png)  
![Задание 4. Скриншот 2](screenshots/scr4_2.png)  
![Задание 4. Скриншот 3](screenshots/scr4_3.png)  
![Задание 4. Скриншот 4](screenshots/scr4_4.png)  
![Задание 4. Скриншот 5](screenshots/scr4_5.png)  
![Задание 4. Скриншот 6](screenshots/scr4_6.png)  
![Задание 4. Скриншот 7](screenshots/scr4_7.png)  


## Задача 5

1. Создайте отдельную директорию(например /tmp/netology/docker/task5) и 2 файла внутри него.
"compose.yaml" с содержимым:
```
version: "3"
services:
  portainer:
    network_mode: host
    image: portainer/portainer-ce:latest
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
```
"docker-compose.yaml" с содержимым:
```
version: "3"
services:
  registry:
    image: registry:2

    ports:
    - "5000:5000"
```

И выполните команду "docker compose up -d". Какой из файлов был запущен и почему? (подсказка: https://docs.docker.com/compose/compose-application-model/#the-compose-file )

2. Отредактируйте файл compose.yaml так, чтобы были запущенны оба файла. (подсказка: https://docs.docker.com/compose/compose-file/14-include/)

3. Выполните в консоли вашей хостовой ОС необходимые команды чтобы залить образ custom-nginx как custom-nginx:latest в запущенное вами, локальное registry. Дополнительная документация: https://distribution.github.io/distribution/about/deploying/
4. Откройте страницу "https://127.0.0.1:9000" и произведите начальную настройку portainer.(логин и пароль адмнистратора)
5. Откройте страницу "http://127.0.0.1:9000/#!/home", выберите ваше local  окружение. Перейдите на вкладку "stacks" и в "web editor" задеплойте следующий компоуз:

```
version: '3'

services:
  nginx:
    image: 127.0.0.1:5000/custom-nginx
    ports:
      - "9090:80"
```
6. Перейдите на страницу "http://127.0.0.1:9000/#!/2/docker/containers", выберите контейнер с nginx и нажмите на кнопку "inspect". В представлении <> Tree разверните поле "Config" и сделайте скриншот от поля "AppArmorProfile" до "Driver".

7. Удалите любой из манифестов компоуза(например compose.yaml).  Выполните команду "docker compose up -d". Прочитайте warning, объясните суть предупреждения и выполните предложенное действие. Погасите compose-проект ОДНОЙ(обязательно!!) командой.

В качестве ответа приложите скриншоты консоли, где видно все введенные команды и их вывод, файл compose.yaml , скриншот portainer c задеплоенным компоузом.


span style="color:red"> 

## Ответ  
<span style="color:black">

1) Создаём папку и файлы compose.yaml и docker-compose/yaml . Не без трудностей )))  
2) Запускаем docker compose up -d . Получаем предупреждения и все таки запускается файл compose.yaml, потому что Docker Compose сначала ищет файлы в порядке: compose.yaml  compose.yml  docker-compose.yaml  docker-compose.yml  
При запуске docker compose up -d без флага --file docker compose использует первый найденный файл из этого списка.
В каталоге есть compose.yaml (Portainer) docker-compose.yaml (registry).  
Так как compose.yaml идёт раньше в списке, он считается главным манифестом, и запустится он — сервис portainer.
docker-compose.yaml (registry) проигнорируется при простом docker compose up -d.
3) Отредактируем файл compose.yaml для запуска c директивой include: .  Теперь будут запускаться оба файла compose.yaml и docker-compose.yaml . Заодно поправим версию. Укажем ее в кавычках. 
4) Запускаем docker compose up -d . 
5) Сделаем тэг образа и пуш в registry.   
6) Открываем страницу "https://127.0.0.1:9000" . Не открывается. Смотрим docker ps и docker logs.  Видим что контейнер Portainer запущен и слушает 9443 порт.  
7) Открываем страницу "https://127.0.0.1:9443".   
8) http://127.0.0.1:9000/#!/home . Выберем Stacks, Add stack и вставим текст yaml файла. Далее, Deploy the compose. Имя custom-nginx.   
9) Переходим на http://127.0.0.1:9000/#!/2/docker/containers .  Вкладка Containers. Делаем inspect и скриншоты.  
10) Удаляем compose.yaml . Запускаем docker compose up -d . Видим предупреждение. Оно означает следу.щее: обнаружены «осиротевшие» (orphan) контейнеры — контейнеры, которые были созданы ранее, но сейчас не описаны в оставшемся файле docker-compose.yaml. В данном случае это контейнер task5-portainer-1. Эти контейнеры продолжают работать, занимают ресурсы и могут вызывать путаницу.  


![Задание 5. Скриншот 1](screenshots/scr5_1.png)  
![Задание 5. Скриншот 2](screenshots/scr5_2.png)  
![Задание 5. Скриншот 3](screenshots/scr5_3.png)  
![Задание 5. Скриншот 4](screenshots/scr5_4.png)  
![Задание 5. Скриншот 5](screenshots/scr5_5.png)  
![Задание 5. Скриншот 6](screenshots/scr5_6.png)  
![Задание 5. Скриншот 7](screenshots/scr5_7.png)  
![Задание 5. Скриншот 8](screenshots/scr5_8.png)  
![Задание 5. Скриншот 9](screenshots/scr5_9.png)  
![Задание 5. Скриншот 10](screenshots/scr5_10.png)  
![Задание 5. Скриншот 13](screenshots/scr5_13.png)  
![Задание 5. Скриншот 11](screenshots/scr5_11.png)  
![Задание 5. Скриншот 12](screenshots/scr5_12.png)  


