1. Создание контейнера vault 
* `docker run --name vault -d -p 8200:8200 --cap-add=IPC_LOCK -e VAULT_ADDR='http://127.0.0.1:8200' -e 'VAULT_DEV_ROOT_TOKEN_ID=secret' vault`
2. Войти в контейнер vault 
* `docker exec -it container_id /bin/sh`
3. Добавление секрета
* `vault secrets enable kv`
* `vault kv put kv/mail email=test1`
4. Создание сетки alice_net 
* `docker network create --driver bridge alice_net`
5. Открытие настроек сети для нахождения IP по которому доступен vault (он понадобится для запуска приложения с этими настройками в нашем окружении) 
* `docker network inspect alice_net`
6. Подключение vault к сети alice_net
* `docker network connect alice_net vault`
7. Запуск с подключением aliceinventory к сети alice_net
* `docker run -itd --network=alice_net aliceinventory.dll -p 5000:5000`

***
