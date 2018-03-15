В **BeanInfoConstants** добавил     
```java
String VALIDATION_RULES = "validation-rules";    
String STATUS = "status";
```
## html5 
https://developmentontheedge.github.io/beanexplorer-react/#/

```groovy
VALIDATION_RULES = [pattern('[A-Za-zА-Яа-яЁё]')]    
VALIDATION_RULES = [range(0, 100), step(1)]    
CAN_BE_NULL = true
COLUMN_SIZE_ATTR = 100
```

## backend (ещё не поддерживается)
```groovy
VALIDATION_RULES = [unique("users")]
```

## STATUS
```groovy
STATUS = "error"
```
Предотвращает отправку формы, вместо этого на клиент возвращается форма, ошибка в поле подсвечивается.
* статус можно устанавливать вручную
* перед выполнением invoke() и при RELOAD_ON_CHANGE выполняются стандартные проверки и парсятся типы из строки для даты/чисел


### Классы
```java
com.developmentontheedge.beans.BeanInfoConstants
com.developmentontheedge.be5.api.validation.rule.ValidationRules
com.developmentontheedge.be5.api.validation.Validator
```