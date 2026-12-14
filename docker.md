Необходимо установить в ОС программу Docker для запуска приложений в контейнерах.

Ubuntu:  https://docs.docker.com/engine/install/ubuntu/  и дополнительные шаги после установки  https://docs.docker.com/engine/install/linux-postinstall/ , на русском:  https://firstvds.ru/technology/kak-ustanovit-docker-na-ubuntu

После установки добавьте пользователя в группу и снова зайдите в сеанс терминала

sudo usermod -aG docker $USER
Запустить контейнер 

 docker run -it ubuntu
затем создать в нём файл, выйти из контейнера (запомните ID контейнера или посмотрите командой docker ps -a)

запустите повторно ранее созданных контейнер, убедитесь, что файл на месте (ID укажите вашего контейнера)

docker start -ai 1d5fa1c8002e
Оценка: 0,00 из 2,00