<pre>
Остановить все Docker контейнеры
docker stop $(docker ps -a -q)

Удалить все Docker контейнеры
docker rm $(docker ps -a -q)