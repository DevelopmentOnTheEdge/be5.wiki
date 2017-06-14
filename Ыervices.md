## Injector (ServiceProvider)
Приложения должны определять Компоненты login и logout в своей конфигурации context.yaml. Их дефолтные реализации лежат в модуле core.
Компоненты нельзя переопределять, только создавать новые.
Модуль sql
Модуль sql теперь зависит только от xmltest. 
## SqlService
В SqlService - методы принимают 2 интерфейса:
 
ResultSetHandler (query) - интерфейс из DbUtils, - позволяет пользоватся BeanHandler, BeanListHandler, другими классами DbUtils и своими реализациями вручную вызывающими rs.next().
 
ResultSetParser (select, selectList) - методы для лёгкого получения результата запроса. Сами управляют rs.next(), его вызов повлечёт  RuntimeException.
## Logging
LogConfigurator - загружает указанный в конфигурации файл настроек JUL 
Далее для логирования в каждом классе создаётся 
public static final Logger log = Logger.getLogger(ClassName.class.getName());