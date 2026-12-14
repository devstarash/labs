 этом задании решаем более сложную задачу - развёртывание облачного сервиса внутри контейнера. Для этого найдите на Docker Hub подходящий по составу образ (содержащий СУБД MySQL, PHP 7.Х, NGINX). Составьте план действий, основные его этапы следующие:

1) Настройка веб-сайта (создание папки, настройка конфигурации), настройка прав на папки

2) Скачивание и распаковка архива

3) Установка необходимых модулей

4) Создание БД, пользователя и настройка прав

Один из примеров готового образа (не проверялась работа)  https://hub.docker.com/r/pensiero/nginx-php-mysql

В качестве варианта возможен более сложный вариант: использование Docker Compose, материалы можно почерпнуть в статьях  https://github.com/nanoninja/docker-nginx-php-mysql,  https://timeweb.cloud/tutorials/laravel/kak-nastroit-laravel-nginx-i-mysql-s-pomoschyu-docker-compose,  https://freehost.com.ua/faq/articles/jak-za-dopomogoju-docker-zapustiti-otochennja-dlja-rozrobki-nginx-php-mysql/

Этап установки можно переложить на плечи пользователя (где он должен внести параметры доступа к БД при установке)



Дополнительные материалы для настройки (из прошлого задания):



– Создать по инструкции БД и пользователя для неё

– настроить веб-сайт в конфигурации (см. видео https://youtu.be/HB-QoMnWRDY)
– указать папку с сайтом (директива root)
– добавить индексный файл index.php в директиву index
– указать правильный сокет php-fpm.sock

– добавить директивы rewrite (см. в конце задания)
– скачать и распаковать в папку вашего сайта  https://download.owncloud.com/server/stable/

wget https://download.owncloud.com/server/stable/owncloud-10.13.2.tar.bz2
tar xfp <файл архива>
– установить владельца папки owncloud: (убедитесь, что NGINX запускается по этим же пользователем).

chown -R www-data:www-data owncloud
– Список модулей PHP, которые могут потребоваться после установки PHP:

php-curl - поддержка библиотеки CURL для отправки сетевых запросов;
php-memcached - кэширование с помощью Memcache;
php-mysql - поддержка баз данных MySQL и MariaDB;
php-pgsql - поддержка PostgreSQL;
php-gd - обработка графики с помощью библиотеки GD;
php-imagick - обработка графики с помощью библиотеки ImageMagick;
php-intl - локализация и интернационализация;
php-mcrypt - шифрование;
php-xml - работа с XML файлами и DOM;
php-zip - работа с ZIP архивами;
php-mbstring - работа со строками содержащими UTF-8 символы, в том числе и кириллицу.

Важно указывать, для какой версии устанавливаются модули

​sudo apt install php7.4-curl php7.4-memcached php7.4-mysql php7.4-pgsql  php7.4-gd php7.4-imagick php7.4-intl php7.4-mcrypt php7.4-xml php7.4-zip php7.4-mbstring
–Увеличить доступное время работы скриптов в файле конфигурации /etc/php/7.4/fpm/php.ini

найти в файле и задать параметры

max_input_time=3600
max_execution_time=3600



Для тех, у кого после настройки owncloud (в веб интерфейсе) выскакивает ошибка 404 или 504, сделайте следующие действия:
 Вставить в конфиг следующие строки:

location / {
# The following 2 rules are only needed with webfinger
rewrite ^/.well-known/host-meta /public.php?service=host-meta last;
rewrite ^/.well-known/host-meta.json /public.php?service=host-meta-json last;

rewrite ^/.well-known/carddav /remote.php/carddav/ redirect;
rewrite ^/.well-known/caldav /remote.php/caldav/ redirect;

rewrite ^(/core/doc/[^\/]+/)$ $1/index.html;

try_files $uri $uri/ /index.php;
}
Оценка: 0,00 из 2,00