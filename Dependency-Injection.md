Используется своя реализация DI. Базовая часть находится в пакете [inject](https://github.com/DevelopmentOnTheEdge/be5/tree/master/inject).

Injector доступен компонентам. 
В сервисах инжектируются другие сервисы, Injector, Stage с помощью:
* Constructor Injection
* Property Injection
  * com.developmentontheedge.be5.inject.Inject
  * javax.inject.Inject

Все сервисы - Singleton'ы.

### Stage
в режиме PRODUCTION - все сервисы инициализируются на старте

### Конфигурация
Сейчас все компоненты и сервисы определяются в yaml конфиге.
Переопределение в yaml конфигурации запрещено, из за невозможности установления между ними порядка (они не являются частью проекта).

##### Пример файла context.yaml

    context:
      components:
      - menu:             com.developmentontheedge.be5.components.Menu
      services: 
      - com.developmentontheedge.be5.api.helpers.OperationHelper
      - operationExecutor:
          interface:      com.developmentontheedge.be5.api.services.OperationExecutor
          implementation: com.developmentontheedge.be5.api.services.impl.OperationExecutorImpl
    config:
      com.developmentontheedge.be5.api.services.impl.LogConfigurator:
        path: '/logging.properties'
