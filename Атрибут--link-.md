Атрибут генерирующий ссылку на произвольное представление. Имя представления и условия фильтрации задаются параметрами атрибута.

```
SELECT
    CONCAT('groupCard/', CAST(g.ID AS CHAR)) AS "___GroupUrl",
    g.name AS "Group;<link url='___GroupUrl' class='open-hash-url'/>"
FROM groups g
```
---
Документация по be3    
[Атрибут &lt;link/&gt;](https://sites.google.com/a/developmentontheedge.com/wiki/home/proektnaadokumentacia/beanexplorer/beanexplorerdocrus/column-attributes/attribute-link)
