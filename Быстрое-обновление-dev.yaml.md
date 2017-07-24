Для быстрого обновления при разработке (yaml файлов проекта, groovy операций) создайте файл **dev.yaml** в src/ с содержимым:
Укажите правильные пути к вашему проекту и модулям.

    pathsToSourceProjects:
      - testBe5app: /home/uuinnk/workspace/github/testBe5app/project.yaml
      - core: /home/uuinnk/workspace/github/be5/modules/core/project.yaml

Тогда be5 будет следить за изменениями и перезагрузать проект.