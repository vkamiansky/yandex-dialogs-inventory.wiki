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
В C# используя библиотеку VaultSharp можно реализовать чтение секрета:
    
      using VaultSharp;
      using VaultSharp.V1.AuthMethods;
      using VaultSharp.V1.AuthMethods.Token;
      using VaultSharp.V1.SecretsEngines;
      using VaultSharp.V1.Commons;

     IAuthMethodInfo authMethod = new TokenAuthMethodInfo("secret");
           
     var vaultClientSettings = new VaultClientSettings("http://172.18.0.2:8200", authMethod);

     IVaultClient vaultClient = new VaultClient(vaultClientSettings);

     Secret<SecretData> kv2Secret = await vaultClient.V1.Secrets.KeyValue.V2.ReadSecretAsync("mail");

     return "Server is working\n" + String.Join(";",kv2Secret.Data.Data.Values);`