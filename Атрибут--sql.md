В BeanExplorer существует механизм встраиваемых подзапросов. С технической точки зрения, этот механизм скорее является механизмом placeholders, поскольку родительский запрос ничего не знает о дочерних подзапросах. Дочерние же подзапросы имеют доступ к значениям выбранным родительским запросом.
```sql
SELECT
  some_column AS "___param",
  '<sql using="___param">SELECT COUNT(*) FROM comments WHERE col = ?</sql>'
    AS "Value;<nosort/>"
FROM ...
```

---
Документация по be3    
[Атрибут &lt;sql/&gt;](https://sites.google.com/a/developmentontheedge.com/wiki/home/proektnaadokumentacia/beanexplorer/beanexplorerdocrus/column-attributes/attribute-sql)
