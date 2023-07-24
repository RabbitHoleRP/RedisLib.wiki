## RedisLib

Classe de acesso a biblioteca.

```java
RedisLib.init(new RedisConfig("prefix", false, "localhost", 6379, "user", "password", 100));
```
### Referencias

[RedisConfig](#RedisConfig)

## RedisConfig
Classe de configuração do RedisLib.

```java
RedisConfig(String prefix, boolean debug, String host, int port, String user, String password, int connections);
```