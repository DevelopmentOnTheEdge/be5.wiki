Сердце всего BE5 - это Injector. Injector доступен компонентам, а в конструкторы сервисов инжектируются другие сервисы или сам Injector.
## Конфигурация
Приложения должны определять Компоненты **login** и **logout** и другие свои компоненты и сервисы в своей конфигурации **context.yaml**. Их дефолтные реализации лежат в модуле **core**.

Компоненты нельзя переопределять, только создавать новые.

### Пример файла context.yaml


    context:
      components:
      - login: com.developmentontheedge.be5.modules.core.components.Login
      - logout: com.developmentontheedge.be5.modules.core.components.Logout
    config:
      com.developmentontheedge.be5.api.services.impl.LogConfigurator:
        path: '/logging.properties'
