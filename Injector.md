Сердце всего BE5 - это Injector. Injector доступен компонентам, а в конструкторы сервисов инжектируются другие сервисы или сам Injector.
## Конфигурация
Компоненты нельзя переопределять в yaml конфиге.

### Пример файла context.yaml


    context:
      components:
      - services: com.developmentontheedge.be5.modules.core.components.Services
    config:
      com.developmentontheedge.be5.api.services.impl.LogConfigurator:
        path: '/logging.properties'
