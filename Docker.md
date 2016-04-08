<pre>
Остановить все Docker контейнеры
docker stop $(docker ps -a -q)

Удалить все Docker контейнеры
docker rm $(docker ps -a -q)

Изменить путь хранения образов, данных в ubuntu, для этого нужно в файл /etc/default/docker добавить опцию:
DOCKER_OPTS="--dns 8.8.8.8 --dns 8.8.4.4 -g /new/location"