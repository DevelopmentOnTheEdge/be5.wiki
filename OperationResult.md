### Некоторые варианты использования **FrontendActions**

#### FilterOperation (layout: '{"type":"modalForm"}')
```
setResult(OperationResult.finished(null, updateParentDocument(
        filterHelper.filterDocument(getQuery(), parameters)
)));
```

открытие StaticPage после операции (в модальном окне или без него)
```
setResult(OperationResult.finished(null, updateDocument(
        documentGenerator.getStaticPage(title, content, null)
)))
```

Скачивание файла и возвращение в представление
```
setResult(OperationResult.finished(
        "Download Will Start Shortly", [redirect(url), goBack()]
))
```