### Некоторые варианты использования

открытие StaticPage после операции
```
setResult(OperationResult.finished(null, [updateDocument(
       documentGenerator.getStaticPage(title, content, null)
)]))
```

Скачивание файла и возвращение в представление
```
setResult(OperationResult.finished("Download Will Start Shortly", [redirect(url), goBack()]))
```