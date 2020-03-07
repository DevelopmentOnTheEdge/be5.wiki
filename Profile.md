Для соединения с базой данных используется Profile, который содержит:
* connectionUrl 
* username
* password
* набор свойств в виде "ключ-значение" (опционально)

Поскольку при разработке и эксплуатации одно и тоже приложение может использовать
разные базы данных и настройки, то может быть несколько профилей, который хранятся 
в специальных файлах:
* src/connectionProfiles.local.yaml
* src/connectionProfiles.remote.yaml

Пример src/connectionProfiles.local.yaml:
```
connectionProfiles:
  profiles:
    test_h2:
      connectionUrl: jdbc:h2:~/testBe5app;AUTO_SERVER=TRUE
      username: sa
      password: ''
    pbx3:
      connectionUrl: jdbc:mysql://pbx3:3306/gtrd_current_be5
      username: xxxx
      password: yyyy
      properties:
      - STATISTICS_SCHEMA: 'gtrd_v1903_stats'
```

Текущий используемый профиль указывается в файле src/profile.local, как одна строка, например:
```
pbx3
```
