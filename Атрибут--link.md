Атрибут генерирующий ссылку на произвольное представление. Имя представления и условия фильтрации задаются параметрами атрибута.

Вариант с кастомизированной ссылкой и сохранением порядка сортировки из UI (при клике по заголовку колонки)
```
SELECT
    CONCAT('groupCard/', CAST(g.ID AS CHAR)) AS "___GroupUrl",
    g.name AS "Group;<link url='___GroupUrl'/>"
FROM groups g
```

| Атрибут      | Краткое описание                                                                           |
|--------------|--------------------------------------------------------------------------------------------|
| url          | имя колонки с url, если указан этот атрибут, остальные игнорируются                        |
| class        | css class, по умолчанию 'process-hash-url'                   |

---

Документация по be3    
[Атрибут &lt;link/&gt;](https://sites.google.com/a/developmentontheedge.com/wiki/home/proektnaadokumentacia/beanexplorer/beanexplorerdocrus/column-attributes/attribute-link)
