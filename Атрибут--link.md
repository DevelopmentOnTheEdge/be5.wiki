Атрибут, генерирующий ссылку на произвольное представление. Имя представления и условия фильтрации задаются параметрами атрибута.

### Вариант c указанием представления и параметров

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
| queryName    | Опциональное название представления. Если не указано, то используется `All records`      |
| columns      | Список колонок в целевом представлении, значения которых передаются при открытии ссылки    |
| using        | Наименования колонок из выборки, значения которых надо передать для `columns`        |
| class        | Опциональное значение. Если указано `open-in-modal` то представление будет открыто в модальном окне         |

В приведенном выше примере будет сгенерирован ссылка вида

```
https://some.site/#!table/staff/All%20records/personID=1234
```


#### Более сложный пример


```sql
SELECT DISTINCT
  c.CODE, 
  c.competence,
  c.description,
  pb.programPlanID AS "___planID",

  `<sql>
      .... 
  </sql>'
    AS "Распределение",
  '<link table="programCompetences" queryName="Distribution" using="code,___planID" columns="competence,planID" class="open-in-modal" />' 
    AS ";Распределение"
FROM programCompetences pc
  INNER JOIN programPlanItems ppi ON pc.programPlanItemID = ppi.ID
    INNER JOIN programBlocks pb ON ppi.programBlockID = pb.ID
```

Откроет в модальном окне ссылку вида

```
https://some.site/#!table/programCompetences/Distribution/competence=%D0%A41.1/planID=1
```


### Вариант с кастомизированной ссылкой и сохранением порядка сортировки из UI (при клике по заголовку колонки)

```sql
SELECT
    CONCAT('groupCard/', CAST(g.ID AS CHAR)) AS "___GroupUrl",
    g.name AS "Group;<link url='___GroupUrl'/>"
FROM groups g
```

| Атрибут      | Краткое описание                                                                           |
|--------------|--------------------------------------------------------------------------------------------|
| url          | имя колонки с url, если указан этот атрибут, остальные игнорируются                        |
| class        | css class, по умолчанию `process-hash-url`                   |


