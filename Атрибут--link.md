Атрибут, генерирующий ссылку на произвольное представление. Имя представления и условия фильтрации задаются параметрами атрибута.

## Вариант c указанием представления и параметров

```sql
        SELECT
           <@SHOW_PHOTO />,
           p.ID AS "___persID",
           p.lastName AS "Last Name",
           p.firstName AS "First Name",
           p.middleName AS "Middle Name",
           p.userName AS "User Name",
          '<sql>SELECT d.title
             FROM departments d
                INNER JOIN staff ON staff.personID = <var:___persID /> AND d.ID = staff.departmentID
           </sql>'
            AS "Department",
          '<link table="staff" using="___persID" columns="personID" />' 
            AS ";Department"
        FROM persons p
```

| Атрибут      | Краткое описание                                                                           |
|--------------|--------------------------------------------------------------------------------------------|
| table        | Название сущности, в которой определено представление                        |
| queryName    | Опциональное название представления. Если не указано используется **All records**          |


## Вариант с кастомизированной ссылкой и сохранением порядка сортировки из UI (при клике по заголовку колонки)

```sql
SELECT
    CONCAT('groupCard/', CAST(g.ID AS CHAR)) AS "___GroupUrl",
    g.name AS "Group;<link url='___GroupUrl'/>"
FROM groups g
```

| Атрибут      | Краткое описание                                                                           |
|--------------|--------------------------------------------------------------------------------------------|
| url          | имя колонки с url, если указан этот атрибут, остальные игнорируются                        |
| class        | css class, по умолчанию 'process-hash-url'                   |


