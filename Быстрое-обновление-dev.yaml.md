Для быстрого обновления при разработке создайте файл **dev.yaml** в src/ с содержимым:

    pathsToSourceProjects:
      - testBe5app: /home/uuinnk/workspace/github/testBe5app/project.yaml
      - core: /home/uuinnk/workspace/github/be5/modules/core/project.yaml

Тогда be5 будет следить за изменениями и перезагрузать проект.